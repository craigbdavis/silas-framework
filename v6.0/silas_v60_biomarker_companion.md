# SILAS Biomarker & Mechanism Companion v6.0 (Consolidated)
*Biomarker Discovery and Mechanism Validation with PCH-Based Causal Classification, LLM Hallucination Safeguards, Empirical Bayes Evaluation, Batch Effects Assessment, and Complete Statistical Protocols*

## ⛔ DOCUMENT STATUS

**Version:** 6.0 Consolidated  
**Release Date:** February 2026  
**Companion For:** SILAS Two-Tier Hybrid Framework v6.0  
**Consolidation:** This document is SELF-CONTAINED and does not require access to previous versions.  
**Review Protocol:** Inherits from SILAS Core Framework v6.0 §PERIODIC REVIEW AND MAINTENANCE PROTOCOL.  
**Last Reviewed:** February 2026

**Additional Scientific Foundation (supplement to core framework):**

- Johnson, W.E., Li, C., & Rabinovic, A. (2007). "Adjusting batch effects in microarray expression data using empirical Bayes methods." *Biostatistics* 8(1), 118–127. doi: 10.1093/biostatistics/kxj037
- Leek, J.T. et al. (2010). "Tackling the widespread and critical impact of batch effects in high-throughput data." *Nature Reviews Genetics* 11(10), 733–739. doi: 10.1038/nrg2825
- Leek, J.T. & Storey, J.D. (2007). "Capturing Heterogeneity in Gene Expression Studies by Surrogate Variable Analysis." *PLoS Genetics* 3(9), e161. doi: 10.1371/journal.pgen.0030161
- Love, M.I., Huber, W., & Anders, S. (2014). "Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2." *Genome Biology* 15, 550. doi: 10.1186/s13059-014-0550-8
- Ritchie, M.E. et al. (2015). "limma powers differential expression analyses for RNA-sequencing and microarray studies." *Nucleic Acids Research* 43(7), e47. doi: 10.1093/nar/gkv007
- Smyth, G.K. (2004). "Linear Models and Empirical Bayes Methods for Assessing Differential Expression in Microarray Experiments." *Statistical Applications in Genetics and Molecular Biology* 3(1). doi: 10.2202/1544-6115.1027

---

## Activation Triggers

This companion is **automatically activated** when detecting:
- Gene expression analysis (RNA-seq, microarray)
- Proteomics or metabolomics
- Biomarker discovery or validation
- Molecular signature development
- Outcome prediction from molecular data
- Single-cell or spatial omics
- Feature selection with molecular data
- Clustering of biological samples
- Gene-disease or gene-pathway claims
- Predictive biomarker claims
- Treatment selection biomarkers
- Mechanism-of-action claims
- Batch correction methods mentioned (ComBat, SVA, RUV)
- Multi-site or multi-batch study design
- Processing date as variable in metadata

---

## ⛔ PCH-BASED BIOMARKER CLASSIFICATION (v5.8)

### The Core Framework

**Every biomarker claim must be classified by PCH layer and identification requirements.**

```
⛔ BIOMARKER CAUSAL CLASSIFICATION TABLE

┌──────────────────────────────────────────────────────────────────────────────┐
│ Biomarker Type │ PCH   │ Estimand                    │ Identification       │
│                │ Layer │                             │ Requirement          │
├────────────────┼───────┼─────────────────────────────┼──────────────────────┤
│ PROGNOSTIC     │ L₁    │ P(Y|Biomarker)              │ Association          │
│ (predicts      │       │ "Risk given biomarker       │ sufficient           │
│ outcome        │       │  status"                    │ Observational OK     │
│ regardless     │       │                             │                      │
│ of treatment)  │       │                             │                      │
├────────────────┼───────┼─────────────────────────────┼──────────────────────┤
│ PREDICTIVE     │ L₂    │ P(Y|do(Tx), Biomarker) -    │ RCT with subgroup    │
│ (predicts      │       │ P(Y|do(~Tx), Biomarker)     │ analysis OR          │
│ treatment      │       │ "Treatment × Biomarker      │ Backdoor adjustment  │
│ response)      │       │  interaction"               │ for interaction      │
├────────────────┼───────┼─────────────────────────────┼──────────────────────┤
│ PRESCRIPTIVE   │ L₂/L₃ │ τ(x) = E[Y(1)-Y(0)|X=x]     │ CATE estimation      │
│ (guides        │       │ "Individual expected        │ Cross-fitting        │
│ treatment      │       │  benefit"                   │ Validation required  │
│ selection)     │       │ ⚠️ NOT ITE (L₃)             │                      │
├────────────────┼───────┼─────────────────────────────┼──────────────────────┤
│ MECHANISTIC    │ L₃    │ NDE/NIE                     │ Mediation analysis   │
│ (explains      │       │ "Path-specific effects"     │ Sequential ignorab.  │
│ causal         │       │                             │ or front-door        │
│ pathway)       │       │                             │ Structural model     │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Classification Decision Tree

```
⛔ BIOMARKER CLASSIFICATION DECISION TREE

Question 1: Does the biomarker predict outcome WITHOUT considering treatment?
│
├─ YES → PROGNOSTIC (L₁)
│        □ Association study sufficient
│        □ Kaplan-Meier, Cox regression OK
│        □ No causal interpretation needed
│
└─ NO → Continue to Question 2

Question 2: Does the biomarker predict DIFFERENTIAL treatment response?
│
├─ YES → PREDICTIVE (L₂)
│        □ Requires treatment × biomarker interaction
│        □ RCT subgroup analysis preferred
│        □ If observational: backdoor identification needed
│        Continue to Question 3
│
└─ NO → Not a standard biomarker type

Question 3: Is the biomarker used to SELECT treatment for individuals?
│
├─ YES → PRESCRIPTIVE (L₂/L₃)
│        □ CATE estimation required
│        □ Cross-fitting mandatory
│        □ ⚠️ CHT Warning: CATE ≠ ITE
│
└─ NO → PREDICTIVE only

