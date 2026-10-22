# 07. Indian Languages & Voice Safety

Blueprint Sections 20, 38 • Implementation Specifications IS 12, IS 38

---

## 🇮🇳 Multilingual & Indic Dialect Governance

Indian language support is treated as a **core governance capability**, not an automatic machine-translation toggle. The engine evaluates script fidelity, preserves original botanical naming, and handles mixed Hinglish code-switching.

---

### Diagram 28: Indic Language Evaluation Architecture (IS 12)

```mermaid
flowchart TD
    InputText["Multilingual Copy Ingestion"] --> LangDetect["Script & Language Identification"]
    LangDetect --> Branch{"Detected Target Dialect"}
    Branch -- "Devanagari (hi-IN)" --> HindiAuditor["Hindi Linguistic & Terminology Engine"]
    Branch -- "Tamil (ta-IN)" --> TamilAuditor["Tamil Linguistic & Morphology Engine"]
    Branch -- "Telugu (te-IN)" --> TeluguAuditor["Telugu Linguistic & Honorifics Engine"]
    Branch -- "Latin Script (Hinglish)" --> CodeSwitchingAuditor["Code-Switching Nuance Evaluator"]

    HindiAuditor --> BoundedCheck["Verify Against Approved Localized Sources"]
    TamilAuditor --> BoundedCheck
    TeluguAuditor --> BoundedCheck
    CodeSwitchingAuditor --> BoundedCheck

    BoundedCheck --> OutputFinding["Emit Localized Governance Findings"]
```

---

### Diagram 29: Hinglish Code-Switching & Botanical Term Preservation Flow

```mermaid
flowchart LR
    subgraph CopyInput["Hinglish Social Reel Caption"]
        InputPhrase["'Nadi Radiant Dew se payein nikhra glowing chehra har din! Yeh hai apka asli glowing raaz.'"]
    end

    subgraph EvaluationLogic["Nuance Evaluation Protocol"]
        Tokenize["Preserve Devanagari / Latin Tokens"]
        CheckTerm["Verify Master Product Term ('Nadi Radiant Dew')"]
        CheckColloquial["Analyze Colloquial Hype ('asli glowing raaz')"]
    end

    subgraph Outcome["Governance Action"]
        AbstainAction["Abstain from destructive script transliteration"]
        Advisory["Emit MINOR_ADVISORY: Maintain verified botanical phrasing"]
    end

    CopyInput --> Tokenize
    Tokenize --> CheckTerm
    CheckTerm --> CheckColloquial
    CheckColloquial --> AbstainAction
    CheckColloquial --> Advisory
```

---

### Diagram 30: Voice Dictation & Audio Safety Protocol (IS 38)

```mermaid
sequenceDiagram
    autonumber
    actor Creator as Creator (Ananya)
    participant Mic as Audio Microphone
    participant WebSpeech as Web Speech API
    participant Modal as Voice Dictation Modal
    participant Studio as Content Editor
    participant StateMachine as Approval State Machine

    Creator->>Mic: Speaks draft copy in Hindi/English
    Mic->>WebSpeech: Real-time audio stream (frequency visualization)
    WebSpeech-->>Modal: Generates candidate transcript
    Note over Modal: Blueprint Section 38 Voice Safety Rule
    Note over Modal: Voice is an input convenience, never an authority channel
    Creator->>Modal: Reviews and manually edits transcript
    Creator->>Modal: Clicks "Apply to Editor"
    Modal->>Studio: Inserts text into mutable draft
    Creator->>Mic: Speaks "Approve this version"
    Mic-->>StateMachine: Voice command rejected
    Note over StateMachine: Consequential actions (Approve, Reject, Delete) require visible manual UI interaction
```
