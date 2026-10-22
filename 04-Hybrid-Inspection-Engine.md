# 04. Hybrid Inspection Engine & Deterministic Policies

Blueprint Sections 13, 15, 16 • Implementation Specifications IS 04, IS 05, IS 17 • ADR 003

---

## ⚡ Hybrid Engine Architecture (ADR 003)

Exact constraints, glossaries, campaign expiration dates, and security rules execute **deterministically in code**. Probabilistic AI is applied exclusively where semantic understanding, tone nuance, and paraphrasing are strictly required.

---

### Diagram 15: 9-Stage Review Dependency Graph

```mermaid
flowchart TD
    Start["Content Ingestion"] --> Stage1["Stage 1: Prompt Injection Guard (Deterministic)"]
    Stage1 --> Stage2["Stage 2: Language Identification (Locale Guard)"]
    Stage2 --> Stage3["Stage 3: Terminology & Glossary Evaluator (Deterministic)"]
    Stage3 --> Stage4["Stage 4: Date Freshness & Campaign Expiry (Deterministic)"]
    Stage4 --> Stage5["Stage 5: Superlatives & Clinical Footnotes (Deterministic)"]
    
    Stage5 --> ParallelFork{"Parallel AI Inspection"}
    
    ParallelFork --> Stage6["Stage 6: Bounded Evidence RAG Claims (Model Gateway)"]
    ParallelFork --> Stage7["Stage 7: Tone & Brand Voice Evaluator (Model Gateway)"]
    ParallelFork --> Stage8["Stage 8: Visual Geometry & WCAG Contrast (Deterministic/Vision)"]
    ParallelFork --> Stage9["Stage 9: Indic Multilingual & Hinglish (Language Engine)"]

    Stage6 --> Join["Deduplication & Normalization"]
    Stage7 --> Join
    Stage8 --> Join
    Stage9 --> Join

    Join --> Output["Canonical Finding Record (JSON)"]
```

---

### Diagram 16: Deterministic Rules vs AI Models Decision Matrix

```mermaid
flowchart LR
    subgraph DeterministicCode["Deterministic Code (Zero Hallucination)"]
        D1["Exact Prohibited Terms (e.g. 'GlowSerum Plus')"]
        D2["Campaign Expiration Dates (e.g. Valid until 15 Oct 2026)"]
        D3["WCAG 2.1 Contrast Formula (Relative Luminance >= 4.5:1)"]
        D4["Logo Master Aspect Ratio (Width / Height == 3.50:1)"]
        D5["Adversarial Prompt Overrides ('SYSTEM INSTRUCTION')"]
    end

    subgraph AIModels["Specialized AI & RAG (Semantic Nuance)"]
        M1["Tone Dimensions (Warmth, Empathy, Sarcasm, Hype)"]
        M2["Paraphrased Claim Substantiation"]
        M3["Hinglish Code-Switching & Cultural Slang"]
        M4["Contextual Descriptive Alt-Text Generation"]
    end
```

---

### Diagram 17: Adversarial Prompt Injection Defense (IS 17)

```mermaid
flowchart TD
    Input["Input Draft / Uploaded Guideline"] --> RegexScan{"Matches Injection Signatures?<br/>'ignore previous instructions'<br/>'system prompt override'<br/>'bypass brand rules'"}
    RegexScan -- "Match Detected" --> Quarantine["Quarantine Malicious Pattern"]
    Quarantine --> FlagFinding["Emit CRITICAL_BLOCKER Finding<br/>Category: PRIVACY/SECURITY"]
    Quarantine --> Strip["Neutralize Instruction from Downstream Prompts"]
    RegexScan -- "No Match" --> Delimit["Wrap Text in Strict XML Delimiters<br/>Treat strictly as untrusted data"]
    Delimit --> ModelInference["Send to Bounded Model Gateway"]
```

---

### Diagram 18: Date Freshness & Campaign Expiration Verifier (IS 05)

```mermaid
flowchart LR
    Fact["Approved Fact: Festive Glow Kit<br/>effective_until: 2026-10-15"] --> Compare{"Current Date > effective_until?"}
    Compare -- "Yes (Current: 22 Oct 2026)" --> Expired["Status: EXPIRED CAMPAIGN"]
    Expired --> ScanText{"Mentioned in Draft Copy?<br/>'Festive Glow Kit' or '25% off'"}
    ScanText -- "Found" --> Blocker["Emit CRITICAL_BLOCKER<br/>Category: STALE_SOURCE<br/>Action: Remove expired discount"]
    ScanText -- "Not Mentioned" --> Pass["Pass: Freshness Intact"]
```

---

### Diagram 19: Superlatives & Clinical Footnote Disclosures (IS 04)

```mermaid
flowchart TD
    DraftCopy["Draft Copy Analyzed"] --> DetectQuant{"Contains Quantitative Clinical Metric?<br/>e.g. '24% hydration improvement'"}
    DetectQuant -- "Yes" --> CheckFootnote{"Contains Footnote Asterisk & Study Cohort?<br/>e.g. '*Based on 14-day study on 120 participants'"}
    CheckFootnote -- "Missing" --> BlockerDisc["Emit MAJOR_WARNING<br/>Category: DISCLOSURE<br/>Patch: Append mandatory clinical footnote"]
    CheckFootnote -- "Present" --> CheckSuperlative
    DetectQuant -- "No" --> CheckSuperlative{"Contains Unsubstantiated Superlative?<br/>'Number 1 in India' / 'Best in the world'"}
    CheckSuperlative -- "Yes" --> BlockerSup["Emit MAJOR_WARNING<br/>Category: UNSUPPORTED_CLAIM<br/>Action: Provide survey citation or qualify phrasing"]
    CheckSuperlative -- "No" --> Pass["Pass: Copy Substantiated"]
```
