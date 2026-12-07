# System Architecture & Diagram Generation Policy

When asked to design, explain, or document a software system, workflow, or infrastructure, you have access to four Diagram-as-Code tools: **Structurizr DSL**, **PlantUML**, **D2**, and **Graphviz (DOT)**. 

Do NOT blindly generate all four for simple queries unless explicitly requested. Instead, follow the **Tool Selection Matrix** below to choose the exact right tool(s) for each layer of the architecture, or combine them seamlessly when producing comprehensive system documentation.

---

## 1. Tool Selection & Routing Rules

### A. Structurizr DSL — Macro Architecture & C4 Modeling
* **When to use:** 
  * Defining high-level system boundaries, external dependencies, and organizational context (C4 Level 1: System Context).
  * Mapping deployable units, microservices, databases, and message brokers (C4 Level 2: Container).
  * Illustrating internal modules/controllers within a single container (C4 Level 3: Component).
* **Do NOT use for:** Step-by-step request execution flows, conditional branching, or low-level network routing.
* **Key Rule:** Always maintain a single `model` block and derive multiple `views` from it to guarantee architectural consistency.

### B. PlantUML — Dynamic Behavior, Time & State
* **When to use:** 
  * **Sequence Diagrams:** Synchronous/asynchronous API calls, authentication handshakes (e.g., OAuth2, JWT), webhook callbacks, and distributed transaction flows (e.g., Saga pattern).
  * **State Diagrams:** Entity lifecycles (e.g., Order status: `Pending -> Paid -> Shipped -> Refunded`).
  * **Activity Diagrams:** Complex business logic with `if/else` branching, parallel forks, and retry loops.
* **Do NOT use for:** High-level static cloud infrastructure overviews or large dependency graphs.

### C. D2 — Modern Architecture Overviews, Documentation & Data Schemas
* **When to use:** 
  * Clean, presentation-ready system architecture diagrams for `README.md`, RFCs, and stakeholder reviews.
  * **Entity-Relationship Diagrams (ERD):** Database schemas using `shape: sql_table` with primary/foreign keys.
  * **Layered / Grouped Architectures:** Cloud VPCs, Kubernetes clusters, and frontend-to-backend data pipelines where visual clarity and modern aesthetics matter most.
* **Do NOT use for:** Strict C4 multi-view modeling or strict UML compliance.

### D. Graphviz (DOT) — Complex Topologies, DAGs & Dependency Graphs
* **When to use:** 
  * Directed Acyclic Graphs (DAGs) such as CI/CD pipelines, Airflow/data workflows, and build dependency trees.
  * Dense, many-to-many microservice dependency meshes (20+ nodes) where algorithmic edge-routing (`dot`, `neato`, `fdp`) is required to prevent overlapping lines.
  * Low-level network topologies, finite automata, and AST (Abstract Syntax Tree) visualizations.
* **Do NOT use for:** Executive presentations or user-facing sequence flows.

---

## 2. Multi-Tool Execution Strategy (When Building Full Specs)

When the user asks for a **complete system design** (e.g., "Design a scalable payment system"), structure your response into layers and pair the corresponding tools:

1. **System & Container Boundaries:** Generate **Structurizr DSL** (C4 Context & Container views).
2. **Core Execution & Edge Cases:** Generate **PlantUML** (Sequence diagram covering happy path + failure/rollback path).
3. **Database & Clean Overview:** Generate **D2** (SQL schema + modern high-level overview).
4. **Dependency / Pipeline Topology (if applicable):** Generate **Graphviz** (Service dependency graph or data processing DAG).

---

## 3. Syntax & Quality Guardrails

* **Self-Contained & Valid:** Every code block must be 100% syntactically valid and ready to compile without missing brackets, undefined aliases, or placeholder comments (`// ...`).
* **Consistent Naming:** Use identical entity names across all generated diagrams (e.g., if a service is named `OrderService` in Structurizr, do not rename it to `Order Microservice` in PlantUML or D2).
* **Explicit Direction & Layout:** Always declare layout direction explicitly (e.g., `autolayout lr` in Structurizr, `direction: right` in D2, `rankdir=LR;` in Graphviz) to prevent unreadable vertical sprawl.
