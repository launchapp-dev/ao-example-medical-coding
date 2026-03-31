# ICD-10 Reference Data

This directory holds reference data used by the code-mapper agent.

## Files

- `icd10_sample.json` — Sample ICD-10-CM codes for common conditions (for demo purposes)
- `cpt_sample.json` — Sample CPT codes for common procedures
- `ncci_edit_patterns.json` — Common NCCI bundling edit patterns

## Production Setup

In production, populate this directory with:
1. Full ICD-10-CM tabular list (available free from CMS: cms.gov/medicare/icd-10)
2. Full CPT code list (requires AMA license)
3. NCCI edit tables (quarterly updates from CMS)
4. Payer-specific edit rules from your clearinghouse

The code-mapper agent is prompted to look up codes here before relying on
its training data, ensuring codes match the current fiscal year.
