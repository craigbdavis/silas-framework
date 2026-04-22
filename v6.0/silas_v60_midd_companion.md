# SILAS MIDD Companion v6.0 (Consolidated)
*Model-Informed Drug Development with Causal Exposure-Response Protocols and Complete Statistical Documentation*

## ⛔ DOCUMENT STATUS

**Version:** 6.0 Consolidated  
**Release Date:** February 2026  
**Companion For:** SILAS Two-Tier Hybrid Framework v6.0  
**Consolidation:** This document is SELF-CONTAINED and does not require access to previous versions.  
**Review Protocol:** Inherits from SILAS Core Framework v6.0 §PERIODIC REVIEW AND MAINTENANCE PROTOCOL.  
**Last Reviewed:** February 2026

---

## Activation Triggers

This companion is **automatically activated** when detecting:
- Population PK/PD modeling
- Exposure-response analysis
- Dose optimization
- Clinical trial simulation
- Adaptive trial design
- Covariate selection in pharmacometrics
- Model-based drug development strategy
- Regulatory submission modeling
- PBPK modeling
- QSP/systems pharmacology
- Drug dosing recommendations
- PK/PD parameter claims
- Causal dose-response interpretation
- Optimal dose selection claims
- Longitudinal dosing analysis

---

## ⛔ CAUSAL E-R IDENTIFICATION PROTOCOL (v5.8)

### The Core Problem

**Standard E-R analysis often conflates association with causation:**

```
⛔ THE CONFOUNDING PROBLEM IN E-R ANALYSIS

NAIVE APPROACH (Association, L₁):
┌─────────────────────────────────────────────────────────────┐
│ "Higher exposure → Better response"                        │
│ Fit: Response ~ f(Exposure)                                │
│ Problem: This is P(Response | Exposure), NOT               │
│          P(Response | do(Exposure))                        │
└─────────────────────────────────────────────────────────────┘

WHY THIS FAILS - Confounding by Indication:

          Disease Severity (U)
              ↙         ↘
           Dose    →    Response
              ↘         ↗
               Exposure

- Sicker patients receive HIGHER doses
- Sicker patients have WORSE outcomes
- Naive E-R is BIASED (understates benefit, may show harm)

CAUSAL APPROACH (Interventional, L₂):
┌─────────────────────────────────────────────────────────────┐
│ "What WOULD response be if we SET exposure to level x?"    │
│ Estimand: P(Response | do(Exposure = x))                   │
│ Requires: Identification strategy                          │
└─────────────────────────────────────────────────────────────┘
```

### Identification Decision Tree

```
⛔ CAUSAL E-R IDENTIFICATION DECISION TREE

Question 1: Is exposure randomized or mechanistically determined?
│
├─ RANDOMIZED (RCT with random dose assignment):
│  → Direct identification
│  → E-R curve causally interpretable
│  → Still check: Dropout, adherence, time-varying issues
│
└─ NOT RANDOMIZED (most PopPK/PD scenarios) → Continue

Question 2: Are all confounders of Dose → Response measured?
│
├─ YES → BACKDOOR ADJUSTMENT
│  □ Draw DAG with all variables
│  □ Identify adjustment set Z
│  □ P(Response | do(Exposure)) = Σ_z P(Response | Exposure, Z) P(Z)
│  □ Use AIPW or G-computation for estimation
│
└─ NO/UNCERTAIN → Continue

Question 3: Is there time-varying treatment-confounder feedback?
│
├─ YES → G-METHODS REQUIRED
│  □ Standard regression INVALID
│  □ Use G-computation, IPTW, or TMLE
│  □ Sequential backdoor criterion
│
└─ NO → Continue

Question 4: Is there a valid instrument for exposure?
│
├─ YES → INSTRUMENTAL VARIABLES
│  □ Randomization indicator (ITT as IV for exposure)
│  □ Genetic variants affecting metabolism
│  □ Identifies LATE, not ATE
│
└─ NO → PARTIAL IDENTIFICATION
   □ Bounds on causal E-R
   □ Sensitivity analysis required
```

---

