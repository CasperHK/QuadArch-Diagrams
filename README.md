
# QuadArch-Diagrams: Multi-Dimensional Diagram-as-Code Framework

QuadArch-Diagrams is an AI-native system architecture and documentation methodology that unifies Structurizr DSL, PlantUML, D2, and Graphviz (DOT) into a single, synchronized workflow.
Instead of forcing one diagramming tool to do everything poorly, this framework routes each architectural layer to the exact language built for it—giving engineering teams, architects, and stakeholders complete clarity from macro system boundaries down to micro execution flows.

## Why Use Four Tools Together?


Tool	Primary Layer	Best Used For	Key Strength
Structurizr DSL	Macro Architecture	C4 Models (Context, Container, Component)	Single source of truth separating model from views
PlantUML	Dynamic Behavior	Sequence diagrams, state machines, activity flows	Time-based execution, edge cases, and UML precision
D2	Presentation & Data	System overviews, ERDs (sql_table), RFC docs	Modern aesthetics, clean syntax, and high readability
Graphviz (DOT)	Complex Topology	Dependency graphs, DAGs, network meshes (20+ nodes)	Algorithmic auto-layout that prevents edge collisions


## Core Architecture Layers

When documenting a complete system using QuadArch-Diagrams, organize your specifications into four distinct layers:
1. System & Container Boundaries (Structurizr)
Defines external actors, system scope, microservices, and data stores using strict C4 modeling rules.
2. Critical Execution & State Flows (PlantUML)
Maps synchronous/asynchronous API calls, authentication handshakes, failure rollbacks, and entity lifecycles.
3. Database Schemas & Executive Overviews (D2)
Provides clean, stakeholder-ready architecture visuals and structured SQL table relationships for README and RFC documents.
4. Dependency & Pipeline Topologies (Graphviz)
Visualizes dense service meshes, build trees, and data pipelines (DAGs) where mathematical layout algorithms are required.

## Quick Start: Integrating with AI Agents

Add the routing rules below to your AI coding assistant's system instructions (e.g., .cursorrules, CLAUDE.md, Windsurf rules, or Custom GPT instructions) so your AI automatically picks the right tool—or generates all four in sync.

1. Copy the Agent Policy

Save the following prompt into your project's AI configuration file:
```markdown
# System Architecture & Diagram Generation Policy

You have access to four Diagram-as-Code tools: Structurizr DSL, PlantUML, D2, and Graphviz (DOT).
Route diagram requests based on architectural layer:

- **Structurizr DSL:** Use for C4 Context, Container, and Component boundaries. Always separate `model` and `views`.
- **PlantUML:** Use for Sequence diagrams (API flows, error handling), State machines, and Activity diagrams.
- **D2:** Use for modern high-level system overviews, documentation visuals, and SQL ERDs (`shape: sql_table`).
- **Graphviz (DOT):** Use for dense dependency graphs (20+ nodes), DAGs, and network topologies.

## Guardrails
1. Keep entity names 100% consistent across all generated diagrams.
2. Always specify layout direction explicitly (`autolayout lr`, `direction: right`, `rankdir=LR`).
3. Output complete, valid, compilable code blocks without placeholders.
```

2. Triggering Diagrams in Your Workflow

• Single-Layer Queries: Ask naturally (e.g., "Draw the OAuth2 login sequence" → AI outputs PlantUML; "Show the database schema" → AI outputs D2).
• Full-System Specs: Use a trigger tag like [FULL_ARCH] (e.g., "[FULL_ARCH] Design an event-driven order processing system") to generate synchronized diagrams across all four tools simultaneously.

## Recommended Directory Structure

Keep your architecture-as-code version-controlled alongside your application source code:
顯示安全碼
下載 SVG 格式的圖表

Rendering & Tooling Ecosystem

* Structurizr: Structurizr CLI / Structurizr Lite (Docker)
* PlantUML: PlantUML VS Code Extension / Kroki.io
* D2: D2 CLI (d2 --watch system-map.d2 out.svg)
* Graphviz: Graphviz CLI (dot -Tsvg dependencies.dot -o dependencies.svg)

## Best Practices

* Single Naming Convention: Never call a service PaymentService in Structurizr and Billing API in D2. Keep identifiers identical across every file.
* Automate CI/CD Rendering: Add a GitHub Action to automatically compile .dsl, .puml, .d2, and .dot files into SVG/PNG assets on every pull request.
* Keep Diagrams Focused: Avoid cramming 50 nodes into a PlantUML or D2 diagram—offload dense dependency graphs to Graphviz.
