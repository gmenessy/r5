# Spezifikation: Ultra-Lightweight Agent Execution Layer (µAEL)

## 1. Einleitung & Vision
Inspiriert von aktuellen Paradigmen (wie AutoGPT, LangChain, und den neuesten Erkenntnissen zu Agentic Workflows aus Papern wie "ReAct", "Generative Agents" und "Toolformer") beschreibt dieses Dokument eine hochmoderne, ultraleichtgewichtige Agent Execution Layer (µAEL). Der Fokus liegt auf minimalem Overhead, maximaler Sicherheit bei der Werkzeugnutzung (Tool Calling), persistenter Speicherung, transparentem Reasoning (xAI) und einem integrierten Monetarisierungsmodell (Billing).

## 2. Kernarchitektur (µAEL)

Die Architektur ist asynchron und modular aufgebaut, optimiert für den Einsatz in Edge-Cloud-Szenarien oder ressourcenschonenden Containern.

### 2.1. LLM-Anbindung
*   **Modell:** Gemini 4 31B.
*   **Infrastruktur:** Gehostet auf einem dedizierten externen Server via **vLLM** für maximalen Durchsatz (High-Throughput, Low-Latency) und PagedAttention.
*   **Schnittstelle:** Standardisierte **OpenAI Compatible API**. Die µAEL abstrahiert API-Aufrufe, um Streaming, Token-Tracking und Fallbacks nahtlos zu handhaben.

### 2.2. Sandboxing für Tool Calling
Um zu verhindern, dass fehlerhafter oder bösartiger vom Agent generierter Code das Hostsystem kompromittiert, wird ein mehrstufiges Sandboxing implementiert:
*   **WASM (WebAssembly) Runtime:** Für leichtgewichtige, zustandslose Datenverarbeitungstools (z.B. JSON-Parsing, Mathematik-Operationen, Text-Transformationen). Startzeit im Millisekundenbereich.
*   **MicroVMs (z.B. Firecracker / gVisor):** Für komplexe Tools, die Netzwerkzugriff, Dateisystem-Operationen oder das Ausführen von Bash/Python-Skripten erfordern (z.B. Scraper, Code-Kompilierung).
*   **Permissions-Modell:** Jedes Tool muss in einem strengen Manifest deklariert werden. Der Agent operiert nach dem "Principle of Least Privilege".

### 2.3. Memory Layer
Ein hybrides Speichersystem, das dem Agenten kontextuelle Langzeit- und Kurzzeiterinnerungen ermöglicht:
*   **Short-Term Memory (Working Memory):** Der aktuelle Context Window des LLM. Verwaltung durch Sliding-Window-Mechanismen zur Vermeidung von Token-Limits.
*   **Long-Term Memory (Episodic & Semantic Memory):**
    *   Einsatz einer extrem leichten Vector Database (z.B. ChromaDB embedded oder SQLite mit `sqlite-vec` Erweiterung).
    *   Jede Agent-Aktion, Konversation und jedes Tool-Ergebnis wird als Vektor eingebettet. Dadurch kann der Agent proaktiv nach früheren Lösungen für ähnliche Probleme "suchen".

### 2.4. xAI (Explainable AI) & Traceability
Transparenz ist für autonome Systeme essenziell, besonders im B2B-Kontext.
*   **Step-by-Step State Logging:** Die AEL zeichnet jede Phase der Agent-Execution auf (Observation -> Thought -> Action -> Result).
*   **Confidence Scores:** Wenn das LLM ein Tool aufruft, wird die Log-Wahrscheinlichkeit (Logprobs) bestimmter Token aufgezeichnet, um die "Sicherheit" der Entscheidung zu messen.
*   **Visual Dashboarding:** Ein UI visualisiert den Entscheidungsbaum des Agenten in Echtzeit. Nutzer können exakt nachvollziehen, *warum* der Agent eine bestimmte Datei gelesen oder eine API aufgerufen hat.