## ⛔ CONFOUNDING BY INDICATION PROTOCOL (v5.8)

### Detection and Adjustment

```
⛔ CONFOUNDING BY INDICATION CHECKLIST

□ 1. DETECTION:

   Warning signs that confounding may be present:
   
   ⚠️ Clinical practice involves dose adjustment based on:
   - Disease severity (sicker → higher dose)
   - Body weight (heavier → higher dose, but weight → response)
   - Renal function (lower GFR → lower dose, but GFR → response)
   - Prior response (poor response → dose escalation)
   - Side effects (AEs → dose reduction)
   
   Diagnostic:
   - Plot exposure distribution by baseline covariates
   - Check: Are sicker patients systematically different in exposure?

□ 2. DAG CONSTRUCTION:

   Minimal E-R DAG:
   
   Baseline Covariates (X)
          ↓
          ↓
     ┌────┴────┐
     ↓         ↓
   Dose  →  Exposure  →  Response
     ↑                      ↑
     └──────────────────────┘
            (via disease severity U)
   
   Elements to include:
   □ Baseline disease severity (measured)
   □ Baseline disease severity (unmeasured) → show as U
   □ All dose-determining covariates
   □ Exposure (AUC, Cmax, Cmin, etc.)
   □ Response (efficacy/safety endpoint)
   □ Time-varying covariates if longitudinal

□ 3. IDENTIFICATION STRATEGY:

   If backdoor adjustment possible:
   
   a) Identify Z that blocks all backdoor paths Exposure ← ... → Response
   b) For each z:
      - Estimate P(Response | Exposure, Z = z)
      - Weight by P(Z = z)
   c) Sum over z to get P(Response | do(Exposure))
   
   Standard adjustment sets in E-R:
   - Baseline disease severity measures
   - Body weight, BMI
   - Renal function (eGFR, CrCl)
   - Hepatic function (if relevant)
   - Concomitant medications
   - Prior treatment history

□ 4. SENSITIVITY ANALYSIS:

   E-value for unmeasured confounding:
   - Report: "Conclusion robust to unmeasured confounder with
     HR association ≥ [E-value] with both exposure and response"
   
   Rosenbaum bounds:
   - Report: "Conclusion sensitive to hidden bias Γ > [value]"
```

---

## ⛔ TIME-VARYING CONFOUNDING PROTOCOL (v5.8)

### G-Methods for Longitudinal E-R

```
⛔ TIME-VARYING CONFOUNDING CHECKLIST

□ 1. DETECTION:

   Time-varying confounding present IF:
   
   ┌─────────────────────────────────────────────────────────────┐
   │ At each time t:                                            │
   │                                                            │
   │ L_t (time-varying covariate, e.g., lab value)              │
   │   ↓                     ↘                                  │
   │ A_t (dose decision) → L_{t+1} → Y (outcome)                │
   │                                                            │
   │ L_t affects A_t (confounding)                              │
   │ A_t affects L_{t+1} (treatment-confounder feedback)        │
   │                                                            │
   │ ⚠️ Standard adjustment for L_t CREATES BIAS                │
   │ (blocks causal paths through L_{t+1})                      │
   └─────────────────────────────────────────────────────────────┘

□ 2. G-COMPUTATION:

   For each subject, simulate:
   1. Set exposure according to target regime
   2. Draw L values from fitted confounder models
   3. Propagate through time
   4. Predict final outcome
   5. Average over simulations
   
   Assumptions:
   - Sequential backdoor criterion satisfied
   - No unmeasured time-varying confounders
   - Models correctly specified

□ 3. INVERSE PROBABILITY OF TREATMENT WEIGHTING (IPTW):

   Weight at each time t:
   w_t = P(A_t | A_{t-1}) / P(A_t | A_{t-1}, L_t)
   
   Cumulative weight:
   W = ∏_t w_t
   
   ⚠️ Weight stabilization often needed:
   - Stabilized weights: multiply by numerator from marginal model
   - Truncation: trim extreme weights

□ 4. REPORTING FORMAT:

   "Longitudinal E-R analysis with time-varying confounding:
   - Method: [G-computation / IPTW / TMLE]
   - Time-varying confounders adjusted: [List]
   - Sequential backdoor: [Assumed with documentation]
   
   Results:
   - Causal E-R at [exposure levels]: [Values with CI]
   - Comparison to naive regression: [Description]
   
   Assumptions:
   - No unmeasured time-varying confounding
   - [Other relevant assumptions]"
```

