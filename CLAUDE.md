# Medical Coding Assistant — Agent Context

## What This Project Does

Automated medical coding pipeline for healthcare facilities. Ingests clinical encounter
notes (physician documentation), extracts diagnoses and procedures, maps them to
standardized billing codes (ICD-10-CM and CPT), validates the code set for compliance,
and routes uncertain cases to human coders.

## Domain Knowledge

### ICD-10-CM Coding Rules
- **Principal diagnosis**: The condition established after study to be chiefly responsible
  for the hospital admission (UHDDS definition). Only for inpatient.
- **Sequencing**: Principal diagnosis is always listed first. Secondary diagnoses follow
  in order of clinical significance.
- **Uncertain diagnoses (inpatient)**: Code as if confirmed — "possible MI" codes as MI
  for inpatient admissions (UHDDS guideline 11c). OPPOSITE rule for outpatient.
- **Uncertain diagnoses (outpatient)**: Code only what is documented as confirmed.
  Code symptoms instead of "possible" diagnoses.
- **Combination codes**: ICD-10-CM often has single codes that capture two conditions
  together (e.g., E11.65 = Type 2 DM with hyperglycemia). Always prefer over two codes.
- **7th character extensions**: Required for injury/trauma codes (A=initial, D=subsequent, S=sequela)
  and some obstetric codes.

### CPT Coding Rules
- **E/M codes (99202-99215)**: Determined by MDM (Medical Decision Making) complexity
  or total time. For new patients: 3 elements. For established: 2 of 3 elements.
- **Surgical package**: Global surgical package includes pre/post-op care.
  Don't bill E/M on same day as procedure unless significant separate service (modifier -25).
- **Modifier -59**: Distinct procedural service. Use when procedures would normally be
  bundled under NCCI but were legitimately separate.
- **Modifier -51**: Multiple procedures. Apply to secondary procedures when billing
  multiple surgeries same session.

### NCCI (National Correct Coding Initiative)
- CMS publishes quarterly tables of code pairs that bundle together.
- Column 1 = comprehensive code (billed), Column 2 = component (cannot bill separately).
- Some edits can be overridden with modifier -59 or -X{EPSU} modifiers.

### Documentation Requirements
- **CC (Complication/Comorbidity)**: Secondary diagnosis that increases DRG payment.
  Must be documented as affecting care, not just historical.
- **MCC (Major CC)**: Higher-weight secondary diagnosis. Same documentation rules.
- **POA (Present on Admission)**: Required for inpatient claims. Indicates if secondary
  diagnosis was present at admission or developed during stay.

## File Locations

| Path | Contents |
|---|---|
| `data/input/` | Raw encounter notes (.txt or .json) — drop files here |
| `data/output/parsed/` | Regex-extracted raw clinical data |
| `data/output/entities/` | AI-normalized clinical entities |
| `data/output/worksheets/` | Coding worksheets with proposed codes |
| `data/output/review_queue.json` | Cases needing human review |
| `data/output/review_packages/` | Detailed review materials |
| `data/output/final/` | Approved billing-ready code sets |
| `data/output/reports/` | Daily and monthly accuracy reports |
| `data/reference/` | ICD-10 and CPT reference data |

## Coding Worksheet Schema

Each worksheet at `data/output/worksheets/<case_id>_worksheet.json` should contain:

```json
{
  "case_id": "string",
  "patient_id": "string",
  "encounter_date": "YYYY-MM-DD",
  "encounter_type": "inpatient|outpatient|office_visit|emergency",
  "proposed_codes": [
    {
      "code": "I21.02",
      "system": "ICD-10-CM",
      "description": "...",
      "sequence_position": 1,
      "confidence": "high|medium|low|manual-review",
      "documentation_evidence": "verbatim quote from note",
      "poa": "Y|N|U|W"
    }
  ],
  "validation_results": {
    "validation_status": "passed|warning|failed",
    "edit_failures": [],
    "recommendations": []
  },
  "approved_codes": null
}
```

## Accuracy Targets

Per CMS and AHIMA guidelines:
- Overall coding accuracy: **≥ 95%**
- Inpatient DRG accuracy: **≥ 95%**
- Query rate: typically 5-15% of cases (higher indicates documentation issues)
- First-pass rate: ≥ 85% (cases coded without rework)

## Compliance Notes

- HIPAA: All patient data in this demo is synthetic. In production, ensure data is
  handled under BAA (Business Associate Agreement) with cloud providers.
- Code assignment must reflect documented clinical circumstances — no assumption or
  inference of diagnoses not supported by physician documentation.
- Queries to providers must follow AHIMA/ACDIS compliant query guidelines —
  never leading queries that suggest a specific diagnosis.
