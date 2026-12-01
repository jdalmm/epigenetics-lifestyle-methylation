# Epigenetic Effects of Stress and Exercise on Neuroplasticity Genes

**A systematic computational analysis of stress- and exercise-associated DNA 
methylation changes at BDNF, NR3C1, and FKBP5 in humans**

*Independent research project · João Duarte · ISA-ULisboa · 2026*

---

## Research Question

Do different research groups agree when measuring methylation at the same 
neuroplasticity genes under the same type of lifestyle intervention? And does 
the tissue type analysed (blood, saliva, brain) moderate the results?

This systematic analysis addresses a possible gap in the literature: to the 
author's knowledge, no publicly available curated dataset compares 
directional consistency of epigenetic effects across stress and exercise 
interventions and tissue sources for these three genes.

---

## Target Genes

| Gene | Full Name | Role |
|------|-----------|------|
| **BDNF** | Brain-Derived Neurotrophic Factor | Neuronal growth, plasticity, learning and memory |
| **NR3C1** | Glucocorticoid Receptor Gene | Cortisol response, HPA axis regulation |
| **FKBP5** | FK506 Binding Protein 5 | Glucocorticoid receptor co-chaperone; stress sensitivity |

---

## Interventions Analysed

- **Stress & trauma** — early-life adversity, PTSD-related, and prenatal or intergenerational exposure studies; a few designs (one acute laboratory stressor, one psychotherapy treatment-response study) are kept in the dataset but analysed separately
- **Physical exercise** — supervised training interventions (3 studies) and habitual-exercise comparisons (2 cross-sectional studies)

> **Scope note — why diet was excluded:** Diet and nutrition were considered 
> during protocol design but dropped from the final scope. Dietary exposures 
> vary too widely in composition and quality to be categorised consistently 
> across studies, which would have fragmented an already limited pool of 
> gene × tissue × intervention combinations. Stress and exercise, despite 
> also being heterogeneous, are more reliably gradable and converge on 
> shared hormonal pathways (HPA axis), making them better suited to a 
> directional-consistency analysis. This decision is documented in the 
> Methods section of the manuscript.

---

## Methodology

1. Systematic literature search on PubMed (Google Scholar as a complement) using predefined search terms
2. Study inclusion/exclusion based on a PRISMA-inspired protocol
3. Data extraction into a structured CSV dataset (16 variables per row: 14 extracted from the papers, plus `paper_n_total_associations` and `effect_direction`)
4. Computational analysis in Python (in progress) — synthesis without meta-analysis: the unit of analysis is the study, and each study is classified by whether its direction of effect matches the literature-based expectation for that gene and intervention; sensitivity analyses and descriptive tissue and sample-size summaries follow. No pooled effect size is estimated.
5. Target output: bioRxiv preprint, then journal submission

---

## Repository Structure
```
/data          → curated dataset (CSV) — studies extracted from literature
/docs          → analysis protocol, search log, changelog and data dictionary
/notebooks     → Python analysis pipeline (Jupyter Notebooks)
/figures       → publication-quality visualisations
/tables        → tables exported by the notebooks
/paper         → manuscript drafts
/references    → reference list with DOIs (paper PDFs are not tracked, for copyright reasons)
```

---

## Status

| Phase | Description | Status |
|-------|-------------|--------|
| Phase 1 | Scientific foundations & literature review | ✅ Complete |
| Phase 2 | Systematic data collection | ✅ Complete — 30 studies, 96 rows (dataset v3.1) |
| Phase 3 | Computational analysis | 🟡 In progress |
| Phase 4 | Writing & publication | ⬜ Upcoming |

**Dataset at a glance** (30 unique studies, 96 rows; one row per gene × region × tissue × stratum as reported by each study):

| Gene | Rows | Studies | | Intervention | Rows | Studies |
|------|------|---------|---|---------------|------|---------|
| BDNF | 56 | 12 | | Stress / trauma | 77 | 26 |
| FKBP5 | 23 | 14 | | Exercise | 19 | 5 |
| NR3C1 | 17 | 13 | | | | |

Studies can cover more than one gene, so the gene study counts add up to more than 30.

Tissue sources (rows): blood (59), other (26: placenta, adipose tissue, buccal cells), saliva (10), brain (1).

---

## Tools & Skills

- **Python:** pandas, numpy, scipy, matplotlib, seaborn
- **Databases:** PubMed, NCBI, EMBL-EBI
- **Training:** EMBL-EBI Functional Genomics I, II & III (completed March 2026)
- **Reference management:** Zotero

---

## Contact

João Duarte · Biology Student · ISA-ULisboa  
duartejoao381@gmail.com
https://www.linkedin.com/in/jo%C3%A3o-duarte-3b0ab3194/