---

## ⛔ AIPW FOR DOSE-RESPONSE (v5.8)

### Doubly Robust E-R Estimation

```
⛔ AIPW PROTOCOL FOR CAUSAL E-R

□ 1. WHEN TO USE:

   - Cross-sectional or single-timepoint E-R
   - Backdoor identification satisfied
   - Both propensity and outcome models can be fitted
   - Want protection against model misspecification

□ 2. IMPLEMENTATION:

   For continuous exposure (dose/AUC), discretize or use:
   
   Generalized Propensity Score (GPS):
   - Model f(Exposure | X) as conditional density
   - Often: Normal(μ(X), σ²(X))
   
   AIPW for E-R curve at exposure level e:
   
   μ̂(e) = (1/n) Σᵢ [
       m̂(e, Xᵢ) + 
       K_h(Eᵢ - e)/f̂(Eᵢ|Xᵢ) × (Yᵢ - m̂(Eᵢ, Xᵢ))
   ]
   
   Where:
   - m̂(e, x) = outcome model prediction
   - f̂(e|x) = generalized propensity score
   - K_h = kernel function

□ 3. CROSS-FITTING [MANDATORY]:

   Same as for binary treatment:
   - K ≥ 5 folds
   - Train nuisance models on K-1 folds
   - Predict on holdout fold
   - Combine across all folds

□ 4. POSITIVITY FOR CONTINUOUS EXPOSURE:

   ⚠️ Check: f̂(e|x) > ε for all x in support at target e
   
   Common issues:
   - Weight-based patients don't receive low doses
   - Very sick patients don't receive high doses
   - → Restrict inference to overlap region

□ 5. REPORTING FORMAT:

   "Causal E-R curve estimated via AIPW:
   - Exposure metric: [AUC/Cmax/etc.]
   - Identification: Backdoor adjustment for [covariates]
   - Cross-fitting: K = [N]
   
   Results at exposure levels:
   | Exposure | Response | 95% CI     |
   |----------|----------|------------|
   | [E₁]     | [μ̂(E₁)] | [L₁, U₁]   |
   | [E₂]     | [μ̂(E₂)] | [L₂, U₂]   |
   ...
   
   Positivity: [Adequate/Limited to range]
   
   Optimal exposure (if claimed):
   - Threshold: [Value], 95% CI: [L, U]
   - Method: [Bootstrap/Confidence band]
   
   ⚠️ Interpretation: Causal E-R represents expected
   response if exposure were SET to level e,
   adjusted for confounders [list]"
```

---

## ⛔ PK/PD PARAMETER VERIFICATION PROTOCOL (v5.7)

### Parameter Verification Checklist

```
PK/PD PARAMETER VERIFICATION CHECKLIST:

For EVERY PK/PD parameter cited:
□ 1. Verify against FDA label or approved SmPC
□ 2. Cross-reference with published PopPK analysis
□ 3. Check DrugBank or PubChem for basic properties
□ 4. Note source population (healthy, disease, special populations)
□ 5. Include uncertainty (SE, CI, or IIV)

VERIFICATION SOURCES (in order of preference):
1. FDA Label / USPI (most authoritative for approved drugs)
2. EMA SmPC
3. Published population PK analysis (PMID)
4. Clinical pharmacology review (FDA approval package)
5. DrugBank (drugbank.com) - for basic properties
6. PubChem (pubchem.ncbi.nlm.nih.gov)

⛔ NEVER ACCEPT WITHOUT SOURCE:
- Clearance values
- Volume of distribution
- Half-life
- Bioavailability
- EC50/IC50 values
- Therapeutic index
- Protein binding
```

### Parameter Reference Ranges

