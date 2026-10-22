### [Inkloom AI Wiki](Home)

* **[Master Overview](Home)**
* **[01. High-Level Architecture](01-High-Level-Architecture)**
  * [Platform Architecture](01-High-Level-Architecture#-diagram-4-service-boundaries--domain-contracts)
  * [Request Lifecycle](01-High-Level-Architecture#-diagram-5-request-response-lifecycle-for-content-reviews)
  * [Async Job Queue](01-High-Level-Architecture#-diagram-6-asynchronous-review-job-queue--backpressure-is-27)
  * [Network Topology](01-High-Level-Architecture#-diagram-7-data-residency--network-topology-is-41)
* **[02. Canonical Data Model](02-Canonical-Data-Model)**
  * [Entity-Relationship Diagram](02-Canonical-Data-Model#-diagram-8-entity-relationship-diagram-erd)
  * [Version Hashing Chain](02-Canonical-Data-Model#-diagram-9-content-versioning--immutable-hash-chain-is-03)
  * [Finding Schema](02-Canonical-Data-Model#-diagram-10-canonical-finding-schema--evidence-traceability-is-33)
* **[03. Review State Machine](03-Review-State-Machine)**
  * [State Transitions](03-Review-State-Machine#-diagram-11-workflow-state-machine-lifecycle)
  * [Approval Preconditions](03-Review-State-Machine#-diagram-12-approval-precondition-gate-decision-tree)
  * [Invalidation Cycle](03-Review-State-Machine#-diagram-13-the-post-approval-invalidation-cycle)
  * [Human Override](03-Review-State-Machine#-diagram-14-human-override-protocol--audit-escalation-is-36)
* **[04. Hybrid Inspection Engine](04-Hybrid-Inspection-Engine)**
  * [9-Stage Review Graph](04-Hybrid-Inspection-Engine#-diagram-15-9-stage-review-dependency-graph)
  * [Rules vs AI Matrix](04-Hybrid-Inspection-Engine#-diagram-16-deterministic-rules-vs-ai-models-decision-matrix)
  * [Prompt Injection Guard](04-Hybrid-Inspection-Engine#-diagram-17-adversarial-prompt-injection-defense-is-17)
  * [Date Freshness Verifier](04-Hybrid-Inspection-Engine#-diagram-18-date-freshness--campaign-expiration-verifier-is-05)
  * [Superlatives & Disclosures](04-Hybrid-Inspection-Engine#-diagram-19-superlatives--clinical-footnote-disclosures-is-04)
* **[05. RAG Retrieval & Evidence](05-RAG-Retrieval-Evidence-Grounding)**
  * [Source Quarantine](05-RAG-Retrieval-Evidence-Grounding#-diagram-20-source-document-ingestion--quarantine-pipeline-is-02)
  * [Semantic Chunking](05-RAG-Retrieval-Evidence-Grounding#-diagram-21-hybrid-lexical-bm25--semantic-vector-indexing-is-06)
  * [Evidence Packet Assembly](05-RAG-Retrieval-Evidence-Grounding#-diagram-22-bounded-evidence-packet-assembly-sequence)
  * [Source Conflict Resolution](05-RAG-Retrieval-Evidence-Grounding#-diagram-23-active-source-conflict-resolution-protocol-is-33)
  * [Citation Validation](05-RAG-Retrieval-Evidence-Grounding#-diagram-24-citation-validation--abstention-decision-tree)
* **[06. Visual & Accessibility](06-Visual-and-Accessibility-Governance)**
  * [Logo Aspect Ratio](06-Visual-and-Accessibility-Governance#-diagram-25-master-logo-geometry--stretch-distortion-detector-is-10)
  * [WCAG 2.1 Contrast (4.5:1)](06-Visual-and-Accessibility-Governance#-diagram-26-wcag-21-color-contrast-calculation-pipeline-is-11)
  * [Alt-Text Verification](06-Visual-and-Accessibility-Governance#-diagram-27-alt-text-generation--human-edit-loop-is-11)
* **[07. Indian Languages & Voice](07-Indian-Languages-and-Voice-Safety)**
  * [Indic Language Engine](07-Indian-Languages-and-Voice-Safety#-diagram-28-indic-language-evaluation-architecture-is-12)
  * [Hinglish Code-Switching](07-Indian-Languages-and-Voice-Safety#-diagram-29-hinglish-code-switching--botanical-term-preservation-flow)
  * [Voice Dictation Safety](07-Indian-Languages-and-Voice-Safety#-diagram-30-voice-dictation--audio-safety-protocol-is-38)
* **[08. Security & Threat Model](08-Security-Threat-Model-Audit)**
  * [Trust Boundaries](08-Security-Threat-Model-Audit#-diagram-31-threat-model-trust-boundaries--mitigations)
  * [Audit Architecture](08-Security-Threat-Model-Audit#-diagram-32-immutable-audit-event-architecture-is-32)
  * [Circuit Breaker Runbook](08-Security-Threat-Model-Audit#-diagram-33-incident-response--circuit-breaker-runbook-is-19--runbooks)
* **[09. Blueprint Scenarios](09-End-to-End-Blueprint-Scenarios)**
  * [10 Test Scenarios Matrix](09-End-to-End-Blueprint-Scenarios#-diagram-34-10-blueprint-scenarios-execution-matrix)
  * [Quality Gates Runner](09-End-to-End-Blueprint-Scenarios#-diagram-35-quality-gates-benchmark-pipeline-is-23)

---
[Return to GitHub Code](https://github.com/Ranjeet7680/Enterprise-Pre-Publication-Brand-Governance-Platform)
