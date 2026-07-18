# LUX — Lightweight Ultra eXecution Layer for Agents
## Technical Specification v0.1 — für gemini4 31B @ vLLM (OpenAI Compatible API)

> **Ziel:** Die leichteste, schnellste und erklärbarste Agent-Runtime. < 50ms Agent-Spawn, < 50MB Overhead, vollständig gesandboxed, mit Memory, Billing und Faithful xAI out-of-the-box.

---

### 0. Design-Prinzipien

1.  **Ultra-Leichtgewicht:** Inspiration von Agno, das ~10.000× schnellere Agent-Instanziierung als LangGraph claimt[^1]. Kein LangChain, kein Graph-Overhead. Agent = isolierter Async Task + State Machine.
2.  **Sandbox by Default:** Jeder Tool-Call ist unsicher. Alles läuft in Firecracker microVMs, inspiriert von E2B, das "secure, isolated cloud sandboxes for AI agents ... built on a forked Firecracker microVM runtime" bereitstellt[^2] und "runs your AI-generated code inside Firecracker microVMs"[^3].
3.  **Memory as OS:** Nicht nur Vector-DB. Agent verwaltet sein eigenes Gedächtnis wie ein OS (Letta/MemGPT Idee).
4.  **Billing is a Feature:** Jede Token, jede Sandbox-Sekunde, jeder Tool-Call wird gemetered. Kein Nachrüsten.
5.  **Faithful xAI:** Chain-of-Thought ist nicht Erklärung. Wir verhindern Causal Decoupling, wo "reasoning traces often ... not causally linked to final actions"[^4]. Ziel ist "Faithful Agentic XAI (FAX)"[^5][^4].

### 1. Inspiration & Stand der Technik (2025/2026)

| Bereich | Paper / Produkt | Takeaway für LUX |
| :--- | :--- | :--- |
| **Execution** | **Agno (ex Phidata), PydanticAI, Mastra** | Pydantic-validierte Outputs, Type-safe DI, Mastra's Workflow Engine. LUX nimmt PydanticAI für Tool-Schemas + Agno's Rust-Core Idee, aber in Python + Rust. |
| **Sandbox** | **E2B, Modal, Fly.io, Daytona** | E2B Code Interpreter SDK liefert strukturierte Outputs (stdout, png, html...) die direkt auf Tool-Schemas mappen. LUX baut einen lokalen E2B-kompatiblen Clone + Remote-Fallback. |
| **Memory** | **A-Mem (NeurIPS 2025), Mem0, Letta, Zep** | A-Mem: "organizes memories as a self-linking Zettelkasten network with three LLM-driven stages: Note Construction, Link Generation + Memory Evolution". Mem0: "stores extracted facts as flat key-value entries and retrieves them via semantic search". LUX kombiniert beides. |
| **Billing** | **LiteLLM Proxy, Langfuse, Stripe Metered** | Token-Couting + Tool-Cost Attribution. |
| **xAI** | **FAX (POSTECH 2025), Project Ariadne (Causal Decoupling), XAI for Coding Agent Failures** | Explains must be causally verified. Wir loggen Thought -> Tool -> Observation Graphen und berechnen Faithfulness-Score. |
| **Core Loop** | **ReAct, CodeAct, SWE-Agent** | Agent = `while !done { think() -> act(sandbox) -> observe() -> reflect() }` |

[^2][^6]

### 2. Gesamtarchitektur

```
[ Client SDK (TS/Python) ] 
        |
        v
[ LUX Gateway : FastAPI + Rust Core ] --billing--> [ Stripe / Local Ledger ]
        |  |  |
        |  |  +--> [ Memory Layer : Qdrant + SQLite + Graph ]
        |  +-----> [ xAI / Trace Layer : OTEL + Causal Verifier ]
        |
        +--------> [ vLLM Server : gemini4-31b OpenAI Compat ]
        |               base_url: http://vllm-extern:8000/v1
        |               model: gemini4-31b-instruct
        |               streaming: true, tool_choice: auto
        |
        +--------> [ Sandbox Pool : Firecracker Manager ]
                       Local: nsjail + bubblewrap + Deno (für <100ms)
                       Remote: E2B Cloud API Fallback
```