```
PK PARAMETER PLAUSIBILITY RANGES:

Clearance (L/h):
- Small molecule: 0.1 - 100 L/h
- Monoclonal antibody: 0.001 - 0.05 L/h
- Flag if outside range

Volume of distribution (L):
- Small molecule Vd: 0.1 - 1000 L
- Monoclonal Ab Vc: 2 - 8 L
- Flag if outside range

Half-life (hours):
- Small molecule: 0.5 - 100 h
- Monoclonal antibody: 100 - 800 h (days to weeks)
- Flag if outside range

Bioavailability: 0 - 100%
Protein binding: 0 - 100%

PK/PD PARAMETER FORMAT:

✓ CORRECT:
"Clearance: 5.2 L/h (95% CI: 4.1-6.3) in healthy adults
 (Source: FDA Label, Section 12.3, approved 2023)"

"EC50: 25 ng/mL (CV: 42%) from population E-R analysis
 (Source: PMID 12345678)"

"IIV on CL: 35% CV (SE: 4.2%)
 (Source: Sponsor PopPK Report, FDA Review)"

✗ INCORRECT:
"Clearance is approximately 5 L/h" (no source, no uncertainty)
"Half-life of 8 hours" (no source, no population specified)
"EC50 = 10 nM" (no source, no variability)
```

---

## ⛔ DRUG PROPERTY CITATION REQUIREMENTS (v5.7)

```
DRUG PROPERTY CLAIM CLASSIFICATION:

TYPE 1 - LABEL INFORMATION:
  Source: FDA Label / SmPC required
  Examples: Approved dose, indication, contraindications
  Format: "(Source: FDA Label, Section X)"

TYPE 2 - CLINICAL PK:
  Source: Label Section 12.3 or published analysis (PMID)
  Examples: Clearance, volume, half-life, bioavailability
  Format: "(Source: FDA Label 12.3 or PMID: XXXXXXXX)"

TYPE 3 - MECHANISTIC/PHARMACOLOGY:
  Source: Label Section 12.1 or primary literature
  Examples: Mechanism of action, target binding
  Format: "(Source: FDA Label 12.1 or PMID: XXXXXXXX)"

TYPE 4 - MODELING RESULTS:
  Source: Regulatory review or publication
  Examples: PopPK parameters, covariate effects, simulations
  Format: "(Source: FDA Clinical Pharmacology Review or PMID)"
```

---

## ⛔ DOSING RECOMMENDATION SAFEGUARDS (v5.7)

```
⛔ CRITICAL: DOSING RECOMMENDATIONS

LLMs MUST NEVER provide dosing recommendations without:
□ 1. Direct citation to approved labeling
□ 2. Specification of indication
□ 3. Specification of population
□ 4. Note on renal/hepatic adjustment if applicable
□ 5. Clear statement that this is informational, not medical advice

REQUIRED DISCLAIMER FOR ALL DOSING INFORMATION:
"Dosing information is provided for informational purposes only 
and is derived from [Source]. Clinical dosing decisions should be 
made by qualified healthcare providers based on individual patient 
factors and current prescribing information."

⛔ NEVER PROVIDE:
- Dosing recommendations without label citation
- Off-label dosing without explicit disclaimer
- Pediatric doses without pediatric-specific source
- Dose adjustments without source for specific population
```

---

## ⛔ POPULATION-SPECIFIC CLAIM VERIFICATION (v5.7)

```
POPULATION-SPECIFIC CLAIM CHECKLIST:

PEDIATRIC:
□ Age range specified?
□ Pediatric PK data cited (not extrapolated)?
□ Weight-based dosing from pediatric study?
□ FDA pediatric approval status noted?

RENAL IMPAIRMENT:
□ eGFR categories specified?
□ Dose adjustment from label/study?
□ Dialysis considerations if relevant?

HEPATIC IMPAIRMENT:
□ Child-Pugh class specified?
□ Dose adjustment from label/study?

ELDERLY:
□ Age cutoff specified (≥65, ≥75)?
□ Age-related PK changes cited?

PREGNANCY/LACTATION:
□ FDA pregnancy category or PLLR information?
□ Animal or human data cited?

FORMAT:
"[Population] dosing: [Recommendation]
 (Source: [Label section/PMID], [Population studied])"
```

