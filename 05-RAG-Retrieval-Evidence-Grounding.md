# 05. RAG Retrieval & Evidence Grounding

Blueprint Sections 12, 14 • Implementation Specifications IS 02, IS 06, IS 33 • ADR 004

---

## 📚 Bounded Retrieval Philosophy (ADR 004)

RAG must **never mean indiscriminately dumping unvetted files into a prompt**. Production retrieval is restricted exclusively to source documents explicitly approved by authorized brand owners with active effective date windows.

---

### Diagram 20: Source Document Ingestion & Quarantine Pipeline (IS 02)

```mermaid
flowchart TD
    Upload["Upload File (PDF / DOCX / TXT)"] --> Validation{"MIME & Magic Bytes Valid?<br/>Within File Size Quota?"}
    Validation -- "Failed" --> Reject["413/422 Rejection"]
    Validation -- "Passed" --> Quarantine["Stored in Upload Quarantine<br/>Status: CANDIDATE"]
    Quarantine --> Parser["Format-Specific Parser + OCR"]
    Parser --> Extract["Decompose into Semantic Chunks"]
    Extract --> OwnerReview["Brand Owner (Priya Nair) Review"]
    OwnerReview -- "Rejected" --> Discard["Status: REJECTED (Unindexed)"]
    OwnerReview -- "Approved + Effective Dates" --> Authoritative["Status: APPROVED<br/>Indexed into Canonical RAG Store"]
```

---

### Diagram 21: Hybrid Lexical (BM25) & Semantic Vector Indexing (IS 06)

```mermaid
flowchart LR
    ApprovedDoc["Approved Document"] --> Chunker["Semantic Boundary Chunker"]
    Chunker --> Chunk1["Chunk A: Ingredients & Purity"]
    Chunker --> Chunk2["Chunk B: Clinical Trial Results"]
    Chunker --> Chunk3["Chunk C: Packaging Guidelines"]

    Chunk1 --> BM25["BM25 Lexical Index (Exact SKUs/Terms)"]
    Chunk1 --> Dense["Vector Embeddings (Semantic Paraphrasing)"]
    Chunk2 --> BM25
    Chunk2 --> Dense
    Chunk3 --> BM25
    Chunk3 --> Dense
```

---

### Diagram 22: Bounded Evidence Packet Assembly Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Orch as Review Orchestrator
    participant RAG as RAG Retrieval Engine
    participant SourceDB as Approved Sources (Postgres)
    participant Model as Model Gateway

    Orch->>RAG: Query candidates for claim: "98.5% organic botanicals"
    RAG->>SourceDB: Filter: approval_state == 'APPROVED' AND effective_until > NOW()
    SourceDB-->>RAG: Return candidate chunks
    RAG->>RAG: Hybrid score & assemble Bounded Evidence Packet
    Note over RAG: Packet includes: source_id, title, version, section, excerpt
    RAG-->>Orch: Evidence Packet: [src-formulation-v2, "Spec v2.1", "98.5% certified"]
    Orch->>Model: Prompt: Compare copy against ONLY the supplied Evidence Packet
    Model-->>Orch: Schema-constrained claim evaluation citing src-formulation-v2
```

---

### Diagram 23: Active Source Conflict Resolution Protocol (IS 33)

```mermaid
flowchart TD
    Scan["Source Conflict Scanner (IS 33)"] --> Compare["Compare Active Claims across Approved Sources"]
    Compare --> ConflictDetected{"Contradiction Found?<br/>Spec v2.1: '98.5% Organic'<br/>Legacy Brief: '100% Organic'"}
    ConflictDetected -- "Yes" --> Halt["Halt Unilateral Automated Verification"]
    Halt --> Alert["Surface Visual Conflict Banner in Brand Library"]
    Halt --> Task["Route Conflict Task to Brand Owner (Priya Nair)"]
    Task --> Action["Owner supersedes legacy document & clarifies canonical fact"]
    ConflictDetected -- "No" --> Pass["Consistent Knowledge Base"]
```

---

### Diagram 24: Citation Validation & Abstention Decision Tree

```mermaid
flowchart TD
    ClaimInput["Extracted Marketing Claim"] --> SearchSources["Query Approved Evidence Packet"]
    SearchSources --> Found{"Matching Evidence Found?"}
    Found -- "Contradicted" --> FactualConflict["Emit CRITICAL_BLOCKER<br/>Category: FACTUAL_CONFLICT<br/>Cite approved source & exact contradiction"]
    Found -- "No Matching Source" --> AbstainPath{"Is Claim an Absolute Superlative?"}
    AbstainPath -- "Yes ('Number 1 in India')" --> Unsupported["Emit MAJOR_WARNING<br/>Category: UNSUPPORTED_CLAIM<br/>Request legal substantiation"]
    AbstainPath -- "No (Unknown Fact)" --> Abstain["Emit ConfidenceBand: ABSTAIN<br/>System abstains from declaring false; requests human review"]
    Found -- "Supported" --> Verified["Mark Grounded & Verified<br/>Status: PASSED"]
```