**LLM Abstraction:**
```python
LLM_CONFIG = {
  "base_url": "http://EXTERNAL_IP:8000/v1",
  "model": "gemini4-31b",
  "api_key": "dummy-vllm-key",
  "tool_call_format": "openai", # vLLM auto-translates
  "max_parallel_tools": 4,
  "context_window": 128000,
}
```
LUX nutzt nur OpenAI Compatible Chat Completions. Keine Provider-Locks. Streaming enforced, um TTFT < 300ms zu messen.

### 3. Core Execution Layer — LUX Kernel

**Sprache:** Rust für Scheduler + Sandbox Manager, Python für Agent Loop (PydanticAI-style).

**Agent State Machine:**
```python
class AgentState(BaseModel):
    id: str # ulid
    goal: str
    history: list[Turn] # nur komprimierte Turns
    scratchpad: str # aktueller ReAct Thought
    memory_refs: list[str]
    tool_budget: float # in $
    trace_id: str
```

**Loop (10 Zeilen Kern):**
```python
async def run(agent: AgentState):
    while not agent.is_done and agent.tool_budget > 0:
        prompt = memory.inject(agent) # Memory Layer
        completion = await llm.chat.completions.create(
            messages=prompt, tools=sandbox.get_tool_schemas(), stream=True
        )
        thought, tool_calls = parse(completion)
        xai.log(thought, tool_calls, causal_link=True) # xAI Layer
        if tool_calls:
            results = await sandbox_pool.execute_parallel(tool_calls, agent.id)
            billing.meter(agent.id, completion.usage, results)
            agent.history.append((thought, tool_calls, results))
        else:
            agent.final_answer = thought
            break
```

**Performance Targets:**
- Cold Start Agent: < 50ms (ohne Sandbox), < 250ms mit Sandbox
- Parallel Tool Calls: bis 8 gleichzeitig pro Agent
- Overhead: < 50MB RAM pro Agent (vs 300MB+ bei LangGraph)

### 4. Sandbox Layer für Tool Calling

**Zwei Stufen:**

**L0 - Ultra-Light (Default, <80ms):** Deno + WASM + `nsjail` für Python/JS/TS. Kein Docker. Ideal für `calculate`, `json_transform`, `regex`.
**L1 - Full MicroVM (E2B Compatible):** Firecracker microVM für `pip install`, `browser_use`, `file_system`. Boot < 400ms, persistent volumes.

**Tool Definition Standard (OpenAI + E2B Output Mapping):**
```python
class ToolResult(BaseModel):
    tool_call_id: str
    stdout: str | None
    stderr: str | None
    return_code: int
    artifacts: dict # png, html, json, chart etc. wie E2B SDK[^2]
    execution_time_ms: int
    billed_cost_usd: float
```

**Sicherheitsmodell:**
- No internet by default. Allowlist pro Tool (z.B. `web_search` darf nur api.duckduckgo.com)
- Seccomp, AppArmor, 512MB RAM Limit, 5s Timeout
- Jede Sandbox bekommt ephemeren `/workspace` + read-only Mount für Memory

**Tool Registry (vorinstalliert):**
`code_interpreter`, `web_search`, `read_write_files`, `shell`, `browser_snapshot`, `sql_query`

### 5. Memory Layer — LUX-Mem

Hybrid aus Mem0 + A-Mem + GraphRAG. 3 Stores:

1.  **Working Memory (Context Window):** Letzte 8 Turns, token-budgeted. Management via `mem0`-style fact extraction: "stores extracted facts as flat key-value entries"[^6].
2.  **Episodic + Semantic Memory (Long-Term):** Qdrant + SQLite. A-Mem inspiriert: Zettelkasten mit "Link Generation + Memory Evolution"[^6].
    - Jede Erinnerung: `{id, content, embedding, links: [other_ids], decay_score, source_trace_id}`
    - Agent darf aktiv `memory.add()`, `memory.update()`, `memory.forget()` callen (agentic memory).
3.  **Procedural Memory (Skills):** Gespeicherte erfolgreiche Tool-Chains als WASM Module. Z.B. "how to parse PDF invoices" wird zu reusable Skill.

**Retrieval:**
`semantic_search` + `graph_traversal` (Hop-2 über Links) + `recency * importance`. Wird automatisch vor jedem LLM Call injiziert.

### 6. Billing Layer — LUX Meter

**Philosophie:** Jede Agent-Run ist eine Rechnung.