---

## ⛔ MODEL EQUATION VALIDATION (v5.7)

```
MODEL EQUATION VERIFICATION:

For EVERY pharmacometric model equation:

□ 1. STRUCTURAL MODEL CHECK:
   - Standard parameterization? (CL/V vs k)
   - Compartments appropriate for drug class?
   - Transit compartments justified?

□ 2. PARAMETER BOUNDS:
   - Biologically plausible values?
   - Consistent units?
   - Positive parameters where required?

□ 3. ERROR MODEL:
   - Proportional, additive, or combined?
   - Appropriate for data type?

□ 4. COVARIATE MODEL:
   - Allometric scaling correctly applied?
   - Categorical covariates properly coded?
   - Reference values specified?

COMMON ERRORS TO FLAG:
- Allometric exponent wrong (0.75 for CL, 1.0 for V)
- Missing reference weight normalization
- Incorrect transformation (log vs natural log)
- Units mismatch
```

---

## ⛔ BOOTSTRAP CI FOR PHARMACOMETRIC PARAMETERS (v5.6)

```
BOOTSTRAP CI REQUIRED FOR:

□ All derived PK parameters (CL, V, t½)
□ Exposure metrics (AUC, Cmax, Cmin)
□ PD parameters (EC50, Emax)
□ Covariate effects
□ Secondary parameters

PHARMACOMETRIC BOOTSTRAP PROTOCOL:

1. Nonparametric bootstrap of subjects (not observations)
2. N ≥ 1000 replicates for publication
3. Report percentile-based CI
4. Check for convergence in each replicate

FORMAT:
"CL = 5.2 L/h, 95% Bootstrap CI [4.8, 5.7] (N = 2000)
 IIV on CL: 32% CV, 95% Bootstrap CI [28%, 37%]"

⛔ NOT ACCEPTABLE:
"CL = 5.2 ± 0.4 L/h" (unclear if SE, SD, or CI)
"CL = 5.2 L/h (RSE 8%)" (RSE alone insufficient for inference)
```

---

## ⛔ COMPLEXITY GUARD RAILS FOR COVARIATE MODELS (v5.6)

```
COVARIATE MODEL COMPLEXITY LIMITS:

Sample size (N) determines maximum covariates:

N > 200      → Multiple covariates OK, but justify each
N = 100-200  → ≤ 5 covariates recommended
N = 50-100   → ≤ 3 covariates recommended
N < 50       → ⛔ Very limited covariate analysis

EVENTS PER COVARIATE:
- For categorical: Min 10 subjects per category
- For continuous: Min 20 subjects per covariate

STEPWISE SELECTION REQUIREMENTS:
- Use full covariate model (FCM) or stepwise with proper criteria
- Forward inclusion: p < 0.05 (ΔOFV > 3.84)
- Backward elimination: p < 0.01 (ΔOFV > 6.63)
- Report all covariates tested, not just significant
```

---

## ⛔ COVARIATE SELECTION WITH PROPER CV NESTING (v5.4)

```
COVARIATE SELECTION VALIDATION ARCHITECTURE:

⛔ BIASED (Common Error):
ALL DATA → Stepwise covariate selection → Report final model

✅ UNBIASED (Correct):
FOR EACH CV FOLD:
    TRAINING → Covariate selection → Model building
    TEST → Evaluate predictions
    
Track: Which covariates selected in each fold?
Report: Selection frequency, final model performance

COVARIATE STABILITY REQUIREMENTS:
- Report selection frequency across folds
- Stable covariate: Selected in ≥60% of folds
- Unstable: <60% selection → interpret with caution
```

---

## Output Template v6.0 (MIDD-Specific)

