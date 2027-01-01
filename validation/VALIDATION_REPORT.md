# AntiPersisterDB v8 (7,107) — Layer 2 validation report

**Method:** AI second-pass curation of all 237 pre-merge Layer 2 records against Europe PMC/PubMed titles, abstracts and open-access full-text tables (23 DOIs; 21 with PMC full text, ACS phenazine and Karger tobramycin papers by abstract/table values in the record). **This is not independent human validation.** Record identifiers below are 0-based row indices (`idx`) in v8 `data/literature_records.csv`, preserved in the curated CSV.

**Verdict: DO NOT ACCEPT 7,107 as-is. Fix and re-merge.** The headline increase is mostly double-counting of two Feng *Borrelia* screens already in Layer 1, and the manifest validation does not cover the new records.

## 1. Manifest / diff v7 → v8

Manifest arithmetic verified: primary 7,107 = Layer 1 6,877 + Layer 2 merged 230; Layer 2 pre-merge 237 = 230 merged + 7 excluded; mixture appendix 169.

Layer 2 diff (multiset, compound+species+DOI+role): **103 rows added, 1 removed, net +102** (135 → 237).

| Added | n |
|---|---:|
| Feng 2015 additional hits, 10.3390/antibiotics4030397 | 50 |
| Feng 2014 FDA screen, 10.1038/emi.2014.53 | 43 |
| Drug combinations vs *B. burgdorferi*, 10.1371/journal.pone.0117207 | 9 |
| Wax-ester dormancy, 10.1371/journal.pone.0051641 | 1 |

Removed: polymyxin / *S. aureus* / membrane_disruptor / 10.1371/journal.pone.0127640 (its effect text was about *E. coli* persisters and polymyxin B — removal correct).

## 2. Duplicate analysis — the decisive problem