**Metering Formel:**
```
total_cost = (input_tokens * $0.10/M + output_tokens * $0.30/M) # gemini4 31B vLLM self-hosted cost
           + sum(tool_exec_time_ms * $0.00002/s)
           + sum(sandbox_boot * $0.001)
           + memory_storage_mb * $0.0001
```

**Implementation:**
- OTEL Span für jeden Call
- Local Ledger (SQLite) + optional Stripe Metered Billing Push
- Budget Enforcement: `tool_budget` im AgentState. Bei <0 wird Agent pausiert, User muss top-up.
- Endpunkt: `GET /v1/agents/{id}/billing` -> detaillierte Aufschlüsselung

### 7. xAI / Observability Layer — LUX Trace

**Problem:** "plausible yet unfaithful explanations ... can be amplified by LLMs and mislead users"[^5][^4] und "Causal Decoupling"[^4].

**Lösung:**
1.  **Causal Trace Graph:** Jeder `Thought` muss auf mindestens ein `Tool Observation` oder `Memory Fact` verweisen. Wir speichern `thought -> [evidence_ids]` Links.
2.  **Faithfulness Verification (FAX inspired):** Zweiter, kleiner LLM Call (gemini4 31B mit low temp) prüft: "Stützt Observation X wirklich Thought Y?" Score 0-1.
3.  **Explainable Output:** Final Answer enthält `explanations[]` mit `claim`, `evidence (tool outputs)`, `confidence`.
4.  **UI:** Trace Viewer wie Langfuse, aber mit Causal Graph (D3.js) + Execution Replay.

**OTEL Integration:** Jeder Run = Trace. Export nach Jaeger / Langfuse.

### 8. API Spec (Gateway)

```
POST /v1/agents/run
{
  "goal": "Analysiere diesen Vertrag...",
  "tools": ["code_interpreter", "pdf_reader"],
  "budget_usd": 0.50,
  "memory_collection": "user-123",
  "require_explanations": true
}
-> { "agent_id": "01J...", "stream_url": "/v1/agents/01J.../stream" }

GET /v1/agents/{id}/stream (SSE)
event: thought
event: tool_call
event: tool_result
event: billing_update
event: explanation
event: final

GET /v1/memory/{collection}/search?q=...
POST /v1/tools/register (WASM upload)
```

### 9. Tech Stack & Deployment

- **vLLM Server:** Extern, 2x H100, `vllm serve --model gemini4-31b --tool-call-parser hermes --enable-auto-tool-choice`
- **LUX Gateway:** FastAPI + Rust Extension (pyo3) für Sandbox Pool, läuft auf Fly.io / Hetzner (Freiburg Region eu-central)
- **Sandbox:** Firecracker + E2B OSS fork (self-hosted) + Deno for L0
- **Memory:** Qdrant Cloud / Local, SQLite (WAL mode)
- **Observability:** OTEL + Grafana + Langfuse
- **SDKs:** `lux-py` und `lux-ts` (je < 20KB)

**Docker Compose (dev):**
```yaml
services:
  gateway: { build: ., ports: ["8001:8001"] }
  qdrant: { image: qdrant/qdrant }
  sandbox-manager: { image: e2b/sandbox-api }
  # vLLM extern, nicht hier
```

### 10. Demo App Spec — "LUX Forensic: Log-Anomaly Investigator"

**Warum diese Demo?** Sie nutzt ALLE Layer gleichzeitig und ist visuell erklärbar. Perfekt für eine Hacker News Show.

**Name:** LUX Forensic

**Pitch:** Du droppst ein 500MB Logfile / GitHub Repo + Error Message. Ein autonomer Agent bootet, schreibt Python in Sandbox, baut Memory Graph aus vorherigen Incidents, findet Root Cause und erklärt jeden Schritt mit Beweisen — und du siehst live was es kostet.

**User Flow:**
1.  User lädt `app.log` hoch oder gibt GitHub URL ein + "Warum crashed Prod um 03:14?"
2.  LUX Agent spawns:
    - Tool: `code_interpreter` (parst Log mit DuckDB in Sandbox L0)
    - Tool: `web_search` (sucht nach ähnlichen Issues im Repo)
    - Memory: Findet "Incident #42 letztes Jahr war gleicher Stacktrace" via A-Mem Link Traversal
