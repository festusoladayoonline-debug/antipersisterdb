# AntiPersisterDB

AntiPersisterDB: assay-aware anti-persister compounds with experimentally inactive negatives.

## Contents
- Primary table: **6,997 records** (6,877 Layer 1 screen/seed + 120 retained Layer 2 literature)
- Mixture appendix: **169 records** (separate)
- Roles: inactive 6,644; direct killer 332; combination potentiator 9; membrane disruptor 6; ambiguous 2; formation preventer 2; metabolic potentiator 1; waking agent 1
- Evidence: A 14; B 6,865; C 104; D 14

## Files
- `AntiPersisterDB_Notebook.ipynb` build notebook (upload with zheng_file_s1.xlsx to Colab, Run all)
- `data/interactions_primary.csv` / `data/AntiPersisterDB_primary.xlsx` primary table
- `data/compounds.csv`, `data/literature_mixture_appendix.csv`, literature queue/triage/paywalled/reviews audit files
- `validation/` curated Layer 2 records, merge exclusions, field corrections, validation report
- `figures/` Figures 1-6
- `manifest.json`, `DATA_DICTIONARY.md`, `CITATION.cff`

## Validation
All 237 extracted Layer 2 records underwent AI second-pass curation: 209/237 (88.2%) correct. This is not independent human validation. 117 records excluded at merge (93 duplicating Layer 1 screens, 17 incorrect, 7 unusable), all logged.

## Authors
Festus Oladayo Ogungbemiro; Felix Oladele Okunlola (corresponding); Love Amarachi Onyekwere; Jane Oowo Anebi; Peace Abiodun Olajide; Torkuma Solomon Tsegba; Ayomide Hassan Labulo; Joshua Afolabi Ogunleye; Sesugh Henry Targba; Evna Pereira. ORCIDs in CITATION.cff.

## Licences
Code MIT (LICENSE). Data CC BY-SA 3.0 (DATA_LICENSE.md).
