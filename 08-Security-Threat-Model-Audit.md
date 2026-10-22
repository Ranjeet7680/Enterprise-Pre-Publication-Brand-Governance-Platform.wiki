# 08. Security, Threat Model & Audit Architecture

Blueprint Section 37 • Implementation Specifications IS 17, IS 18, IS 19, IS 32, IS 47

---

## 🛡️ Security Philosophy & Trust Boundaries

The system treats all user inputs, uploaded source documents, and external model responses as **untrusted data**. Strict tenant isolation, data minimization, and immutable audit logs guarantee non-repudiation and prevent data poisoning.

---

### Diagram 31: Threat Model Trust Boundaries & Mitigations

```mermaid
flowchart TD
    subgraph UntrustedZone["Untrusted Input Boundary"]
        AttackerInput["Prompt Injection in Text / PDF Uploads"]
        MaliciousActor["Cross-Tenant Data Probe"]
    end

    subgraph DefenseBoundary["Security Isolation Perimeters"]
        RegexFilter["Deterministic Prompt Injection Scanner"]
        TenantGuard["Tenant Context Derived from Token (Never Client ID)"]
        ParserSandbox["Isolated Document Parser (No Network Egress)"]
    end

    subgraph CoreZone["Protected Canonical Enclave"]
        AppEngine["FastAPI Workflow Engine"]
        RelationalDB[("PostgreSQL Canonical Database")]
        AuditLog[("Immutable Audit Trail")]
    end

    AttackerInput -->|"Blocked at Gateway"| RegexFilter
    MaliciousActor -->|"Filtered by SQL Tenant Predicate"| TenantGuard
    RegexFilter --> AppEngine
    TenantGuard --> AppEngine
    AppEngine --> RelationalDB
    AppEngine --> AuditLog
```

---

### Diagram 32: Immutable Audit Event Architecture (IS 32)

```mermaid
flowchart LR
    subgraph TriggeringEvents["Governance Events"]
        E1["CONTENT_SUBMITTED"]
        E2["REVIEW_RUN_COMPLETED"]
        E3["FINDING_OVERRIDDEN"]
        E4["APPROVAL_RECORD_SEALED"]
    end

    subgraph AuditPipeline["Audit Event Ingestion"]
        Enricher["Enrich with Actor ID, Role, Request ID, Timestamp"]
        Redactor["Redact Sensitive Secrets & Full Draft Text"]
        Hasher["Compute Event Cryptographic Checksum"]
    end

    subgraph ImmutableLog["Audit Trail Store (Read-Only)"]
        AuditTable[("Relational Audit Log Table")]
        SIEM["Corporate SIEM / Webhook Dispatch"]
    end

    TriggeringEvents --> Enricher
    Enricher --> Redactor
    Redactor --> Hasher
    Hasher --> AuditTable
    Hasher --> SIEM
```

---

### Diagram 33: Incident Response & Circuit Breaker Runbook (IS 19 & Runbooks)

```mermaid
flowchart TD
    ExternalFailure["External AI Provider 5xx / Latency > 5000ms"] --> Circuit{"Circuit Breaker State"}
    Circuit -- "Threshold Exceeded (3 Failures)" --> OpenCircuit["Trip Circuit: OPEN"]
    OpenCircuit --> Failover["Failover to inkloom-local-engine"]
    Failover --> RunDeterministic["Execute Deterministic Baseline Checks (100% Uptime)"]
    RunDeterministic --> MarkAdvisory["Mark AI Checks as 'Unavailable / Degraded'"]
    MarkAdvisory --> AlertAdmin["Log Alert in Incident Monitor"]
    Circuit -- "Normal Operation" --> ClosedCircuit["Maintain External Model Gateway"]
```
