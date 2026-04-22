# SILAS: Systematic Integrated Logical Analytical System

**Version 6.0 Consolidated** — February 2026

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.19687807.svg)](https://doi.org/10.5281/zenodo.19687807)

SILAS is a two-tier hybrid analytical framework for high-stakes scientific and strategic decisions. It integrates statistical learning rigor, formal causal inference, LLM integrity assessment, grounding-before-generation protocols, genomics best practices, and a periodic review protocol into a single self-contained methodology.

Version 6.0 consolidates all protocols from v5.4 through v5.10 into one authoritative document set.

---

## What this repository contains

This repository archives the SILAS v6.0 framework and its three domain companions as versioned, citable documents.

```
silas-framework/
├── README.md              (this file)
├── LICENSE                (CC-BY 4.0)
├── CITATION.cff           (citation metadata)
├── .gitignore
└── v6.0/
    ├── silas_v60_framework_consolidated.md   (core framework)
    ├── silas_v60_biomarker_companion.md      (biomarker & mechanism)
    ├── silas_v60_midd_companion.md           (model-informed drug development)
    └── silas_v60_rww_companion.md            (real-win-worth it strategic analysis)
```

### Document roles

| File | Role | When to load |
|---|---|---|
| `silas_v60_framework_consolidated.md` | Core framework. Activation protocol, tier triage, causal inference foundation, statistical learning rigor, LLM integrity gates, periodic review protocol. | Always. |
| `silas_v60_biomarker_companion.md` | Biomarker discovery and mechanism validation. PCH-based biomarker classification, batch effects assessment, empirical Bayes evaluation. | Gene/protein/metabolite expression, biomarker claims, single-cell or spatial omics, clustering of biological samples. |
| `silas_v60_midd_companion.md` | Model-informed drug development. Exposure–response, PK/PD, dose selection, regulatory-pathway analyses. | PK/PD modeling, E–R analysis, dose-finding, regulatory submissions. |
| `silas_v60_rww_companion.md` | Real-Win-Worth It strategic analysis. NPV/DCF, market sizing, investment decisions, intervention-vs-observation protocols. | Strategic decisions >$10M or >3 years, M&A, portfolio optimization, pricing strategy. |

---

## Scientific foundation

SILAS v6.0 is grounded in current authoritative references across its constituent disciplines:

- **Causal inference:** Bareinboim (2025) *Causal AI* v0.27; Wager (2024) *Causal Inference: A Statistical Learning Approach*; Pearl (2009) *Causality*.
- **Statistical learning:** James, Witten, Hastie, Tibshirani & Taylor (2023) *An Introduction to Statistical Learning with Applications in Python* (ISLP); Irizarry & Love (2021) *Data Analysis for the Life Sciences*.
- **Modern biostatistics:** Holmes & Huber (2018) *Modern Statistics for Modern Biology*.
- **LLM integrity:** Kuhn & Yun (2024) on hallucination inevitability; Xiong et al. (2024) on confidence elicitation; Lewis et al. (2020) on retrieval-augmented generation.
- **Genomics methodology:** Smyth (2004), Ritchie et al. (2015), Love et al. (2014), Leek et al. (2010), Johnson et al. (2007), Leek & Storey (2007).

Full reference lists appear within each document.

---

## How to use

### For analysts

Load `silas_v60_framework_consolidated.md` first. The activation protocol at the top of the document determines whether SILAS engagement is triggered and which companions apply. Load the relevant companion(s) only when their activation triggers fire.

### For LLM-mediated workflows

The framework is designed to be loaded as context for an LLM session conducting high-stakes analysis. The activation check runs in the first 100 tokens of every analysis; tier classification (1/2/3) follows from the stakes of the decision.

### For reviewers and readers of SILAS-labeled analyses

When a report cites "SILAS v6.0," the governing document is `silas_v60_framework_consolidated.md` in the `v6.0/` directory of this repository. Tier classifications, identification strategies, and statistical protocols referenced in such reports are defined there.

---

## Versioning and stability

SILAS uses semantic versioning for the framework as a whole. The directory name `v6.0/` is a filesystem convention; the canonical version string is `6.0.0` as declared in `CITATION.cff`.

Earlier versions (v5.4 through v5.10) are superseded by v6.0 Consolidated and are not maintained. Future point releases (6.0.1, 6.0.2) will contain errata and minor clarifications; a minor-version increment (6.1.0) will be issued when methodological additions are made.

---

## License

Licensed under the Creative Commons Attribution 4.0 International License (CC-BY 4.0). https://creativecommons.org/licenses/by/4.0/

**You are free to:**

- **Share** — copy and redistribute the material in any medium or format
- **Adapt** — remix, transform, and build upon the material for any purpose, including commercially

**Under the following terms:**

- **Attribution** — You must give appropriate credit, provide a link to the license, and indicate if changes were made. You may do so in any reasonable manner, but not in any way that suggests the licensor endorses you or your use.
- **No additional restrictions** — You may not apply legal terms or technological measures that legally restrict others from doing anything the license permits.

See `LICENSE` at the repository root for the full legal text.

---

## Citation

Davis CB. *SILAS: Systematic Integrated Logical Analytical System, v6.0.* Zenodo. 2026. DOI: 10.5281/zenodo.19687807. https://github.com/craigbdavis/silas-framework

Citation metadata in machine-readable form is provided in `CITATION.cff` at the repository root.

---

## Disclaimer

SILAS is a methodological framework intended to support rigorous analysis. It does not substitute for domain expertise, regulatory compliance, or professional judgment. Users are responsible for verifying that SILAS application is appropriate for their specific context.

---

## Contact

Craig B. Davis — ORCID [0000-0002-1703-451X](https://orcid.org/0000-0002-1703-451X)

Issues and suggestions: please use the GitHub issue tracker on this repository.