```markdown
### **Header**
**Analysis Title:** [Title]
**SILAS Version:** 6.0 Consolidated
**Companion:** MIDD v6.0

---

### **Causal E-R Assessment**

**E-R Interpretation:**
- Estimand: [Association P(Y|E) / Causal P(Y|do(E))]
- PCH layer: [L₁/L₂]

**Confounding by Indication:**
- Assessment: [Detected/Minimal/Unknown]
- Exposure-severity correlation: r = [value]
- Direction of bias: [Negative/Positive/Unclear]

**Identification Strategy:**
- Method: [RCT/Backdoor/G-methods/IV/Bounds]
- Adjustment set: [List]
- Time-varying confounding: [Addressed/Not applicable]

**Estimation Method:**
- For cross-sectional: [AIPW/G-computation/Regression]
- For longitudinal: [G-formula/IPTW/DR-Sequential]
- Cross-fitting: K = [N] (if applicable)

**Positivity Check:**
- Status: [Verified/Warning]
- Overlap range: [E_min, E_max]

---

### **Causal E-R Results** (if L₂ identified)

**Causal Dose-Response:**
| Exposure | Causal Response | 95% CI |
|----------|-----------------|--------|
| [E₁]     | [μ̂(E₁)]        | [L, U] |
| [E₂]     | [μ̂(E₂)]        | [L, U] |

**Optimal Exposure (if claimed):**
- Target: [Value], 95% CI: [L, U]
- Basis: [Max efficacy / Risk-benefit / Threshold]

**Sensitivity Analysis:**
- E-value: [Value]
- Conclusion robust to: [Description]

---

### **PK/PD Parameter Verification**

**Parameters:**
- All parameters sourced: [YES/NO]
- Plausibility check: [Pass/Flags]
- Citation compliance: [Complete/Partial]

---

### **Model Complexity Assessment**

- Parameters: [p]
- Subjects: [n]
- SPP: [n/p] → Status: [OK/WARNING]

---

### **Causal Validity Score:** [1-5]
### **LLM System Integrity Score:** [1-5]
```

---

## Quick Reference Card v6.0 (MIDD)

### E-R Causality Quick Check
```
Exposure randomized? → Causal OK
Dose adjusted by severity? → CONFOUNDING (adjust or bounds)
Time-varying confounders? → G-methods required
Standard regression with TV confounders? → BIASED
```

### Confounding Assessment Quick Check
```
Higher severity → Higher dose? → Check
Higher severity → Worse outcome? → Check
Both YES? → Negative bias (understates benefit)
Use: AIPW, G-computation, or bounds
```

### G-Methods Quick Check
```
Treatment-confounder feedback? → G-methods REQUIRED
Standard adjustment? → Creates bias
G-computation available? → Recommended
IPTW weights extreme? → Try stabilized weights
```

### PK Parameter Quick Check
```
Value outside typical range? → Verify source
No uncertainty reported? → Add CI or CV
No source? → ⛔ VIOLATION
```

---

## Version History

| Version | Date | Key Changes |
|---------|------|-------------|
| 5.0 | 2024 | Initial companion |
| 5.4 | Dec 2025 | Covariate selection protocols |
| 5.6 | Dec 2025 | Bootstrap CI, complexity guard rails |
| 5.7 | Dec 2025 | LLM Safeguards: PK/PD verification, dosing |
| **5.8** | **Dec 2025** | **Causal E-R: Confounding by indication, time-varying confounding, g-methods, AIPW** |
| 5.8 Consolidated | Dec 2025 | Self-contained document with all protocols |
| **6.0** | **Feb 2026** | **Version alignment with core framework v6.0; periodic review protocol inheritance; updated cross-references** |

---

**Document Version:** 6.0 Consolidated  
**Last Reviewed:** February 2026  
**Next Scheduled Review:** August 2026 (semi-annual)  
**Statistical Foundation:** Holmes, S. & Huber, W. (2018). *Modern Statistics for Modern Biology*. Cambridge University Press. + James, G., Witten, D., Hastie, T., Tibshirani, R., & Taylor, J. (2023). *An Introduction to Statistical Learning with Applications in Python*. Springer. https://www.statlearning.com  
**Causal Foundation:** Bareinboim (2025), Wager (2024), Robins g-methods  
**Pharmacometric Standards:** FDA MIDD Guidance

---

## License

**SILAS v6.0 (Systematic Integrated Logical Analytical System) — MIDD Companion**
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
**End of MIDD Companion Document**
