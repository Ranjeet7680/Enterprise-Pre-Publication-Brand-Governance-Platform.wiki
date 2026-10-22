# 02. Canonical Data Model & Relational Schema

Blueprint Section 10 • Implementation Specifications IS 01, IS 02, IS 03, IS 26

---

## 🗄️ Relational Data Philosophy (ADR 002)

Workflow correctness depends on transactional state changes and strict schema evolution. Search indexes, embeddings, and derived metrics are secondary derived data that must be completely reconstructible from canonical relational tables.

---

### Diagram 8: Entity-Relationship Diagram (ERD)

```mermaid
erDiagram
    TENANT ||--o{ WORKSPACE : owns
    TENANT ||--o{ USER : contains
    WORKSPACE ||--o{ SOURCE_DOCUMENT : maintains
    WORKSPACE ||--o{ CONTENT_ITEM : contains
    WORKSPACE ||--o{ APPROVED_FACT : registers
    WORKSPACE ||--o{ TERM_ENTRY : enforces
    WORKSPACE ||--o{ VISUAL_ASSET : defines
    SOURCE_DOCUMENT ||--o{ SOURCE_CHUNK : decomposes_into
    CONTENT_ITEM ||--o{ CONTENT_VERSION : archives
    CONTENT_ITEM ||--o{ REVIEW_RUN : triggers
    CONTENT_ITEM ||--o{ COMMENT : attaches
    CONTENT_ITEM ||--o{ APPROVAL_RECORD : seals
    REVIEW_RUN ||--o{ FINDING : identifies
    FINDING ||--o{ FINDING_FEEDBACK : receives

    TENANT {
        string id PK
        string name
        datetime created_at
    }

    WORKSPACE {
        string id PK
        string tenant_id FK
        string name
        string default_locale
        int retention_days
        json provider_policy
        json tone_profile
    }

    SOURCE_DOCUMENT {
        string id PK
        string workspace_id FK
        string title
        string doc_type
        int current_version
        string approval_state
        string content_hash
        text raw_content
    }

    CONTENT_ITEM {
        string id PK
        string workspace_id FK
        string title
        string channel
        string locale
        int current_version
        string current_hash
        string status
    }

    APPROVAL_RECORD {
        string id PK
        string content_item_id FK
        int content_version
        string content_hash
        string approver_id
        string decision
        text rationale
        datetime timestamp
    }

    FINDING {
        string id PK
        string review_run_id FK
        string category
        string severity
        string status
        text explanation
        string suggested_replacement
    }
```

---

### Diagram 9: Content Versioning & Immutable Hash Chain (IS 03)

```mermaid
flowchart TD
    subgraph SubmissionV1["Content Version v1 (Draft)"]
        Text1["Copy: 'Try GlowSerum Plus...'"]
        Hash1["SHA-256: 3a9f...b01"]
        Run1["Review Run #1 (2 Blockers)"]
    end

    subgraph PatchOperation["1-Click Patch Applied"]
        Suggestion["Suggestion: 'Nadi Radiant Dew Face Serum'"]
        ApplyAction["Replace Flagged Span (Offset 4..18)"]
    end

    subgraph SubmissionV2["Content Version v2 (Immutable Re-audit)"]
        Text2["Copy: 'Try Nadi Radiant Dew Face Serum...'"]
        Hash2["SHA-256: e74c...a89"]
        Run2["Review Run #2 (0 Blockers)"]
        Approval["Manager Approval Bound to Hash2"]
    end

    Text1 --> Hash1
    Hash1 --> Run1
    Run1 --> Suggestion
    Suggestion --> ApplyAction
    ApplyAction --> Text2
    Text2 --> Hash2
    Hash2 --> Run2
    Run2 --> Approval
```

---

### Diagram 10: Canonical Finding Schema & Evidence Traceability (IS 33)

```mermaid
flowchart LR
    subgraph FindingObject["Canonical Finding Record (IS 33)"]
        FID["Finding ID: find-901"]
        Cat["Category: TERMINOLOGY"]
        Sev["Severity: CRITICAL_BLOCKER"]
        Status["Status: OPEN"]
        Span["Text Span: 'GlowSerum Plus' [4..18]"]
        Expl["Explanation: Legacy product name retired Q1 2026."]
        Patch["Patch: 'Nadi Radiant Dew Face Serum'"]
    end

    subgraph EvidenceChain["Approved Citation Packet (IS 06)"]
        SID["Source ID: src-brand-guide-v2"]
        Ver["Source Version: 2"]
        Title["Doc: Brand Glossary & Terminology Guide"]
        Sec["Section: Approved Product Naming"]
        Quote["Excerpt: 'Use Nadi Radiant Dew Face Serum instead of GlowSerum Plus.'"]
    end

    FindingObject --> EvidenceChain
```