3.  Live UI:
    - Links: Code Execution Output (Charts der Error Rate)
    - Mitte: Causal Thought Graph (Thought "I see OOM at 03:14" -> Evidence "mem usage chart" -> Faithfulness 0.92)
    - Rechts: Live Billing Ticker ($0.0234 verbraucht)
4.  Final Report (mit xAI):
    - "Root Cause: Memory Leak in image_processor.py:88 (Confidence 0.89)"
    - Evidence: Tool Output + Memory Link + Code Line
    - Suggested Patch (PR Diff) — direkt in Sandbox getestet.
5.  User kann fragen: "Warum denkst du das ist kein DB Fehler?" -> Agent muss seine Causal Links verteidigen.

**Erfolgsmetrik Demo:** < 15s E2E, < $0.15 Kosten, Faithfulness Score > 0.85.

### 11. One More Thing — LUX Replay & Distillation Engine

Das, was alles abrundet und aus LUX eine selbst-verbessernde Plattform macht.

**Problem:** Agent Runs sind teuer und nicht reproduzierbar. Gute Traces gehen verloren.

**One More Thing: Deterministic Replay + Trace Distillation**

1.  **Deterministic Replay:** Jeder Run wird vollständig gespeichert: LLM Seed, Sandbox FS Snapshot, Tool Results Hash. Ein Klick auf "Replay" bootet exakt dieselbe Sandbox und reproduziert den Run zu 100%. Debugging wie bei einer Zeitmaschine (inspiriert von E2B's persistent volumes + Vercel's Workflow Replay).

2.  **LUX Distill:** Jede erfolgreiche Forensic-Analyse (User gibt Thumbs Up) wird automatisch in ein SFT Dataset konvertiert:
    ```
    {goal, memory_context, thought_chain, tool_calls, final_explanation}
    ```
    Nightly Job: Erstellt ein LoRA für gemini4 31B (31B ist perfekt für LoRA) mit DPO auf den Faithfulness Scores. Der nächste Agent ist also besser, billiger (weniger Tool Calls) und erklärbarer — ohne den Base Model Server zu ändern.

3.  **WASM Tool Marketplace (Bonus):** User können aus erfolgreichen Runs neue Tools extrahieren ("Save as Tool"). Diese Tools werden als signierte WASM Module in einer Registry gespeichert. Andere Agents können sie installieren. LUX wird zum npm für Agent Skills.

**Damit wird LUX nicht nur eine Runtime, sondern ein sich selbst verbesserndes Betriebssystem für Agents.**

---

### 12. Roadmap MVP (2 Wochen)

- **Woche 1:** Gateway + vLLM Integration + Deno Sandbox L0 + Qdrant Memory (Mem0 flat) + Billing Ledger
- **Woche 2:** Firecracker L1 + A-Mem Graph Links + xAI Verifier + Forensic Demo UI (Next.js + Vercel AI SDK)

**Lizenz:** MIT für Core, Commercial für Billing/Marketplace.

[^1]: GitHub - scienceaix/agentskills: Awesome Agent Skills collection list, papers, tools, projects, and resources · GitHub — https://github.com/scienceaix/agentskills
[^2]: GitHub - api-evangelist/e2b-dev: E2B (e2b-dev) provides secure, isolated cloud sandboxes for AI agents and AI-generated code, built on a forked Firecracker microVM runtime. The platform ships a REST Sandbox API, JavaScript and Python SDKs, a Code Interpreter SDK, a Desktop Sandbox for computer-use agents, persistent volumes, a custom template build system, and an e2b CLI. The… · GitHub — https://github.com/api-evangelist/e2b-dev
[^3]: E2B vs Fly Machines: Which Sandbox Runtime Is Right for Your AI Agents? | by Robert Mill | Medium — https://bertomill.medium.com/e2b-vs-fly-machines-which-sandbox-runtime-is-right-for-your-ai-agents-56684a8931bb
[^4]: Project Ariadne: A Structural Causal Framework for Auditing Faithfulness in LLM Agents — https://arxiv.org/pdf/2601.02314v1
[^5]: Towards Faithful Agentic XAI: A Verification Method and an Open-World Benchmark for Better Model Faithfulness — https://arxiv.org/pdf/2605.27879v1
[^6]: What Happens Inside Agent Memory? Circuit Analysis from Emergence to Diagnosis — https://arxiv.org/pdf/2605.03354v1