### 2.5. Billing & Metering
Native Integration für Monetarisierung und Ressourcenkontrolle:
*   **Token-Metriken:** Aufzeichnung von Ingestion-Tokens und Generation-Tokens pro Task.
*   **Compute-Metriken:** Messung der CPU/RAM-Auslastung und Ausführungszeit in der Sandbox (pro Millisekunde).
*   **Budget-Grenzen:** "Hard Limits" pro Session, um Endlosschleifen (Agent-Loops) zu verhindern, die hohe API-Kosten bei vLLM verursachen könnten.

---

## 3. Demo App: "AutoSynth - Der Code-to-Productivity Agent"

Um die Stärken der Plattform zu demonstrieren, entwickeln wir **AutoSynth**.

### 3.1. Konzept
AutoSynth ist ein autonomer Data-Science- und Prototyping-Assistent. Ein Nutzer gibt lediglich ein loses Ziel vor, z.B.: *"Analysiere die GitHub-Trends im Bereich AI-Agents der letzten 3 Monate und erstelle eine kleine Web-App mit einer Visualisierung."*

### 3.2. Ablauf über die µAEL
1.  **Planung (xAI):** Der Agent nutzt das Gemini 4 31B Modell, um einen mehrstufigen Plan zu generieren. Dieser Plan wird dem Nutzer im xAI-Dashboard visuell dargestellt.
2.  **Recherche (Sandbox & Tools):** Der Agent schreibt einen Python-Scraper für die GitHub API. Dieser Code wird *sicher* in der Firecracker-MicroVM ausgeführt. Die extrahierten Daten werden im **Memory Layer** abgelegt.
3.  **Kompilierung & Frontend (Sandbox):** Der Agent nutzt die Daten aus dem Memory, schreibt ein lokales React/Vite-Projekt, installiert Abhängigkeiten und baut das Projekt.
4.  **Abrechnung (Billing):** Dem Nutzer wird transparent angezeigt: *"Diese Aufgabe hat 45.000 Token und 12 Sekunden Compute in der Sandbox verbraucht = Kosten: 0,14 €."*

### 3.3. Warum diese Demo?
Sie beweist alle Kernkomponenten: Komplexe Tool-Nutzung, sicheres Ausführen von Fremdcode (Sandbox), Abrufen von Zwischenergebnissen (Memory) und absolute Kostentransparenz.

---

## 4. "One More Thing" ...

Um die Plattform wirklich revolutionär und von der Masse abzuheben, stellen wir folgendes Feature vor:

### 🌟 Agentic Time Travel & Branching (State Replay)

Da das System (dank des xAI-Moduls und des Memory Layers) jeden einzelnen Gedanken (Thought), jede Sandbox-Aktion (Action) und jedes Token-Ergebnis granular mitloggt, **kann der gesamte Zustand des Agenten zu jedem beliebigen Zeitpunkt eingefroren und gespeichert werden.**

**Das ermöglicht "Time Travel":**
*   **Fehlerkorrektur (Rewind):** Wenn der Agent nach 10 Minuten Arbeit einen fatalen Fehler bei der API-Integration macht, muss der Nutzer den Agenten nicht von vorne starten. Er geht im Dashboard einfach 3 Schritte ("Nodes") zurück, greift manuell ein (korrigiert den Prompt oder gibt einen Hint) und lässt den Agenten *von genau diesem Punkt* aus weiterlaufen.
*   **Branching (A/B-Testing für Agenten):** Nutzer können einen Execution-State duplizieren (wie in Git). Branch A testet einen Lösungsansatz (z.B. Verwende TensorFlow für die Daten), Branch B testet einen anderen Ansatz (z.B. Verwende PyTorch). Beide laufen parallel in isolierten Sandboxen los.
*   Dank der "Time Travel" Engine wird die Fehlerbehebung bei langlaufenden, teuren Agent-Tasks (die oft Hunderte von Aufrufen verursachen) komplett frustfrei und ressourceneffizient (kein doppeltes Billing für bereits erfolgreiche Schritte der Vergangenheit).
