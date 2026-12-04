# Analysis protocol

**Project:** Consistency of lifestyle-associated DNA methylation changes at BDNF, NR3C1 and FKBP5 in humans  
**Version:** 1.0 · **Date:** 2026-12-03 · **Author:** João Duarte  
**Dataset:** `data/methylation_dataset.csv`, version v3.1 (git tag `v3.1-dataset`)

> **Chronology.** Data extraction was completed before this protocol was written. This protocol was written, dated and committed before any result was generated from the dataset. It is a pre-analysis plan, not a prospective registration of the review. The expectation table (section 5) was fixed after extraction and before analysis; a parallel analysis on raw direction (hyper/hypo) is planned so that the conclusions do not depend on it.

---

## 1. Question and primary outcome

Do studies that measure DNA methylation at BDNF, NR3C1 and FKBP5 in humans report effects in the direction expected from the literature, for the same type of exposure (stress/trauma or physical exercise)? Does the tissue analysed change the picture (descriptive only)?

**Primary outcome.** For each gene × intervention cell: the number of studies classified as `consistent`, `opposite`, `mixed` or `null`, and the proportion `consistent / (consistent + opposite)`, always shown together with the number of studies behind it.

## 2. Eligibility

**Include:** human studies; DNA methylation measured at BDNF, NR3C1 and/or FKBP5; exposure to stress/trauma or physical exercise; a comparison group or a baseline measurement; direction of effect (hyper- or hypomethylation) reported.

**Exclude:** animal studies; in vitro studies; gene expression without methylation; no comparison group and no baseline; reviews and meta-analyses; no gene-specific methylation data.

**Diet is out of scope.** Too few studies, excessive dietary heterogeneity and weaker mechanistic convergence than stress and exercise (shared HPA-axis pathways).

## 3. Search

- Database: PubMed.
- Searches were run in PubMed by intervention type (stress/trauma; exercise), with the three genes combined using OR and no field tags (default PubMed search with automatic term mapping).
- Exact search strings:

  1. Stress / trauma
     ```
     (BDNF OR NR3C1 OR FKBP5) AND "DNA methylation" AND (stress OR trauma OR "childhood abuse" OR PTSD) AND humans
     ```
  2. Exercise (initial search)
     ```
     (BDNF OR NR3C1 OR FKBP5) AND "DNA methylation" AND (exercise OR "physical activity" OR "aerobic training") AND humans
     ```
  3. Exercise (expanded search)
     ```
     (BDNF OR NR3C1 OR FKBP5) AND "DNA methylation" AND (exercise OR "physical activity" OR "aerobic training" OR "resistance training" OR "aerobic exercise" OR "physical exercise" OR "exercise training" OR "exercise intervention" OR fitness OR "cardiorespiratory fitness" OR "physical fitness" OR sedentary OR "high-intensity interval training" OR HIIT OR "endurance training" OR "strength training" OR walking OR running OR "physical exertion") AND humans
     ```
- Date the searches were started: 2026-06-03.
- Publication window: 2000-2026.
- A final re-run will be done before submission. Eligible new studies are added as new rows (one commit per study) and every search is recorded in `docs/search_log.md`.

## 4. Extraction rules

1. `sample_size_n` is the number of participants in the methylation analysis for that gene and subgroup (exposed plus comparison), never the total cohort.
2. Rows are source data. A row is CpG-level when the paper's reported finding is CpG-level, and aggregated when the paper's reported finding is aggregated (region, mean or gene-level test). Rows are not treated as independent units in the analysis (section 6).
3. Separate rows when the effect is stratified by a significant moderator (genotype, diabetes status, sex).
4. When exposure and methylation are measured in different individuals (transgenerational designs), this is flagged in both `intervention_detail` and `quality_notes`.
5. Results reported only as interaction statistics are coded `direction=mixed`, with the interaction statistic in `effect_size`.
6. Acute psychosocial stress (e.g. TSST) is kept in the dataset but flagged as acute stress and not pooled with chronic stress/trauma in the primary analysis.
7. FKBP5 methylation direction depends on locus, tissue and genotype; hypermethylation is not read as universally "good" or hypomethylation as universally "bad".
8. `effect_size` and `p_value` are descriptive and heterogeneous (differences in %, betas, F-values, nominal or adjusted p). They are not pooled.
9. All text fields are in English; fields with commas are quoted.

## 5. Derived columns

**`paper_n_total_associations`.** Number of exposure-methylation association tests run by the paper for that gene and in-scope exposure, significant or not, counted at the finest unit tested (CpG, or region if only regions were tested), times tissues and exposures. Constant per paper × gene. `NaN` when it cannot be determined from the main text.

**`effect_direction`.** Whether the result goes in the direction expected from the literature for that gene and exposure.

| `direction` | `effect_direction` |
|---|---|
| `no_change` | `null` |
| `mixed` | `mixed` |
| `hyper` / `hypo` | `consistent`, `opposite`, or `no_expectation` when no expectation is defined |

