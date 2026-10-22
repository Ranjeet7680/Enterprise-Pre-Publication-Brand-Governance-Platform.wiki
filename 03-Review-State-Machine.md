# 03. Review State Machine & Cryptographic Approvals

Blueprint Section 5 • Implementation Specifications IS 13, IS 36 • ADR 005

---

## 🔒 Server-Enforced Governance States (ADR 005)

Governance workflow states are **server-enforced cryptographic contracts**, not client-side UI decorations. Consequential transitions require authenticated human roles, zero active blockers, and an exact content hash stamp.

---

### Diagram 11: Workflow State Machine Lifecycle

```mermaid
stateDiagram-v2
    [*] --> DRAFT : Creator initializes asset
    DRAFT --> IN_REVIEW : Submit for governance audit
    IN_REVIEW --> CHANGES_REQUESTED : Critical blockers identified
    IN_REVIEW --> REJECTED : Policy violation unresolvable
    CHANGES_REQUESTED --> RESUBMITTED : Creator accepts patch / edits text
    RESUBMITTED --> IN_REVIEW : Automated re-audit triggered
    IN_REVIEW --> APPROVED : 0 Blockers + Authorized Sign-off
    APPROVED --> RESUBMITTED : Any edit post-approval (Invalidation)
    APPROVED --> ARCHIVED : Campaign period concludes
    REJECTED --> [*]
    ARCHIVED --> [*]
```

---

### Diagram 12: Approval Precondition Gate Decision Tree

```mermaid
flowchart TD
    Start["Initiate Content Approval"] --> CheckRole{"Is Actor Role<br/>Reviewer / Manager / Admin?"}
    CheckRole -- "No (Creator/Agency)" --> BlockRole["403 Forbidden: Creators cannot self-approve"]
    CheckRole -- "Yes" --> CheckBlockers{"Active Critical Blockers Count == 0?"}
    CheckBlockers -- "No (> 0 Blockers)" --> CheckOverride{"Recorded Formal<br/>Manager Override Exists?"}
    CheckOverride -- "No" --> BlockApprove["409 Conflict: Cannot approve with active blockers"]
    CheckOverride -- "Yes (Rationale Logged)" --> CheckHash
    CheckBlockers -- "Yes (Clean Audit)" --> CheckHash{"Content Hash Matches<br/>Reviewed Version Hash?"}
    CheckHash -- "Mismatch" --> BlockHash["409 Conflict: Stale version audit mismatch"]
    CheckHash -- "Matches" --> StampApproval["Cryptographically Sign Approval Record<br/>Status: APPROVED"]
```

---

### Diagram 13: The Post-Approval Invalidation Cycle

```mermaid
flowchart TD
    subgraph ApprovedState["Approved Asset Version v1"]
        ContentV1["Content: 'Nadi Radiant Dew Face Serum...'"]
        HashV1["SHA-256: 48f9...d2e"]
        StatusV1["Status: APPROVED"]
        Signature["Signed by: Priya Nair (Manager)"]
    end

    subgraph EditAction["Unauthorized or Authorized Post-Approval Edit"]
        Edit["Writer alters single character in editor"]
    end

    subgraph InvalidationResult["Automatic System Response (IS 13)"]
        NewVer["Version Incremented to v2"]
        NewHash["New SHA-256: 91ba...e40"]
        VoidSig["Approval Signature VOIDED"]
        ResetStatus["Status reset to: RESUBMITTED / IN_REVIEW"]
        ReAudit["Full 9-Stage Audit Automatically Triggered"]
    end

    ContentV1 --> Edit
    Edit --> NewVer
    NewVer --> NewHash
    NewHash --> VoidSig
    VoidSig --> ResetStatus
    ResetStatus --> ReAudit
```

---

### Diagram 14: Human Override Protocol & Audit Escalation (IS 36)

```mermaid
sequenceDiagram
    autonumber
    actor Creator as Creator (Ananya)
    actor Manager as Brand Manager (Priya)
    participant UI as Studio UI
    participant API as FastAPI Gateway
    participant Audit as Immutable Audit Log

    Creator->>UI: Requests override on Critical Blocker
    UI-->>Creator: Button disabled (Role insufficient)
    Manager->>UI: Logs in as Brand Manager / Admin
    UI->>Manager: Displays active "Override..." action
    Manager->>UI: Inputs mandatory rationale (min 10 chars)
    UI->>API: POST /v1/findings/{id}/override
    Note over API: Verifies Manager role & rationale length >= 10
    API->>Audit: Log FINDING_OVERRIDDEN event with actor ID & rationale
    API-->>UI: 200 OK (Status: OVERRIDDEN, Blocker count decremented)
    UI-->>Manager: UI unlocks "Approve Content" action
```