- **93 of the 103 added rows are the two Feng papers already in Layer 1** (Layer 1: Feng 2015 = 56 records, Feng 2014 = 35 screen + 2 curated-seed records, same DOIs, same tables, same % viability values).
- **87/93** Layer 2 rows match a Layer 1 record on normalised compound + DOI (50/50 Feng 2015 — a strict subset of Layer 1's 56; 37/43 Feng 2014). The other 6 are name variants (e.g. Amoxicilline/Amoxicillin, Penicillin Ge) or second-table rows of the same paper. In substance **all 93 duplicate a Layer 1 paper**.
- All 93 entered the merged primary. Primary therefore double-counts these screens and inflates direct_killer by ~90.
- Cross-layer role contradictions this creates: amoxicillin, doxycycline, penicillin G, azithromycin are `direct_killer` in Layer 1 but `inactive` (correctly, residual viability ≥70%) in Layer 2 for the same DOI/assay. Layer 1 Feng roles for the Lyme-antibiotic comparators are wrong and should be fixed in whichever copy is kept. Piperacillin-tazobactam (Layer 1) has no Layer 2 counterpart; 6 Layer 1 Feng 2015 hits (pyrimethamine, phenothiazine, oxfendazole, flubendazole, tazobactam, aztreonam…) were not re-extracted — extraction is also incomplete.
- Within Layer 2, 35 rows sit in compound+species+DOI duplicate groups (two tables of the same paper, e.g. *Bartonella* viability vs CFU assay with opposite labels for doxycycline/azithromycin idx 74/83, 77/84). These are assay-level records, defensible only if the assay field is made explicit; as ML labels they conflict.
- Same compound+species in Layer 1 under a different DOI: 101 Layer 2 records involved — legitimate independent evidence, not duplication, except the Feng 93.

**Recommendation:** exclude all 93 Feng Layer 2 rows from primary (keep one copy per paper, with Layer 2's corrected comparator roles, evidence C, and true concentration 50 µM). Corrected primary ≈ **6,997** (6,877 + 120 retained Layer 2 after relabelling idx 225), before any Layer 1 deduplication.

## 3. Role / species / source correctness (all 237)

**209 correct, 28 incorrect (88.2%).** Among the 230 merged: 209 correct, **21 incorrect (90.9%)** — all 7 merge exclusions were among the incorrect, so exclusion helped but did not finish the job.

| Role | n | Correct | Incorrect |
|---|---:|---:|---:|
| direct_killer | 193 | 177 | 16 |
| inactive | 28 | 21 | 7 |
| combination_potentiator | 9 | 9 | 0 |
| membrane_disruptor | 4 | 0 | 4 |
| ambiguous | 3 | 2 | 1 |
| **Total** | **237** | **209** | **28** |

### Error list (idx: compound / species / DOI — correction)

- **0** Doxycycline / *B. burgdorferi* / antibiotics7040089 — direct→**inactive**: viability 73/66%, p=1.0; mechanism "mean 70% <70%" is false.
- **6** Gentamicin a / *S. aureus* / s12906-020-02898-4 — direct→**inactive**: control row, +/+ colonies day 3/5.
- **7** Doxycycline / *B. burgdorferi* / antibiotics4030397 — direct→**inactive/weak**: Lyme comparator 75/67%, mean 71%, p=0.234.
- **57–61** Doxycycline, Cefuroxime, Ciprofloxacin, Cefuroxime+Doxycycline, Cefuroxime+Ciprofloxacin / antibiotics6010010 — **compound identity incomplete**: source is a row×column sulfa-combination matrix; each cell is a combination, and the sulfa drugs themselves (sulfamethoxazole, dapsone, sulfachlorpyridazine, trimethoprim) were never extracted. Inactive conclusion holds for all cells (74–86% viability). (If identity is forgiven, correctness rises to 214/237.)
- **62, 63** Glutamine transaminase; 3-deoxy-D-manno-octulosonic acid transferase / pcbi.1004452 — enzyme/reaction rows, exclude (already excluded ✓).
- **90** Rifampicin / *M. tuberculosis* / pone.0051641 — **table-header extraction**, no data; exclude. (WT tolerance 17–25% was not extracted.)
- **134** Metronidazole, **140** Sulfamethoxazole / emi.2014.53 — direct→**inactive**: Table 2 anti-persister activity "−".
- **150–155** Ampicillin ×3, Ciprofloxacin ×3 / pone.0239147 — **misattributed**: table is fold-reduction without vs with 4-hexylresorcinol; the potentiator 4-HR is absent from the database and partner_drug is blank; 6 timepoint duplicates. Recode as two 4-HR+antibiotic combination_potentiator records.
- **175** γ-terpinene / s12906-019-2450-7 — direct→**inactive**: NS = not susceptible at maximum tested concentration.
- **216, 217** Amoxicillin, Penicillin G / *Lactobacillus plantarum* / jmb.2312.12035 — direct_killer mislabelled: β-lactams used to **induce/select** persisters, not shown killing them.
- **218** tobramycin / *S. aureus* / 10.1159/000342449 — membrane damage is **daptomycin's**, facilitating tobramycin entry; exclude (already excluded ✓).
- **219** Vancomycin / species missing / d4ob02011a — exclude as recorded ✓ (species is recoverable as MRSA from table columns; inactive role itself correct).
- **220–222** colistin ×3 / *E. coli* / 10.1016/j.pdpdt.2018.04.013 — **DOI/source mismatch**: that DOI resolves in Europe PMC/PubMed to a photodynamic periodontal-therapy trial in type-2 diabetes, not an *E. coli* persister paper; sentences cite "Xu et al. 2024". Three duplicate text claims. Exclude ✓ — and audit how this DOI entered the queue.
- **225** Doxycycline / *S. aureus* / antibiotics4030329 — inactive→**direct (slow)**: no colonies by day 3, faster than sarafloxacin (idx 226) labelled direct; timepoint rule inconsistent. Thiostrepton and chlorosalicylanilide from the same table are missing.

Borderline but accepted: weak direct_killers at 30–70% residual viability (authors' hit criterion p<0.05 **or** microscopy <68% supports the Feng 2015 set); thymol idx 163 inactive despite 1.9-log reduction (authors state poor activity — but note cinnamaldehyde at 1.1-log is direct, so the log threshold is applied inconsistently); FLIP7 combination_potentiators idx 64–73 (species mapping verified row-by-row against the source table; additive rows 70/72 correctly ambiguous but partner_drug blank); polymyxin B idx 94 combination_potentiator (real persister hollow-fibre paper, but partner should be aztreonam+ceftazidime/avibactam, not aztreonam alone).

## 4. Merge exclusions (7) — all correct

4 membrane_text_extracted (idx 218, 220–222), 2 genome_scale_enzyme_row (62, 63), 1 species_missing (219): **7/7 correct to exclude**, with stronger reasons than recorded for colistin (wrong DOI) and tobramycin (wrong compound). The one retained text-extracted non-membrane record (idx 94) is acceptable after partner correction. The `Daptomycin+Doxycycline+Cefuroxime d` normalisation was applied in primary ✓.

## 5. Field-level errors (correct role, wrong fields)

- **Concentration:** 112 records store **% residual viability in the concentration field** (all Feng, sulfa, *Bartonella* viability, Borrelia EO records). True concentrations (e.g. Feng 50 µM) are lost. Only idx 171–173 have genuine % concentrations — and those are log-phase MICs, not stationary MBC90.
- **Evidence grade:** Feng 2014 graded B in Layer 2 vs C in Layer 1 for the identical SYTO9/PI screen — **43 records B→C**. *M. intracellulare* stationary CFU graded D (biofilm/intracellular) — **15 records D→B**. Borrelia/*Bartonella* viability-dye records graded B where C applies by the data dictionary. Evidence grades are not applied consistently across layers.
- **Names:** footnote artefacts retained (Amoxicilline, Doxycyclinee, Penicillin Ge, Cefuroximee, Verteporfin e, Pidolic acid e, Carvacrol#, Gentamicin a, Daptomycin (Dap), Dap/CefP/Cfz/Smx abbreviations, Tosulfloxacin — the last is faithful to the source table). 52/237 records have no InChIKey, including all 33 combination records (`Azithromycin+…`, SXT = itself a combination, idx 190/203/215) sitting in a single-compound primary table.
- **Completeness:** strain is empty for all 237; persister_model is the placeholder "as reported (see source paper)" for all 237; toxicity_flag empty for all 237. Several tables were partially extracted (UPEC 10/14 candidates, *S. aureus* tosufloxacin 4/6, sulfa matrix, Feng subsets) with no completeness flag.

## 6. Mixture appendix (169)

Byte-identical to v7; correctly kept out of primary. But: **5 header rows** are records ("Treatment b", "3 day", "1 Day", "Treatmentb", "3 Day"); **15 of 20 `ambiguous`** are real oils with 0 CFU / no colonies (oregano, cinnamon bark, thyme…) that should be direct_killer — ambiguous here means "no control parsed", not ambiguous activity; 66 rows are second-table duplicates of the same oil+species+DOI. Fix headers/roles before any use; do not merge.

## 7. Validation claim in manifest — not supported for v8

Manifest reports Layer 2 development 57/67 (85.1%) and fresh 63/67 (94.0%) — those denominators are the **v7 pool (135)**. The v8 spot-check files contain 118+118 records with **curator columns entirely blank**. The 103 new records (including all 93 Feng duplicates) were never spot-checked, yet `SUBMISSION_READY: true`. This validation (209/237 role-correct; 21 errors + 93 duplicates in merged primary) does not support that flag.

## 8. Recommendation

1. **Exclude from primary:** 93 Feng Layer 2 duplicates + 17 further incorrect merged records (idx 0, 6, 57–61, 90, 150–155, 175, 216, 217; idx 7/134/140 already in the 93), and relabel idx 225 inactive→direct_killer → primary ≈ **6,997** (6,996 if idx 225 is excluded instead). Keep the 7 merge exclusions excluded.
2. **Fix then accept:** 63 records with field errors (concentration, evidence, names, partner_drug, combination handling); 56 accept as-is. Per-record disposition in the curated CSV (`recommendation` column: 118 exclude / 63 fix / 56 accept).
3. Fix Layer 1 Feng comparator roles and deduplicate Layer 1 seeds vs screens; audit the colistin DOI provenance; complete or flag partial table extractions; clean mixture headers/roles.
4. Re-run spot-check curation on the corrected pool before claiming validation or submission readiness. Label all validation as AI second-pass curation, not independent human validation.