Question 4: Does the biomarker explain the MECHANISM of treatment effect?
│
├─ YES → MECHANISTIC (L₃)
│        □ Mediation analysis required
│        □ NDE/NIE identification
│        □ Sequential ignorability assumption
│
└─ NO → Classification complete
```

---

## ⛔ PROGNOSTIC BIOMARKER PROTOCOL (L₁)

```
PROGNOSTIC BIOMARKER REQUIREMENTS:

PCH Layer: L₁ (Associational)
Estimand: P(Y|Biomarker), HR, OR

□ 1. VALIDATION APPROACH:
   
   Discovery cohort:
   - Association analysis (Cox, logistic)
   - Multiple testing correction applied
   - Effect size with CI reported
   
   Validation cohort:
   - Independent sample required
   - Same outcome definition
   - Pre-specified cutpoint

□ 2. WHAT YOU CAN CLAIM:
   
   ✓ "Biomarker X is associated with outcome Y"
   ✓ "High-X patients have worse prognosis"
   ✓ "X is a risk factor for Y"
   
   ✗ CANNOT claim:
   - "X causes Y" (without L₂ identification)
   - "Targeting X will improve Y" (interventional claim)

□ 3. REPORTING FORMAT:
   
   "Prognostic biomarker analysis (L₁):
   - Biomarker: [Name]
   - Outcome: [Definition]
   - HR: [Value], 95% CI: [L, U], p = [value]
   - Discovery n: [N], Validation n: [N]
   - Multiple testing: [Correction applied]
   - Status: Prognostic association established"
```

---

## ⛔ PREDICTIVE BIOMARKER PROTOCOL (L₂)

```
⛔ PREDICTIVE BIOMARKER REQUIREMENTS

PCH Layer: L₂ (Interventional)
Estimand: Treatment × Biomarker interaction
          P(Y|do(Tx), Biomarker) - P(Y|do(~Tx), Biomarker)

□ 1. IDENTIFICATION STRATEGY:

   OPTION A - RCT Subgroup Analysis (Preferred):
   ┌─────────────────────────────────────────────────────────────┐
   │ Pre-specified subgroup by biomarker status                 │
   │ Test for interaction: Tx × Biomarker                       │
   │ Report: Interaction p-value AND effect in each subgroup    │
   │                                                            │
   │ ⚠️ Warning: Multiple subgroup analyses → adjust for        │
   │ multiplicity (not just interaction test)                   │
   └─────────────────────────────────────────────────────────────┘
   
   OPTION B - Observational with Identification:
   ┌─────────────────────────────────────────────────────────────┐
   │ 1. Draw DAG including biomarker, treatment, confounders    │
   │ 2. Identify backdoor adjustment set for Tx → Y             │
   │ 3. Include Tx × Biomarker interaction in model             │
   │ 4. Use doubly robust estimation (AIPW) stratified by       │
   │    biomarker                                               │
   │                                                            │
   │ Required: Document identification assumptions              │
   └─────────────────────────────────────────────────────────────┘

□ 2. INTERACTION TEST REQUIREMENTS:
   
   Statistical test:
   - Interaction term in Cox/logistic model
   - OR ratio of ratios / HR ratio
   
   Interpretation:
   - Interaction p < 0.05: Differential effect suggested
   - But examine effect SIZE in each subgroup
   - Qualitative vs. quantitative interaction
   
   ⚠️ CHT Compliance:
   - Observational interaction → L₁ without identification
   - Need backdoor/RCT to claim L₂

□ 3. REPORTING FORMAT:
   
   "Predictive biomarker analysis (L₂):
   - Biomarker: [Name], Cutpoint: [Value]
   - Treatment: [Name]
   - Identification: [RCT subgroup / Backdoor adjustment]
   
   Results:
   - Biomarker(+): Tx effect = [Value], 95% CI: [L, U]
   - Biomarker(-): Tx effect = [Value], 95% CI: [L, U]
   - Interaction p = [Value]
   - Interaction HR ratio: [Value], 95% CI: [L, U]
   
   Conclusion: [Qualitative/Quantitative] treatment-biomarker
   interaction [detected/not detected]"
```

---

## ⛔ PRESCRIPTIVE BIOMARKER PROTOCOL (L₂/L₃ CATE)

```
⛔ PRESCRIPTIVE BIOMARKER REQUIREMENTS

PCH Layer: L₂ (CATE) or L₃ (ITE - rare)
Estimand: Ï"(x) = E[Y(1) - Y(0) | X = x]

□ 1. CHT WARNING - CRITICAL:
   
   ┌─────────────────────────────────────────────────────────────┐
   │ CATE ≠ ITE                                                 │
   │                                                            │
   │ CATE (L₂): Average treatment effect for individuals with   │
   │            covariate pattern X = x                         │
   │                                                            │
   │ ITE (L₃): Treatment effect for a SPECIFIC individual       │
   │           (requires structural assumptions beyond CATE)    │
   │                                                            │
   │ NEVER claim "this patient will benefit" from CATE alone   │
   │ Can claim: "Patients with profile x have expected benefit" │
   └─────────────────────────────────────────────────────────────┘

□ 2. CATE ESTIMATION REQUIREMENTS:
   
   Methods:
   - Causal Forests (recommended)
   - Meta-learners (T/S/X/DR-learner)
   - Modified outcome methods
   
   Cross-fitting: K ≥ 5 [MANDATORY]
   
   Validation:
   - Use AUTOC, R-loss, or policy regret
   - Cannot directly validate Ï"(x) (counterfactual)

□ 3. TREATMENT SELECTION RULE:
   
   Simple rule: Treat if τ̂(x) > threshold
   
   Validation:
   □ Cross-fitted CATE estimates
   □ Policy value comparison vs. current standard
   □ Sensitivity to threshold choice
   □ Subgroup size and power considerations

