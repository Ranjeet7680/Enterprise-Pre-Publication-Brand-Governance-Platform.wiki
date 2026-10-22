# 06. Visual Brand & Accessibility Governance

Blueprint Sections 18, 19 • Implementation Specifications IS 10, IS 11, IS 20

---

## 🎨 Visual Identity & Inclusive Design

Visual governance evaluates objective asset geometry, aspect ratio distortion, and deterministic WCAG 2.1 contrast formulas, rather than subjective aesthetic ratings.

---

### Diagram 25: Master Logo Geometry & Stretch Distortion Detector (IS 10)

```mermaid
flowchart TD
    UploadedImage["Campaign Graphic Uploaded (1080x1080)"] --> Vision["Visual Feature & Logo Detector"]
    Vision --> ExtractBox["Extract Bounding Box [20, 20, 260x140]"]
    ExtractBox --> CalcRatio["Calculate Detected Aspect Ratio: 260 / 140 = 1.85:1"]
    CalcRatio --> QuerySpec["Query Master Specification: expected = 3.50:1"]
    QuerySpec --> Compare{"|1.85 - 3.50| > 0.15 Tolerance?"}
    Compare -- "Yes (Distorted / Stretched)" --> FlagLogo["Emit CRITICAL_BLOCKER<br/>Category: VISUAL_IDENTITY<br/>Title: Distorted Logo Aspect Ratio (Logo Misuse)<br/>Bounding Box Rendered on Studio Canvas"]
    Compare -- "No (Uniform Scaling)" --> PassLogo["Pass: Logo Aspect Ratio Conforms"]
```

---

### Diagram 26: WCAG 2.1 Color Contrast Calculation Pipeline (IS 11)

```mermaid
flowchart LR
    subgraph ColorInput["Hex Input Pair"]
        TextHex["Text Color: #B0A090"]
        BgHex["Background: #F7F4EB"]
    end

    subgraph LuminanceCalculation["Relative Luminance Formula (sRGB)"]
        Normalize["sRGB -> Linear RGB (gamma = 2.4)"]
        LuminanceFormula["L = 0.2126*R + 0.7152*G + 0.0722*B"]
        RatioFormula["Ratio = (L1 + 0.05) / (L2 + 0.05)"]
    end

    subgraph ComplianceGate["WCAG 2.1 AA Standard"]
        Result["Calculated: 2.30 : 1"]
        CheckAA{"Ratio >= 4.5 : 1?"}
        FailAA["FAIL: Critical Blocker<br/>Remediation: Darken to #2C332D (7.4:1)"]
        PassAA["PASS: WCAG AA Certified"]
    end

    ColorInput --> Normalize
    Normalize --> LuminanceFormula
    LuminanceFormula --> RatioFormula
    RatioFormula --> Result
    Result --> CheckAA
    CheckAA -- "No (2.30 < 4.5)" --> FailAA
    CheckAA -- "Yes" --> PassAA
```

---

### Diagram 27: Alt-Text Generation & Human Edit Loop (IS 11)

```mermaid
sequenceDiagram
    autonumber
    actor Creator as Creator (Ananya)
    participant UI as Studio UI
    participant Vision as Vision Model Gateway
    participant Checker as Accessibility Engine

    Creator->>UI: Attaches product graphic without alt-text
    UI->>Checker: Run accessibility audit
    Checker->>Vision: Generate candidate descriptive alt-text
    Vision-->>Checker: "Product bottle of Nadi Radiant Dew Face Serum on slate stone with amla"
    Checker-->>UI: MAJOR_WARNING: Missing Alt-Text (Draft suggestion provided)
    Note over UI: Blueprint IS 11 requires mandatory human verification
    Creator->>UI: Reviews draft, adjusts description & confirms
    UI->>Checker: Alt-text committed to immutable metadata
    Checker-->>UI: Warning resolved & cleared
```
