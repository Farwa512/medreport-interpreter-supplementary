# Codebook — MedReport Interpreter Maintainability Survey

## Study Reference
**Paper:** A Scoring Algorithm for Design-Level Maintainability of AI-Powered Healthcare Applications: An Expert-Driven Empirical Study
**Authors:** Umm-e-Farwa and Abqa Javed, Department of Computer Science, University of Engineering and Technology, Lahore, Pakistan

---

## Files

| File | Panel | Rows in file | Respondents | Description |
|------|-------|--------------|-------------|-------------|
| `SE panel.csv` | Software engineering experts | 67 | 60 | Main expert panel. The 7 rows without a `Consent` value are completely empty export rows and are ignored. Of the 60 respondents, 59 returned Likert data and 57 answered every Likert item; these 57 are scenarios C0–C56 in the paper. |
| `Clinician panel.csv` | Healthcare professionals | 26 | 21 | Clinician sub-panel, collected with a separate form. The 5 rows without a `Consent` value are completely empty export rows and are ignored. |
| `Survey Instrument.pdf` | — | — | — | The questionnaire exactly as shown to respondents. |
| `MedReport_ClassDiagram.pdf` / `.drawio` | — | — | — | The refined class diagram shown as Figure 2 in the paper. |

Columns `Unnamed: 31` to `Unnamed: 35` in both CSV files are empty and can be ignored.

### Evaluated version and refined design
Respondents rated an earlier version of the class diagram. The question wording therefore uses the earlier names (for example `ModelManager`, `AuditLogger`, `HistoricalAnalyzer`). The paper's Figure 2 shows the design as refined after the survey; Table 6 of the paper maps each earlier name to its counterpart in the refined design. All scores and statistics in the paper are computed from these ratings of the evaluated version.

---

## Column Definitions

Both CSV files use the column headers exported from the survey form. Likert columns are headed `<section> [Qn. <question text>]`.

### Background columns

| Column header | Description | Values |
|---------------|-------------|--------|
| `Timestamp` | Submission time | `M/D/YYYY HH:MM:SS` |
| `Consent` | Mandatory consent item | Consent statement text (empty rows carry no response) |
| `Current role` | Respondent's current role | Free text |
| `Years working with OOP / UML design` | OOP/UML experience | `Less than 1 year`, `1–3 years`, `4–7 years`, `8+ years` |
| `Familiarity with AI system quality / maintainability` | Self-reported familiarity | `None — first time`, `Basic awareness`, `Working knowledge`, `Expert level` |
| `Exposure to healthcare / medical software systems` | Healthcare software exposure | `Academic / coursework only`, `Some industry exposure`, `Significant experience` |

### Likert items (1–5)

`1` = Strongly Disagree, `2` = Disagree, `3` = Neutral, `4` = Agree, `5` = Strongly Agree.

| Item | Survey section | Used in score | Question text |
|------|----------------|---------------|---------------|
| Q1 | M5 | Retrainability | The separation of ModelManager and MonitoringService supports safe, independent retraining. |
| Q2 | M5 | Retrainability | The rollback(version) method is sufficient to recover from failed deployment. |
| Q3 | M5 | Monitorability | MonitoringService tracking methods provide adequate coverage to detect degradation. |
| Q4 | M5 | Monitorability | The alertDegradation() method triggering ModelManager is a clean design. |
| Q6 | M4 | Reproducibility | AuditLogger captures sufficient info to reconstruct past interpretation sessions. |
| Q7 | M4 | Reproducibility | Storing fileHash is necessary for verifying input integrity. |
| Q8 | M4 | Reproducibility | AuditLogger design as a separate class is correct for independent audit concerns. |
| Q10 | M2 | Explainability | explainAbnormality() is correctly placed and has the right parameters. |
| Q11 | M2 | Explainability | RAGEngine.groundResponse() meaningfully supports explainability. |
| Q12 | M2 | Explainability | Using subclasses (Layman/Clinical) is correct for different audiences. |
| Q13 | M2 | Reproducibility | sessionId/modelVersion + AuditLogger are sufficient for reproduction. |
| Q15 | M1 & M3 | Monitorability | OCR confidence attribute is a meaningful signal for quality degradation. |
| Q16 | M1 & M3 | Reproducibility | Redundant fileHash storage is justified for verification. |
| Q17 | M1 & M3 | Explainability | Trend classification labels (Stable/Recovering) contribute to explainability. |
| Q18 | M1 & M3 | Not used in any score | Independent design of HistoricalAnalyzer from the AI model is correct. |
| Q19 | Overall | Outcome (overall maintainability) | Retrainability: Supports model retraining as a routine, low-risk operation. |
| Q20 | Overall | Outcome (overall maintainability) | Reproducibility: Traces every output via AuditLogger and fileHash. |
| Q21 | Overall | Outcome (overall maintainability) | Explainability: Delivers appropriate explainability for medical AI. |
| Q22 | Overall | Outcome (overall maintainability) | Monitorability: Design is sufficient to prevent silent AI degradation. |

### Categorical items

| Item | Question | Values |
|------|----------|--------|
| Q23 | Which characteristic is LEAST well-supported by the current class design? | `Retrainability`, `Reproducibility`, `Explainability`, `Monitorability` |
| Q24 | Would you use this class diagram as a reference OOP design for building a similar system? | `Yes, as-is`, `Yes, with modifications`, `No` |

### Open-ended items

| Item | Question |
|------|----------|
| Q5 | What additional attribute or method, if any, would strengthen M5's retrainability or monitorability? |
| Q9 | Is there any data that AuditLogger is currently NOT storing that would be critical? |
| Q14 | Is there an explainability concern in this module that the design does NOT address? |
| Q25 | Suggest one specific change to the class diagram that would most improve the system. |

---

## Score Computation (paper Section 3.4)

Each Likert response is normalised to 0–1 with `s = (x − 1) / 4`, and each characteristic is the unweighted mean of its items:

| Characteristic | Items |
|----------------|-------|
| Retrainability | Q1, Q2 |
| Reproducibility | Q6, Q7, Q8, Q13, Q16 |
| Explainability | Q10, Q11, Q12, Q17 |
| Monitorability | Q3, Q4, Q15 |
| Overall maintainability (regression outcome) | mean of Q19–Q22 |

Explanation Fidelity (EF) has no survey item. It is a binary presence check read from the class diagram (Step 2 of Algorithm 1) and is **not** averaged into the Explainability score.

---

## Missing Data and Sample Sizes

- Main panel: 60 respondents consented; 59 returned Likert data; 57 answered every Likert item. The regression, reliability and sensitivity analyses use these 57 scenarios. Inter-rater reliability for Q19–Q22 uses all 59 respondents with Likert data.
- Q23 was answered by 58 respondents and Q24 by 59. The healthcare-exposure item was answered by 57 of the 60 respondents.
- Blank open-ended responses mean the respondent left the field empty; they are treated as missing, not as a negative answer.
- The clinician sub-panel (21 respondents) is not part of the 57-scenario regression; it is used only for the Mann–Whitney U comparison (paper Section 4.8).