| Exposure | Gene | Expected | Basis |
|---|---|---|---|
| Stress / trauma | NR3C1 | hyper | McGowan et al. 2009 |
| Stress / trauma | BDNF | hyper | Roth et al. 2009 (rat early-life adversity model); Keller et al. 2010 (postmortem brain, promoter/exon IV; suicide, not an exposure study). Applied to the whole gene; see the promoter-only sensitivity analysis |
| Stress / trauma | FKBP5, intron 7 | hypo | Klengel et al. 2013 |
| Stress / trauma | FKBP5, other loci | none (`no_expectation`) | Locus-dependent |
| Exercise | BDNF | hypo | Gomez-Pinilla et al. 2011 (rat hippocampus, promoter IV demethylation after voluntary exercise); reviewed in Fernandes et al. 2017. Rodent evidence, extrapolated to humans |
| Exercise | FKBP5 | none (`no_expectation`) | No consensus; included studies disagree |

The expectation is applied at gene level for BDNF and NR3C1, including CpGs outside the promoter. A sensitivity analysis restricted to promoter CpGs is planned. Part of the BDNF expectation rests on rodent evidence (see References); expectations come from sources outside the dataset.

## 6. Unit of analysis and study-level direction

The unit of analysis is **study × gene × intervention**. `Yehuda_2015_F0` and `Yehuda_2015_F1` are different samples and count as separate units; `Peng_2018_BDNF` and `Peng_2018_NR3C1` fall in different gene cells.

For each unit, using the `effect_direction` of its rows:
- all non-null rows `consistent` (or `consistent` and `null`): the study is `consistent`;
- all non-null rows `opposite`: `opposite`;
- both `consistent` and `opposite` rows, or any `mixed` row: `mixed`;
- only `null` rows: `null`;
- `no_expectation` rows are excluded from the primary outcome and reported separately.

## 7. Analyses

**Primary:** the outcome in section 1, per gene × intervention. The primary analysis excludes Hummel 2022 (psychotherapy treatment response, not an exposure) and Unternaehrer 2012 (acute stress, section 4 rule 6); both are reported descriptively.

**Sensitivity (fixed in advance):** without Kertes 2017 (34% of the rows); without Yang 2025 and Voisey 2019 (cross-sectional exercise studies); without Bierer 2020 (same research group as Yehuda 2015); leave-one-study-out; row-level counts; raw direction (hyper/hypo) without any expectation; BDNF and NR3C1 restricted to promoter CpGs.

**Descriptive:** studies by tissue (Kertes counts once per tissue); sample size in broad classes (<50, 50-150, >150); `paper_n_total_associations` against the number of rows per study, where known.

**Statistical tests.** No significance tests are planned. Fisher's exact test by tissue is used only if every cell has at least 5 studies; otherwise tissue is described. No cell with fewer than 5 studies is interpreted as evidence of consistency.

**Reporting:** PRISMA 2020 (flow of studies) and SWiM (synthesis without meta-analysis; vote counting by direction of effect, not by statistical significance).

## 8. Not planned

Formal meta-analysis or pooled effect sizes; funnel plots or Egger tests (too few studies per cell); splitting aggregated rows into CpG rows after the fact.

## 9. Limitations to report

Single extractor; heterogeneous and mostly nominal p-values; only reported hits are available for several papers (`paper_n_total_associations` is `NaN` for 19 paper × gene combinations); different tissues, CpG regions and methods; cell-type composition in blood and saliva; possible overlap between samples beyond the cases already identified; vote counting ignores effect size and precision; the BDNF expectations rest partly on rodent studies, extrapolated to human peripheral tissues. The row-by-row verification was done by the author with an AI assistant as a second pass. 

## 10. Deviations from this protocol

Any change after the commit of this file is recorded here with its date and reason.

| Date | Change | Reason |
|---|---|---|
| | | |

---

## References

- Fernandes J, Arida RM, Gomez-Pinilla F. Physical exercise as an epigenetic modulator of brain plasticity and cognition. Neurosci Biobehav Rev. 2017;80:443-456.
- Gomez-Pinilla F, Zhuang Y, Feng J, Ying Z, Fan G. Exercise impacts brain-derived neurotrophic factor plasticity by engaging mechanisms of epigenetic regulation. Eur J Neurosci. 2011;33(3):383-390.
- Keller S, Sarchiapone M, Zarrilli F, et al. Increased BDNF promoter methylation in the Wernicke area of suicide subjects. Arch Gen Psychiatry. 2010;67(3):258-267.
- Klengel T, Mehta D, Anacker C, et al. Allele-specific FKBP5 DNA demethylation mediates gene-childhood trauma interactions. Nat Neurosci. 2013;16(1):33-41.
- McGowan PO, Sasaki A, D'Alessio AC, et al. Epigenetic regulation of the glucocorticoid receptor in human brain associates with childhood abuse. Nat Neurosci. 2009;12(3):342-348.
- Roth TL, Lubin FD, Funk AJ, Sweatt JD. Lasting epigenetic influence of early-life adversity on the BDNF gene. Biol Psychiatry. 2009;65(9):760-769.
