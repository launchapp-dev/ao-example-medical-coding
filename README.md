# Medical Coding Assistant

Automated medical coding pipeline — parses clinical encounter notes, extracts diagnoses and procedures, maps to ICD-10-CM/CPT codes, validates combinations, routes uncertain cases for human review, and generates daily accuracy reports.

## Workflow Diagram

```
                        DAILY CODING BATCH
                        ==================

  data/input/          ┌─────────────────┐
  *.txt / *.json  ───► │  parse-clinical  │  Python regex extraction
                       │  notes           │  (command phase)
                       └────────┬────────┘
                                │
                       ┌────────▼────────┐
                       │  extract-       │  note-parser agent
                       │  clinical-      │  (claude-sonnet-4-6)
                       │  entities       │  NLP normalization
                       └────────┬────────┘
                                │
                       ┌────────▼────────┐
                       │  map-to-codes   │  code-mapper agent
                       │                 │  (claude-opus-4-6)
                       │  ICD-10 + CPT   │  confidence scoring
                       └────────┬────────┘
                                │
                       ┌────────▼────────┐    rework ──► extract-clinical-entities
                       │  validate-codes │  ──────────►
                       │                 │    escalate ─► route-for-review ──►
                       │  NCCI + payer   │               coder-review-gate  │
                       │  rule checks    │    approve ──────────────────────┘
                       └────────┬────────┘                │
                                │ (approve)               │
                       ┌────────▼────────┐◄───────────────┘
                       │  finalize-      │  Python consolidation
                       │  worksheets     │  (command phase)
                       └────────┬────────┘
                                │
                       ┌────────▼────────┐
                       │  generate-      │  accuracy-reporter agent
                       │  daily-report   │  (claude-haiku-4-5)
                       └─────────────────┘

  MONTHLY (1st of month, 7 AM):
  ┌─────────────────────────────┐
  │  monthly-accuracy-audit     │  accuracy-reporter agent
  │  KPIs + compliance report   │  (claude-haiku-4-5)
  └─────────────────────────────┘
```

## Quick Start

```bash
cd examples/medical-coding

# Place clinical notes in data/input/ (.txt or .json format)
cp your_encounters/*.txt data/input/

# Start the AO daemon
ao daemon start --autonomous

# Run the daily coding batch manually
ao workflow run daily-coding-batch

# Check progress
ao daemon stream --pretty

# View coded worksheets
ls data/output/worksheets/

# View today's report
cat data/output/reports/daily_$(date +%Y-%m-%d).md
```

## Agents

| Agent | Model | Role |
|---|---|---|
| `note-parser` | claude-sonnet-4-6 | Extracts and normalizes clinical entities from encounter notes |
| `code-mapper` | claude-opus-4-6 | Maps clinical terms to ICD-10-CM and CPT codes with confidence |
| `code-validator` | claude-haiku-4-5 | Validates code combinations against NCCI edits and payer rules |
| `human-reviewer` | gemini/gemini-2.5-flash | Prepares uncertain cases and provider queries for manual review |
| `accuracy-reporter` | claude-haiku-4-5 | Generates daily productivity and monthly audit reports |

## Workflows

| Workflow | Trigger | Description |
|---|---|---|
| `daily-coding-batch` | Weekdays 6 AM | Full batch coding pipeline |
| `urgent-case-coding` | Manual | Fast-track single case (same-day billing) |
| `monthly-audit` | 1st of month 7 AM | Comprehensive accuracy audit |

## AO Features Demonstrated

- **Scheduled workflows** — weekday daily batch (6 AM) + monthly audit (1st, 7 AM)
- **Multi-agent pipeline** — 5 specialized agents with distinct models and roles
- **Command phases** — Python3 for regex parsing and worksheet finalization
- **Decision contracts** — `validate-codes` routes on approve/escalate-review/rework verdict
- **Manual gate** — `coder-review-gate` pauses for human expert review of uncertain cases
- **Rework loops** — validation failures loop back to re-extract entities (max 2 attempts)
- **Output contracts** — structured JSON worksheets with required fields enforced
- **Phase routing** — immediate escalation path when validation fails vs. passes

## Data Flow

```
data/
├── input/              # Drop clinical notes here (.txt or .json)
├── output/
│   ├── parsed/         # Raw extraction results (command phase output)
│   ├── entities/       # Normalized clinical entities (note-parser output)
│   ├── worksheets/     # Coding worksheets with ICD/CPT codes (code-mapper output)
│   ├── review_queue.json     # Cases flagged for human review
│   ├── review_packages/      # Detailed review packages with provider queries
│   ├── review_manifest.json  # Summary of review queue
│   ├── final/          # Approved, billing-ready code sets
│   └── reports/        # Daily and monthly reports
└── reference/
    ├── icd10_sample.json     # ICD-10-CM code reference
    ├── cpt_sample.json       # CPT code reference
    └── ncci_edit_patterns.json
```

## Requirements

### Tools (no API keys needed)
- `python3` — available on macOS/Linux by default
- `@modelcontextprotocol/server-filesystem` — installed via npx automatically
- `@modelcontextprotocol/server-sequential-thinking` — installed via npx automatically

### No External APIs Required
This example runs entirely on local files and Claude AI models via AO.
No external billing system, EHR, or API integration is required to demo the pipeline.

### Production Integration Points
To connect to real systems:
- **EHR integration**: Replace `data/input/` with a feed from Epic/Cerner/Athena
- **Clearinghouse validation**: Add NCCI edit API call in the validate-codes phase
- **Billing submission**: Add EDI 837 generation after finalize-worksheets
- **Provider queries**: Connect human-reviewer to your CDI query management system

## Industry Context

Medical coding is a **$16B industry** with chronic staffing shortages and a 95%+ accuracy
requirement for CMS compliance. A typical hospital coder handles 20-50 cases/day.
This pipeline can pre-code cases overnight, letting human coders focus on review
and complex cases — a 3-5x productivity multiplier.

ICD-10-CM has 70,000+ codes; CPT has 10,000+. Getting codes right affects
reimbursement by $1,000-$50,000+ per case depending on DRG assignment.