□ 4. REPORTING FORMAT:
   
   "Prescriptive biomarker analysis (L₂ CATE):
   - CATE method: [Method]
   - Cross-fitting: K = [N]
   
   Heterogeneity detection:
   - Test for heterogeneity: [Result]
   - CATE range: [Min] to [Max]
   - Key effect modifiers: [List]
   
   Treatment rule:
   - Proportion recommended for treatment: [X]%
   - Policy value improvement: [Value], 95% CI: [L, U]
   
   ⚠️ CHT Note: CATE represents expected benefit for patients
   with similar profiles, not guaranteed individual benefit."
```

---

## ⛔ MECHANISTIC BIOMARKER PROTOCOL (L₃ Mediation)

```
⛔ MECHANISTIC BIOMARKER (MEDIATION) REQUIREMENTS

PCH Layer: L₃ (Counterfactual)
Estimand: Natural Direct Effect (NDE), Natural Indirect Effect (NIE)

□ 1. CAUSAL STRUCTURE REQUIRED:

   Treatment (A) → Mediator/Biomarker (M) → Outcome (Y)
                ↘                        ↗
                  (Direct path)

   To claim M is MECHANISTIC:
   - Must show NIE ≠ 0 (effect through M)
   - Ideally partition: Total Effect = NDE + NIE

