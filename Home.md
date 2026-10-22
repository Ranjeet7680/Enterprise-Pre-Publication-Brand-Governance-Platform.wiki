# Inkloom AI — Enterprise Brand Governance Platform Wiki

Welcome to the official technical wiki for **Inkloom AI (Version 1.2 Architecture Blueprint)**.

---

## 🧭 Wiki Navigation & Topic Index

* **[01. High-Level Architecture](01-High-Level-Architecture)** — Monolith boundaries, API contracts, async workers.
* **[02. Canonical Data Model](02-Canonical-Data-Model)** — Entity relationship schemas, relational integrity, immutable hashes.
* **[03. Review State Machine](03-Review-State-Machine)** — Server-enforced lifecycle, SHA-256 lock, approval invalidation.
* **[04. Hybrid Inspection Engine](04-Hybrid-Inspection-Engine)** — 9-stage inspection dependency graph, deterministic rules.
* **[05. RAG Retrieval & Evidence Grounding](05-RAG-Retrieval-Evidence-Grounding)** — Candidate quarantine, bounded citations, conflict resolution.
* **[06. Visual & Accessibility Governance](06-Visual-and-Accessibility-Governance)** — Master logo aspect ratio 3.5:1, WCAG 2.1 contrast formulas.
* **[07. Indian Languages & Voice Safety](07-Indian-Languages-and-Voice-Safety)** — Indic dialects, Hinglish code-switching, voice protocols.
* **[08. Security, Threat Model & Audit](08-Security-Threat-Model-Audit)** — Prompt injection resistance, RBAC, immutable audit events.
* **[09. End-to-End Blueprint Scenarios](09-End-to-End-Blueprint-Scenarios)** — Fictional "Nadi Naturals" 10 test scenarios, evaluation gates.

---

## 🏛️ Master System Architecture

### Diagram 1: High-Level Platform Overview

```mermaid
flowchart TD
    subgraph ClientLayer["Presentation & Authoring Studio"]
        UI["React 19 + TypeScript Studio"]
        Diff["Visual Diff Engine"]
        Canvas["Logo Geometry Canvas"]
        Voice["Indic Voice Dictation"]
    end

    subgraph APILayer["API Gateway & Orchestration (FastAPI)"]
        Router["REST Router (IS 25)"]
        Auth["Tenant & Role Guard (IS 01)"]
        Graph["Review Orchestrator (IS 13)"]
        StateMachine["State Machine Engine"]
    end

    subgraph InspectionEngines["Domain Inspection Engines"]
        Deterministic["Deterministic Policy Engine"]
        RAG["Bounded RAG Retriever"]
        ModelGW["Model Gateway (Tone & Nuance)"]
        Visual["Logo Geometry & WCAG Contrast"]
    end

    subgraph StorageLayer["Canonical Governance Store"]
        DB[("PostgreSQL / SQLite")]
        AuditStore[("Immutable Audit Trail")]
        SourceStore[("Approved Source Repository")]
    end

    UI --> Router
    Router --> Auth
    Auth --> Graph
    Graph --> Deterministic
    Graph --> RAG
    Graph --> ModelGW
    Graph --> Visual
    Deterministic --> DB
    RAG --> SourceStore
    StateMachine --> DB
    StateMachine --> AuditStore
```

---

## 🔄 Core Governance Loop

### Diagram 2: End-to-End Governance Review Loop

```mermaid
flowchart LR
    A["Draft Submission"] --> B["Deterministic Rules"]
    B --> C["Bounded RAG Check"]
    C --> D["Explainable Findings Stream"]
    D --> E{"Critical Blockers?"}
    E -- "Yes" --> F["Accept 1-Click Patch"]
    F --> G["New Immutable Version (v2)"]
    G --> B
    E -- "Zero or Overridden" --> H["Human Sign-Off"]
    H --> I["Cryptographic SHA-256 Lock"]
    I --> J["Compliance Certificate Export"]
```

---

## 🛡️ Governance Guarantees

### Diagram 3: Invariant System Preconditions

```mermaid
flowchart TD
    subgraph Guarantees["Non-Negotiable System Invariants"]
        G1["Zero Unilateral AI Authority<br/>Models cannot approve or publish"]
        G2["Approved Source Bounding<br/>Only authorized sources are retrieved"]
        G3["Cryptographic Version Locking<br/>Edits immediately invalidate approvals"]
        G4["Deterministic Reproducibility<br/>Exact constraints produce constant results"]
    end
```
