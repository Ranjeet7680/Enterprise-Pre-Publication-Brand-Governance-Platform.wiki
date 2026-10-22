# 01. High-Level Architecture & Service Boundaries

Blueprint Sections 7, 8, 9, 32 • ADR 001, ADR 002

---

## 🏛️ Architectural Philosophy (ADR 001)

Inkloom AI is structured as a **modular monolith plus background worker**, rather than a fleet of microservices. This design eliminates distributed transaction overhead, serialization latency, and event-ordering race conditions while enforcing strict internal service boundaries.

---

### Diagram 4: Service Boundaries & Domain Contracts

```mermaid
flowchart TD
    subgraph IdentityDomain["Identity & Access Domain (IS 01)"]
        Users["User & Role Management"]
        Tenants["Tenant Workspace Segregation"]
    end

    subgraph KnowledgeDomain["Knowledge & Sources Domain (IS 02)"]
        Quarantine["Candidate Upload Quarantine"]
        ApprovedSources["Approved Source Registry"]
        FactsRegister["Structured Claims Register"]
        Glossary["Brand Glossary & Rules"]
    end

    subgraph ContentDomain["Content & Revisions Domain (IS 03)"]
        Drafts["Draft Working Surface"]
        Versions["Immutable Version Store"]
        Hashing["SHA-256 Checksum Engine"]
    end

    subgraph OrchestrationDomain["Orchestration Domain (IS 13)"]
        JobManager["Review Job Dispatcher"]
        DepGraph["Dependency Execution Graph"]
    end

    subgraph FindingsDomain["Findings & Feedback Domain (IS 33)"]
        FindingNormalizer["Canonical Finding Normalizer"]
        PatchEngine["1-Click Suggestion Engine"]
        FeedbackLoop["Guideline Clarity Feedback"]
    end

    subgraph WorkflowDomain["Workflow & Audit Domain (IS 13, 32)"]
        StateMachine["State Transition Machine"]
        ApprovalSealer["Approval Cryptographic Sealer"]
        AuditLogger["Immutable Audit Log"]
    end

    IdentityDomain --> OrchestrationDomain
    KnowledgeDomain --> OrchestrationDomain
    ContentDomain --> OrchestrationDomain
    OrchestrationDomain --> FindingsDomain
    FindingsDomain --> WorkflowDomain
```

---

### Diagram 5: Request-Response Lifecycle for Content Reviews

```mermaid
sequenceDiagram
    autonumber
    actor Creator as Creator (Ananya)
    participant UI as Studio Web UI
    participant API as FastAPI Gateway
    participant Orch as Review Orchestrator
    participant Policy as Deterministic Engine
    participant RAG as Bounded RAG Retriever
    participant DB as SQLite / PostgreSQL

    Creator->>UI: Types copy & clicks "Run Governance Review"
    UI->>API: PUT /v1/content-items/{id}/text (content_text)
    API->>DB: Compute SHA-256, bump version, invalidate old approval
    API->>Orch: Trigger multi-stage review graph
    par Deterministic Pipeline
        Orch->>Policy: Scan prompt injection, glossary, date freshness
        Policy-->>Orch: Return deterministic blocker/warning findings
    and Bounded Semantic Pipeline
        Orch->>RAG: Retrieve approved source chunks (BM25 + Cosine)
        RAG-->>Orch: Return bounded excerpts & citations
    end
    Orch->>DB: Persist ReviewRun & CheckExecution records
    Orch-->>API: Return complete ReviewRun object
    API-->>UI: 200 OK (Render findings stream & visual indicators)
    UI-->>Creator: Display blockers, warnings, and suggested patches
```

---

### Diagram 6: Asynchronous Review Job Queue & Backpressure (IS 27)

```mermaid
sequenceDiagram
    autonumber
    actor Client as Client App / CMS
    participant API as FastAPI Ingestion
    participant Queue as Review Task Queue
    participant Worker as Background Worker
    participant Provider as Model Gateway

    Client->>API: POST /v1/content-items/{id}/reviews (async)
    API->>Queue: Enqueue task (idempotency_key, content_hash)
    API-->>Client: 202 Accepted (Job ID, status: queued)
    Queue->>Worker: Dispatch task under bounded concurrency
    Worker->>Provider: Run RAG claims check & tone evaluator
    alt Provider Timeout / Circuit Open
        Provider-->>Worker: 504 Gateway Timeout
        Worker->>Worker: Retry with exponential backoff & jitter
        Worker->>Worker: Fallback to local deterministic heuristics
    else Successful Inspection
        Provider-->>Worker: Schema-constrained JSON findings
    end
    Worker->>Queue: Acknowledge & commit findings
    Client->>API: GET /v1/reviews/{job_id}
    API-->>Client: 200 OK (status: completed, findings: [...])
```

---

### Diagram 7: Data Residency & Network Topology (IS 41)

```mermaid
flowchart LR
    subgraph CorporateBoundary["Corporate Network Boundary"]
        UserBrowser["User Browser (Creator / Reviewer)"]
    end

    subgraph CloudVPC["Tenant Isolated VPC (ap-south-1 Mumbai)"]
        LoadBalancer["Application Load Balancer"]
        APIServer["Inkloom API Monolith"]
        RelationalStore[("Canonical Store (PostgreSQL)")]
        LocalInference["Local Ollama / On-Prem Heuristic Engine"]
    end

    subgraph ExternalBoundary["External Hosted AI (Configurable IS 16)"]
        HostedLLM["Claude / OpenAI / Gemini (PII Redacted)"]
    end

    UserBrowser -->|"TLS 1.3 / OIDC Session"| LoadBalancer
    LoadBalancer --> APIServer
    APIServer --> RelationalStore
    APIServer --> LocalInference
    APIServer -.->|"Optional & Policy Controlled"| HostedLLM
```