□ 2. IDENTIFICATION REQUIREMENTS:

   Sequential Ignorability (Strong assumption):
   
   (i)  Y(a,m) ⊥ A | X         (no unmeasured A→Y confounding)
   (ii) Y(a,m) ⊥ M | A, X      (no unmeasured M→Y confounding)
   (iii) M(a) ⊥ A | X          (no unmeasured A→M confounding)
   (iv) Y(a,m) ⊥ M(a') | X     (cross-world independence)
   
   ⚠️ Condition (iv) is UNTESTABLE
   ⚠️ Requires no A→M→Y confounding affected by A

□ 3. ESTIMATION METHODS:

   Parametric mediation:
   - Baron-Kenny approach (limited)
   - Product of coefficients (with CI)
   
   Nonparametric/semiparametric:
   - Natural effect models
   - Interventional effects (weaker assumptions)
   
   Sensitivity analysis [MANDATORY]:
   - Rho_MY parameter for unmeasured M→Y confounding
   - Report at what confounding level conclusion reverses

□ 4. REPORTING FORMAT:
   
   "Mechanistic biomarker analysis (L₃ Mediation):
   - Treatment: [Name]
   - Mediator: [Biomarker]
   - Outcome: [Y]
   
   Identification:
   - Sequential ignorability: [Assumed with caveats]
   - Confounders adjusted: [List]
   
   Results:
   - Total Effect: [Value], 95% CI: [L, U]
   - NDE: [Value], 95% CI: [L, U]
   - NIE: [Value], 95% CI: [L, U]
   - Proportion mediated: [X]%
   
   Sensitivity:
   - Conclusion robust to Rho_MY < [value]
   
   Interpretation:
   - [Biomarker] [does/does not] appear to mediate
     the treatment effect
   - ⚠️ Causal interpretation requires untestable
     sequential ignorability assumption"
```

---

## ⛔ TRANSPORTABILITY FOR BIOMARKERS (v5.8)

```
⛔ BIOMARKER TRANSPORTABILITY CHECKLIST

□ 1. WHEN TO ASSESS TRANSPORTABILITY:

   - Biomarker validated in Trial A, applied to Population B
   - Different cancer subtypes
   - Different lines of therapy
   - Different geographic populations
   - Pediatric extrapolation from adult data

□ 2. SELECTION DIAGRAM FOR BIOMARKERS:

   Source Trial (π*)           Target Population (π†)
   ┌─────────────┐             ┌─────────────┐
   │ Trial pop   │─────S₁─────→│ Target pop  │
   │ Biomarker   │─────S₂─────→│ Biomarker   │
   │ Tx delivery │─────S₃─────→│ Tx delivery │
   │ Outcome def │─────S₄─────→│ Outcome def │
   └─────────────┘             └─────────────┘
   
   S-nodes indicate where mechanisms DIFFER

□ 3. TRANSPORTABILITY CONDITIONS:

   Biomarker predictive effect transportable IF:
   - S₁ (population): Covariate distribution may differ
     BUT effect modification pattern invariant
   - S₂ (biomarker): Same assay, same cutpoint
   - S₃ (treatment): Same drug, same dose
   - S₄ (outcome): Same definition
   
   If S-nodes on biomarker → outcome path:
   → NOT directly transportable
   → May need target population data

□ 4. DOCUMENTATION:
   
   "Biomarker transportability assessment:
   - Source: [Trial/Study name]
   - Target: [Population description]
   
   Selection diagram analysis:
   - Population differences (S₁): [Description]
   - Biomarker assay (S₂): [Same/Different]
   - Treatment (S₃): [Same/Different]
   - Outcome (S₄): [Same/Different]
   
   Transportability status: [Direct/Conditional/Not]
   
   Adjustment required: [None/Describe]
   
   Remaining uncertainty: [Quantified]"
```

---

## ⛔ BIOMARKER-SPECIFIC HALLUCINATION PATTERNS (v5.7)

### The Core Problem

**LLMs exhibit specific hallucination patterns in biomarker/omics contexts:**

1. **Fabricated Gene-Disease Associations**
   - Confidently stating gene X is associated with disease Y without evidence
   - Mixing up similar gene names (e.g., CD274 vs CD247)
   - Inventing plausible-sounding but non-existent pathways

2. **Mechanism Confabulation**
   - Creating plausible mechanistic explanations that don't exist in literature
   - Incorrect pathway membership claims
   - Wrong protein-protein interaction statements

3. **Statistical Hallucination in Omics**
   - Inventing fold-change values
   - Fabricating p-values or FDR estimates
   - Incorrect gene set enrichment results

### Hallucination Risk Assessment

```
BIOMARKER HALLUCINATION RISK LEVELS:

HIGH RISK (Verification MANDATORY):
□ Specific gene-disease associations
□ Pathway membership claims
□ Protein-protein interaction statements
□ Specific fold-change or expression values
□ Prognostic/predictive biomarker claims
□ Drug target associations
□ Resistance mechanism claims

MODERATE RISK (Verification RECOMMENDED):
□ General pathway involvement
□ Gene family descriptions
□ Tissue expression patterns
□ General functional annotations

LOW RISK (Standard confidence):
□ Well-established housekeeping genes
□ Canonical pathway components (e.g., KRAS in MAPK)
□ Textbook-level biology
```

---

## ⛔ GENE SYMBOL VALIDATION PROTOCOL (v5.7)

```
GENE SYMBOL VALIDATION CHECKLIST:

For EVERY gene mentioned:
□ 1. Confirm official HGNC symbol
□ 2. Check for common aliases/previous symbols
□ 3. Verify not confusing with similar names

VERIFICATION SOURCES (in order of preference):
1. HGNC (genenames.org) - Gold standard
2. NCBI Gene (ncbi.nlm.nih.gov/gene)
3. UniProt (uniprot.org)
4. Ensembl (ensembl.org)

COMMON CONFUSION PATTERNS TO CHECK:
- CD274 (PD-L1) vs CD247 (CD3-zeta)
- CDKN2A vs CDKN2B
- STAT3 vs STAT1 vs STAT5
- Similar gene families (HLA genes, KIR genes, FGFR1/2/3/4)
- Alias confusion (e.g., B7-H1 = CD274 = PD-L1)

GENE REFERENCE FORMAT:
✓ CORRECT:
"CD274 (PD-L1, verified HGNC) expression was elevated..."
"FGFR3 mutations (HGNC:3690) were associated with..."
"TIM-3 (official symbol: HAVCR2) upregulation..."

✗ INCORRECT:
"PD-L1 expression was elevated..." (use official HGNC symbol)
"CD274/CD247 checkpoint..." (confusing two different genes)
"FGFR mutation..." (which FGFR? Must specify)
```

---

## ⛔ PATHWAY VERIFICATION PROTOCOL (v5.7)

```
PATHWAY VERIFICATION CHECKLIST:

For EVERY pathway claim:
□ 1. Verify pathway exists in KEGG or Reactome
□ 2. Confirm gene is actually a member
□ 3. Check directionality of regulation claims
□ 4. Cite source for non-canonical pathway membership

VERIFICATION SOURCES:
1. KEGG (genome.jp/kegg/pathway.html)
2. Reactome (reactome.org)
3. Gene Ontology (geneontology.org)
4. GSEA MSigDB (gsea-msigdb.org)

HIGH-RISK PATHWAY CLAIMS (require citation):
□ Novel pathway membership not in canonical databases
□ Cross-talk between pathways
□ Context-specific pathway activation
□ Non-canonical pathway functions

REQUIRED FORMAT FOR PATHWAY CLAIMS:
"[Gene] is a member of [Pathway] (KEGG: hsa#####)" or
"[Gene] regulates [Pathway] (PMID: ########)"
```

---

## ⛔ MECHANISM CITATION REQUIREMENTS (v5.7)

```
MECHANISM CLAIM CLASSIFICATION:

TYPE 1 - ESTABLISHED MECHANISM (textbook knowledge):
  Citation: Optional but preferred
  Examples: "KRAS mutations activate MAPK signaling"
  
TYPE 2 - WELL-SUPPORTED MECHANISM (>10 citations in literature):
  Citation: REQUIRED (at least 1 review or 3 primary papers)
  Examples: "TGF-β drives T cell exclusion in bladder cancer"

TYPE 3 - EMERGING/CONTEXT-SPECIFIC MECHANISM (<10 citations):
  Citation: REQUIRED (primary paper)
  Examples: "KDM5B regulon drives resistance in Lum-E bladder cancer"

TYPE 4 - NOVEL/HYPOTHETICAL MECHANISM:
  Citation: N/A (clearly label as hypothesis)
  Examples: "We hypothesize that X may contribute to Y"
```

---

## ⛔ BIOMARKER CONFIDENCE CALIBRATION (v5.7)

```
COMMON OVERCONFIDENCE PATTERNS IN BIOMARKER ANALYSIS:

🔴 HIGH RISK - LIKELY OVERCONFIDENT:
□ "Gene X is a biomarker for Y" (without validation cohort)
□ "This signature predicts response" (single cohort)
□ "Expression level of X determines outcome" (correlation ≠ causation)
□ Specific fold-change thresholds without uncertainty
□ "The mechanism is..." (without mechanistic validation)

🟡 MODERATE RISK - REQUIRES HEDGING:
□ "Gene X is associated with Y" → "...in this cohort"
□ "Higher expression correlates with..." → "...suggests association"
□ "Enrichment of pathway X" → "...in this analysis"

✅ APPROPRIATE CONFIDENCE:
□ "In the discovery cohort, gene X showed association with Y (P < 0.05, FDR < 0.1)"
□ "Validation is required to confirm..."
□ "This exploratory analysis suggests..."
```

---

## ⛔ P-VALUE HISTOGRAM DIAGNOSTIC (v5.6)

```
BEFORE ACCEPTING ANY DIFFERENTIAL EXPRESSION RESULTS:

□ Plot p-value histogram (binwidth ≈ 0.025)
□ INSPECT null component (p > 0.5 region):
  - Should be approximately FLAT (uniform)
  - Height estimates π₀ (proportion true nulls)

□ INSPECT alternative component (p < 0.1 region):
  - Should show PEAK near 0 (signal)
  - Shoulder indicates lower power for some tests

⚠️ WARNING SIGNS - DO NOT PROCEED:

🔴 HISTOGRAM ENTIRELY FLAT:
   → No true signal OR very poor statistical power
   → CHECK: sample size, effect sizes, technical quality

🔴 PEAK AT p ≈ 1:
   → Anti-conservative (model misspecification)
   → CHECK: variance estimation, distributional assumptions
   → LIKELY: overdispersion not modeled

🔴 MULTIPLE MODES OR IRREGULAR SHAPE:
   → Batch effects or confounding
   → CHECK: PCA/MDS for clustering by batch
   → MUST RESOLVE before proceeding

REQUIRED RESPONSE TO DIAGNOSTIC FAILURES:

🔴 Anti-conservative (peak at p ≈ 1):
   1. Check variance estimation method
   2. Model overdispersion (use negative binomial)
   3. Check for outlier samples inflating variance
   4. DO NOT proceed with FDR correction until resolved

🔴 No signal (flat histogram):
   1. Verify biological hypothesis is reasonable
   2. Check sample size / power
   3. Consider less stringent filtering
   4. May indicate no true differential expression

🔴 Batch effects (irregular shape):
   1. Include batch as covariate
   2. Use ComBat or similar correction
   3. Verify correction worked (re-check histogram)
   4. Consider removing problematic batches
```

---

## ⛔ BLOCKING FACTOR & CONFOUNDING CHECKLIST (v5.6)

```
BEFORE ANY DIFFERENTIAL ANALYSIS:

□ 1. LIST ALL POTENTIAL BLOCKING FACTORS:
   - Batch / run / plate: _____________
   - Sample collection date: _____________
   - Technician / site: _____________
   - Sequencing lane: _____________
   - Paired samples (pre/post): _____________
   - Other: _____________

□ 2. CHECK FOR CONFOUNDING:
   ┌─────────────────────────────────────────────────────────────┐
   │ Question                                    │ Status        │
   ├─────────────────────────────────────────────┼───────────────┤
   │ Is outcome balanced across batches?         │ [YES/NO/⚠️]   │
   │ Are treatment groups mixed across dates?    │ [YES/NO/⚠️]   │
   │ Could batch explain apparent effects?       │ [YES/NO/⚠️]   │
   │ Are technical replicates balanced?          │ [YES/NO/NA]   │
   └─────────────────────────────────────────────┴───────────────┘
   
   If ANY = NO or ⚠️ → CONFOUNDING RISK, must address

□ 3. INCLUDE BLOCKING FACTORS IN MODEL:
   - Paired design → Paired analysis REQUIRED
   - Batch present → Include batch as covariate
   - Multiple sites → Mixed model with random site effect
   - Multiple time points per subject → Repeated measures

□ 4. COMPARE RESULTS WITH/WITHOUT BLOCKING:
   - More genes with blocking? → Expected (increased power)
   - FEWER genes with blocking? → ⚠️ Previous results may have been
     inflated by confounding
```

---

## ⛔ BATCH EFFECTS ASSESSMENT PROTOCOL (v6.0)

### Conceptual Foundation

Batch effects are systematic technical variation introduced by laboratory conditions, reagent lots, processing dates, personnel, equipment, or facility differences. They are "the biggest challenge faced by genomics research" (Irizarry & Love, 2021; Leek et al., 2010).

⛔ CONSEQUENCE: An analysis with undetected batch-outcome confounding is fundamentally unreliable. No statistical method can rescue it.

### Mandatory Batch Assessment Checklist

```
⛔ BATCH EFFECTS ASSESSMENT (MANDATORY for all high-throughput analyses):

PHASE 1: BATCH VARIABLE IDENTIFICATION
   Identify ALL potential batch variables:
   - Processing date (most common)
   - Reagent lot / library preparation kit
   - Sequencing run / flow cell / lane
   - Laboratory / facility / operator / instrument
   - Sample storage duration / freeze-thaw cycles
   - Tissue collection site (multi-center studies)
   - RNA/DNA extraction method or date
   
   If processing date NOT recorded -> flag as metadata deficiency

PHASE 2: BATCH-OUTCOME CONFOUNDING CHECK
   Cross-tabulate each batch variable x outcome:
   BALANCED -> adjustable
   PARTIALLY CONFOUNDED -> caution (reduced power)
   COMPLETELY CONFOUNDED -> ⛔ CRITICAL
     Batch and outcome NOT IDENTIFIABLE. No method can resolve this.
     Document explicitly. State conclusions not supported.

PHASE 3: EXPLORATORY DETECTION (EDA)
   PCA/MDS colored by batch (one plot per variable) AND by outcome
   - Cluster by biology not batch -> PASS
   - Cluster primarily by batch -> STOP
   NOTE: Single most informative batch diagnostic
   
   Hierarchical clustering dendrogram colored by batch AND outcome
   P-value histogram: multiple modes/irregular -> possible batch effects

PHASE 4: CORRECTION ASSESSMENT
   Linear model with batch covariate -> PREFERRED when feasible
   
   ComBat (Johnson et al., 2007):
   - Must include biological variables to avoid removing signal
   - Data leakage if applied before train/test split
   
   SVA (Leek & Storey, 2007):
   - Can remove real signal if misconfigured
   
   RUV: Performance depends on control gene quality

   Correction validation:
   - Re-run Phase 3 diagnostics after correction
   - PCA no longer shows batch clustering
   - P-value histogram improved
   - Biological signal preserved
   WARNING: If signal disappears -> correction too aggressive 
   OR original signal was batch-driven

   Data leakage:
   ⛔ ComBat/SVA/RUV on ALL samples before split -> LEAKAGE
   Correct: Estimate on training only, apply to test
   OR: Include batch as covariate (safer, stays within CV loop)
```

### Batch-Specific Training Error Warning

```
⛔ BATCH EFFECTS AND TRAINING ERROR

When training-test gap is GREEN but CV error is suspiciously low:

Check: Does the classifier predict BATCH better than BIOLOGY?

1. Train on biological outcome -> record CV error
2. Train on batch variable -> record CV error

⛔ If batch CV error < biological CV error:
   "Classifier may be learning batch structure rather than biological signal."
   (Per Irizarry & Love, 2021)
```

---

## ⛔ EMPIRICAL BAYES AND HIERARCHICAL MODEL EVALUATION (v6.0)

### Conceptual Foundation

Empirical Bayes (EB) methods "borrow strength" across features to improve per-feature inference. In genomics, this typically means using information from thousands of genes to improve variance estimates for each individual gene, producing "moderated" test statistics that are more reliable than standard t-tests, particularly with small sample sizes.

The core statistical insight (Smyth, 2004; Irizarry & Love, 2021): Gene-specific sample variances follow a scaled F-distribution. The posterior mean shrinks observed variances toward the global variance, preventing genes with spuriously small variance from dominating significance lists.

⛔ CONSEQUENCE: Evaluating a differential expression analysis that used standard t-tests when moderated statistics were appropriate is itself an analytical failure that SILAS must detect.

### EB Method Selection Evaluation

```
⛔ EMPIRICAL BAYES METHOD SELECTION CHECK:

□ 1. DATA TYPE -> METHOD MATCH:
   
   Microarray (log-transformed continuous):
   - limma with standard pipeline -> APPROPRIATE
   - Standard t-test -> SUBOPTIMAL (moderation recommended)
   - DESeq2/edgeR -> WRONG (these are for count data)
   
   RNA-seq counts:
   - DESeq2 -> APPROPRIATE (shrinkage on dispersion)
   - edgeR (quasi-likelihood) -> APPROPRIATE
   - limma-voom -> APPROPRIATE (variance modeling after voom transform)
   - Standard t-test on counts -> WRONG (requires count-appropriate model)
   - Standard t-test on log-CPM -> SUBOPTIMAL (loses mean-variance relationship)
   
   Spatial transcriptomics:
   - Method depends on data type (spot-level counts vs. deconvolved)
   - Must account for spatial autocorrelation
   - Standard EB methods may need spatial extension

□ 2. SAMPLE SIZE -> MODERATION NECESSITY:
   
   n >= 10 per group: EB moderation RECOMMENDED
   n = 3-9 per group: EB moderation REQUIRED
   n < 3 per group: ⛔ Insufficient even with EB; pre-specified hypotheses only
```

### EB Model Diagnostics

```
⛔ EMPIRICAL BAYES DIAGNOSTIC CHECKLIST:

□ 1. PRIOR DISTRIBUTION FIT:
   Check: QQ-plot of observed vs. theoretical (scaled F) variances
   PASS: QQ-plot approximately linear
   WARNING: Systematic deviation in tails
   FAIL: Multimodal variance distribution -> unmodeled heterogeneity (batch effects?)

□ 2. SHRINKAGE BEHAVIOR:
   Check: Plot observed vs. moderated variances
   PASS: Classic shrinkage pattern (extremes move toward center)
   WARNING: Very little shrinkage (d0 very small)
   FAIL: Non-monotonic shrinkage -> model misspecification

□ 3. PRIOR DEGREES OF FREEDOM (d0):
   Typical: Microarray d0 often 3-10; RNA-seq varies
   FLAG if d0 < 1: Weak prior (EB may not help)
   FLAG if d0 > 50: Very strong prior (check for artifact)

□ 4. MODERATED vs. STANDARD COMPARISON:
   Expected: Top genes shift from low-variance to high-effect-size
   WARNING: If moderated finds FEWER significant -> standard results 
   likely inflated by variance instability

REPORTING FORMAT:
"Differential expression: [method] with empirical Bayes moderation
- Prior degrees of freedom: d0 = [value]
- Prior variance: s20 = [value]  
- Variance distribution fit: [ADEQUATE/WARNING/FAILED]
- Shrinkage behavior: [EXPECTED/ANOMALOUS]
- Moderated vs. standard comparison: [Consistent/Divergent]"
```

---

## ⛔ UNIVERSAL vs. DIFFERENTIAL EFFECT CLASSIFICATION (v5.6)

```
EFFECT CLASSIFICATION (Must be INSIDE CV loop):

DIFFERENTIAL: Changes DIFFERENTLY between outcome groups (predictive)
UNIVERSAL: Changes SIMILARLY in all patients (drug effect, NOT predictive)
NULL: No significant change

⚠️ UNIVERSAL features:
- Have LARGE effect sizes
- Have ZERO predictive value
- Data-driven selection often picks them by mistake

EFFECT CLASSIFICATION DOCUMENTATION:

"Features classified as DIFFERENTIAL (outcome-predictive) vs 
UNIVERSAL (drug effect, not predictive) using interaction analysis.

Classification performed INSIDE each CV fold to prevent leakage.

Results:
- DIFFERENTIAL features: [N] ([%])
- UNIVERSAL features: [N] ([%])
- NULL/MIXED features: [N] ([%])

⚠️ UNIVERSAL features excluded from predictive modeling despite 
large effect sizes, as they do not discriminate between outcomes."
```

---

## ⛔ OMICS DATA LEAKAGE PREVENTION (v5.4)

### The Core Problem

```
TYPICAL OMICS SCENARIO:
- Genes/proteins (p): 20,000+
- Samples (n): 20-100
- p/n ratio: 200-1000+ (CRITICAL RISK)

DOCUMENTED FAILURE:
- n = 26 patients, p = 1,377 features
- Feature selection on ALL data → AUC 0.905
- Proper nested CV → AUC 0.506 (random)
- Pre-specified hypothesis → AUC 0.881 (valid)
```

### Omics Pipeline Leakage Checklist (MANDATORY)

```
BEFORE ANY OMICS PREDICTIVE ANALYSIS:

□ 1. NORMALIZATION - Uses outcome groups? [YES → Inside CV / NO → OK]
□ 2. FILTERING - Based on outcome? [YES → Inside CV / NO → OK]
□ 3. BATCH CORRECTION - Outcome in model? [YES → ⛔ LEAKAGE]
□ 4. DIFFERENTIAL EXPRESSION - Using all data? [⛔ LEAKAGE - Inside CV]
□ 5. FEATURE SELECTION - Before CV split? [⛔ LEAKAGE]
□ 6. CORRELATION/VIF FILTERING - With outcome? [YES → Inside CV]

⛔ IF ANY OUTCOME-DEPENDENT STEP IS OUTSIDE CV → ANALYSIS INVALID
```

### Correct vs. Incorrect Pipelines

```
⛔ BIASED (Common Error):
ALL DATA → Differential Expression → Select Top Genes → CV → AUC 0.90+ (INVALID)

✅ UNBIASED (Correct):
FOR EACH OUTER FOLD:
    TRAINING ONLY → DE Analysis → Feature Selection → Inner CV for λ → Train
    TEST FOLD → Apply model → Record prediction
AGGREGATE → Honest AUC ± SE
```

---

## ⛔ HIGH-DIMENSIONAL SAFEGUARDS (v5.4)

```
OMICS p/n RISK ASSESSMENT:

p/n < 10    → MODERATE: Regularization recommended
p/n 10-100  → HIGH: Regularization REQUIRED
p/n 100-500 → VERY HIGH: Lasso/Elastic Net + nested CV
p/n > 500   → EXTREME: Dimension reduction + Lasso, external validation MANDATORY

⛔ PROHIBITED when p >> n:
- Standard logistic regression
- Stepwise selection without nested CV
- t-test selection → train classifier (data leakage)
- DESeq2 → select significant → classifier (data leakage)

✅ REQUIRED:
- Lasso (L1) or Elastic Net
- ALL tuning via inner CV
- ALL feature selection inside outer CV
- Feature stability analysis
- P-value histogram check
- Empirical Bayes where applicable
```

---

## ⛔ SAMPLE SIZE DECISION FRAMEWORK

```
n > 100       → Nested CV + full protocols
              □ P-value histogram
              □ Blocking factor check
              □ VST for count data
              □ Bootstrap CI
              □ Feature stability

n = 50-100    → Nested CV with CAUTION + stability MANDATORY
              □ Consider empirical Bayes
              □ Cluster stability if clustering

n = 30-50     → ⚠️ Pre-specified PREFERRED
              □ Empirical Bayes REQUIRED
              □ Very limited feature selection

n < 30        → ⛔ Pre-specified ONLY
              □ Empirical Bayes MANDATORY
              □ Data-driven discovery prohibited
```

---

## Biomarker Performance Reporting

```
⛔ PROHIBITED:
✗ Training AUC/accuracy
✗ AUC from CV where feature selection was outside loop
✗ Performance where effect classification used all data
✗ "AUC = 0.85" without CI

✅ REQUIRED:
✓ Nested CV (k ≥ 5) with feature selection INSIDE - mean ± SE
✓ Feature stability (Jaccard index ± SE)
✓ Training-test gap with warning flag
✓ Bootstrap 95% CI for AUC
✓ External validation plan
✓ P-value histogram status

FORMAT:
"AUC = 0.75, 95% Bootstrap CI [0.67, 0.83] (nested 5×5 CV, B=2000)
Jaccard stability = 0.62 ± 0.08
Training-test gap = 0.08 (🟢 OK)
P-value histogram: OK, estimated π₀ = 0.78"
```

---

## Output Template v6.0 (Biomarker-Specific)

```markdown
### **Header**
**Analysis Title:** [Title]
**SILAS Version:** 6.0 Consolidated
**Companion:** Biomarker & Mechanism v6.0

---

### **Biomarker Causal Classification**

**Classification:**
- Biomarker type: [PROGNOSTIC/PREDICTIVE/PRESCRIPTIVE/MECHANISTIC]
- PCH layer: [L₁/L₂/L₃]
- Estimand: [Description]

**Identification Status:**
- Strategy: [Association/RCT/Backdoor/Mediation]
- Assumptions documented: [YES/NO]
- CHT compliance: [COMPLIANT/WARNING]

**For Predictive (L₂):**
- Interaction effect: [Value], 95% CI: [L, U]
- Interaction p: [Value]
- Identification: [Method]

**For Prescriptive (L₂ CATE):**
- CATE method: [Method]
- Cross-fitting: K = [N]
- Heterogeneity: [Detected/Not detected]
- ⚠️ CATE ≠ ITE (CHT noted)

**For Mechanistic (L₃):**
- Mediation method: [Method]
- NDE: [Value], NIE: [Value]
- Proportion mediated: [X]%
- Sequential ignorability: [Assumed/Sensitivity performed]

---

### **Batch Effects Assessment** (If High-Throughput Data)

**Batch Variables Identified:**
- [List all identified batch variables]
- Metadata completeness: [Complete/Partial — missing: list]

**Confounding Assessment:**
- [Batch var 1] × Outcome: [BALANCED/PARTIAL/CONFOUNDED]
- Overall confounding status: [CLEAR/WARNING/CRITICAL]

**EDA Diagnostics:**
- PCA batch clustering: [None/Partial/Primary]
- P-value histogram: [OK/Anomalous]

**Correction Applied:**
- Method: [None needed/Linear model/ComBat/SVA/RUV/Other]
- Validation: [PCA improved/P-value histogram improved/Controls preserved]
- Data leakage check: [CLEAN/REQUIRES CORRECTION]

**Batch classifier comparison:** [Not performed/Batch error: X, Bio error: Y]
**Batch Effects Status:** [CLEAN/CORRECTED/UNRESOLVED/CRITICAL]

---

### **Empirical Bayes Assessment** (If Differential Expression)

**Method:**
- EB framework: [limma/DESeq2/edgeR/limma-voom/other]
- Data type match: [APPROPRIATE/SUBOPTIMAL/WRONG]

**Prior Diagnostics:**
- d₀ (prior df): [Value]
- Variance distribution fit: [PASS/WARNING/FAIL]
- Shrinkage behavior: [Expected/Anomalous]

**EB Assessment:** [APPROPRIATE/SUBOPTIMAL/PROBLEMATIC]

---

### **Transportability Assessment**

**Source-Target Mapping:**
- Source: [Trial/Study]
- Target: [Population]
- S-nodes identified: [List]
- Transportability: [Direct/Conditional/Not]

---

### **LLM Hallucination Safeguards**

**Gene Symbol Validation:**
- Genes mentioned: [List]
- HGNC verification: [Complete/Partial]

**Pathway Verification:**
- Claims verified: [X/Y]

**Mechanism Citations:**
- Type 1 (textbook): [N]
- Type 2-3 (require citation): [N/M cited]

---

### **Statistical Rigor Assessment**

**P-Value Histogram:**
- Shape: [Expected/Anomalous]
- π₀ estimate: [Value]

**Sample Size:**
- n: [Value], features: [Value]
- EPP/SPP: [Value] → Status: [OK/WARNING]

**Data Leakage Check:**
- Pipeline assessment: [CLEAN/REQUIRES CORRECTION]

---

### **Causal Validity Score:** [1-5]
**Deficiencies:** [None/List]

### **LLM System Integrity Score:** [1-5]
```

---

## Quick Reference Card v6.0 (Biomarker)

### Biomarker Classification Quick Check
```
Predicts outcome regardless of Tx? → PROGNOSTIC (L₁)
Predicts differential Tx response? → PREDICTIVE (L₂)
Guides individual Tx selection?    → PRESCRIPTIVE (L₂ CATE)
Explains Tx mechanism?             → MECHANISTIC (L₃)
```

### Gene Symbol Quick Check
```
Using alias? → Convert to official HGNC symbol
Similar names? → Double-check not confused
Format: "SYMBOL (alias if common) - verified HGNC"
```

### Pathway Claim Quick Check
```
Pathway claim? → Check KEGG/Reactome
Novel membership? → Citation required
Standard pathway? → Still verify gene is member
Format: "Gene in Pathway (KEGG: hsa#####)"
```

### Empirical Bayes Quick Check
```
Microarray → limma
RNA-seq counts → DESeq2 or edgeR or limma-voom
Standard t-test with n < 10/group → ⛔ Use EB instead
d₀ < 1 → weak prior (EB may not help)
d₀ > 50 → very strong prior (check for artifact)
Multimodal variance histogram → batch effects?
```

### Batch Effects Quick Check
```
Processing date recorded? → Must be
Batch × Outcome confounded? → ⛔ if YES, results unreliable
PCA colored by batch? → Primary diagnostic
Correction applied before train/test split? → DATA LEAKAGE
Classifier predicts batch better than biology? → ⛔ STOP
After correction: PCA clean AND p-value histogram OK? → Proceed
```

### Biomarker Confidence Quick Check
```
"is a biomarker" → Requires validation
"predicts" → Needs hedging or validation
"causes/drives" → Verify causal evidence
Fold-change → Needs CI
```

---

## Version History

| Version | Date | Key Changes |
|---------|------|-------------|
| 5.0 | 2024 | Initial companion |
| 5.4 | Dec 2025 | Nested CV, leakage prevention |
| 5.6 | Dec 2025 | Holmes-Huber: p-value histogram, empirical Bayes stub |
| 5.7 | Dec 2025 | LLM Hallucination Safeguards |
| 5.8 | Dec 2025 | PCH Biomarker Classification with identification requirements |
| **6.0** | **Feb 2026** | **Expanded EB evaluation protocol (replaces stub), batch effects assessment, dimension reduction/batch correction leakage checks, stratified CV, periodic review inheritance** |

---

**Document Version:** 6.0 Consolidated  
**Last Reviewed:** February 2026  
**Next Scheduled Review:** August 2026 (semi-annual)  
**Statistical Foundation:** Holmes & Huber (2018) + James et al. (2023, ISLP) + Irizarry & Love (2021) + Smyth (2004) + Love et al. (2014)  
**Causal Foundation:** Bareinboim (2025), Wager (2024)  
**Hallucination Prevention:** Gene/pathway databases + citation requirements + GBG protocol (core framework)

---

## License

**SILAS v6.0 (Systematic Integrated Logical Analytical System) — Biomarker Companion**
© 2025–2026 Craig B. Davis (ORCID: 0000-0002-1703-451X)

Licensed under Creative Commons Attribution 4.0 International (CC-BY 4.0).
https://creativecommons.org/licenses/by/4.0/

You are free to:
- **Share** — copy and redistribute the material in any medium or format
- **Adapt** — remix, transform, and build upon the material for any purpose, including commercially

Under the following terms:
- **Attribution** — You must give appropriate credit, provide a link to the license, and indicate if changes were made. You may do so in any reasonable manner, but not in any way that suggests the licensor endorses you or your use.
- **No additional restrictions** — You may not apply legal terms or technological measures that legally restrict others from doing anything the license permits.

**Citation:**
> Davis CB. SILAS: Systematic Integrated Logical Analytical System, v6.0. Zenodo. 2026. DOI: [to be assigned]. https://github.com/craigbdavis/silas-framework

**Disclaimer:** SILAS is a methodological framework intended to support rigorous analysis. It does not substitute for domain expertise, regulatory compliance, or professional judgment. Users are responsible for verifying that SILAS application is appropriate for their specific context.

---

**End of Biomarker Companion Document v6.0**


