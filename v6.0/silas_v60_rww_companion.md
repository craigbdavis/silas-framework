# SILAS RWW Companion v6.0 (Consolidated)
*Real-Win-Worth It Strategic Analysis with Causal Decision Protocols and Complete Statistical Documentation*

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
- NPV or DCF analysis
- Market size estimation
- Revenue forecasting
- Portfolio optimization
- Investment decision analysis
- Competitive analysis
- Pricing strategy
- M&A valuation
- Market prediction models
- Feature-based forecasting
- Market size or share claims
- Competitor analysis or benchmarking
- Regulatory pathway analysis
- Causal claims about business outcomes
- Policy or strategy effectiveness claims
- Cross-market generalization

---

## ⛔ INTERVENTION VS. OBSERVATION PROTOCOL (v5.8)

### The Core Distinction for Strategic Decisions

```
⛔ OBSERVATION vs. INTERVENTION IN BUSINESS ANALYSIS

COMMON ERROR IN STRATEGIC ANALYSIS:

┌─────────────────────────────────────────────────────────────┐
│ OBSERVATION (L₁):                                          │
│ "Companies with high R&D spend have higher profits"        │
│ P(Profit | High_R&D) - associational                       │
│                                                            │
│ INTERVENTION (L₂):                                         │
│ "Increasing R&D will increase our profits"                 │
│ P(Profit | do(High_R&D)) - interventional                  │
│                                                            │
│ ⚠️ These are DIFFERENT questions!                          │
│ The first may be true while the second is false.           │
└─────────────────────────────────────────────────────────────┘

WHY THEY DIFFER - Confounding Example:

       Company Quality (U)
           ↙        ↘
      R&D Spend → Profit
           ↘        ↗
            (via innovation)

- High-quality companies spend more on R&D
- High-quality companies are more profitable
- Correlation exists, but causation unclear
- Forcing a low-quality company to spend more on R&D
  may NOT increase profit
```

### Classification Checklist

```
⛔ STRATEGIC CLAIM CLASSIFICATION

For EVERY strategic claim:

□ 1. IDENTIFY CLAIM TYPE:

   OBSERVATIONAL (L₁) - "What is?":
   - "Market leaders have X characteristic"
   - "Successful launches share Y features"
   - "High performers are correlated with Z"
   → No causal interpretation, descriptive only
   
   INTERVENTIONAL (L₂) - "What if we do?":
   - "If we adopt X, outcomes will improve"
   - "Entering market Y will increase revenue"
   - "Changing price to Z will affect demand"
   → Requires identification strategy
   
   COUNTERFACTUAL (L₃) - "What would have been?":
   - "We would have succeeded if we had done X"
   - "The failure was caused by decision Y"
   - "Attribution of outcome to specific strategy"
   → Requires structural assumptions beyond L₂

□ 2. VERIFY APPROPRIATE EVIDENCE:

   L₁ claims:
   □ Correlation/association documented
   □ Survivorship bias assessed
   □ Selection effects considered
   □ Explicitly labeled as associational
   
   L₂ claims:
   □ Identification strategy specified
   □ Causal DAG documented
   □ Confounders addressed
   □ Sensitivity analysis performed
   
   L₃ claims:
   □ Additional structural assumptions stated
   □ Often not identifiable → use bounds or L₂
```

---

## ⛔ NATURAL EXPERIMENT IDENTIFICATION (v5.8)

### When Randomization is Not Possible

```
⛔ NATURAL EXPERIMENT METHODS FOR STRATEGIC ANALYSIS

□ 1. DIFFERENCE-IN-DIFFERENCES (DiD):

   Use when:
   - Policy/event affects some units, not others
   - Pre-post data available for both groups
   
   Estimand:
   τ_DiD = (Ȳ_treated,post - Ȳ_treated,pre) - 
           (Ȳ_control,post - Ȳ_control,pre)
   
   CRITICAL ASSUMPTIONS:
   ┌─────────────────────────────────────────────────────────────┐
   │ PARALLEL TRENDS [MANDATORY TO CHECK]:                      │
   │ - In absence of treatment, groups would have followed      │
   │   parallel outcome trajectories                            │
   │ - VISUALIZE pre-trends                                     │
   │ - Statistical test for pre-trend differences               │
   │                                                            │
   │ NO ANTICIPATION:                                           │
   │ - Treated units didn't change behavior before treatment    │
   │                                                            │
   │ NO SPILLOVERS:                                             │
   │ - Treatment of some units doesn't affect control outcomes  │
   └─────────────────────────────────────────────────────────────┘
   
   Validation:
   □ Plot pre-trends for both groups
   □ Test for pre-trend difference
   □ Event study specification (leads and lags)
   □ Placebo tests with fake treatment dates

□ 2. REGRESSION DISCONTINUITY DESIGN (RDD):

   Use when:
   - Treatment assigned based on cutoff on running variable
   - Units cannot precisely manipulate running variable
   
   Example: FDA approval threshold, market size cutoff
   
   Estimand:
   τ_RDD = lim_{x→c⁺} E[Y|X=x] - lim_{x→c⁻} E[Y|X=x]
   
   CRITICAL CHECKS:
   □ Running variable clearly defined
   □ Cutoff is binding (not discretionary)
   □ No manipulation around cutoff (density test)
   □ No other discontinuities at cutoff
   □ Bandwidth selection justified
   □ Sensitivity to bandwidth

□ 3. INSTRUMENTAL VARIABLES (IV):

   Use when:
   - Instrument affects treatment but not outcome directly
   
   Example: Regulatory change as IV for adoption
   
   CRITICAL CONDITIONS:
   ┌─────────────────────────────────────────────────────────────┐
   │ RELEVANCE:                                                 │
   │ - Instrument strongly affects treatment                    │
   │ - First-stage F > 10 (rule of thumb)                       │
   │                                                            │
   │ EXCLUSION RESTRICTION:                                     │
   │ - Instrument affects outcome ONLY through treatment        │
   │ - Untestable - requires theoretical justification          │
   │                                                            │
   │ INDEPENDENCE:                                              │
   │ - Instrument independent of unmeasured confounders         │
   └─────────────────────────────────────────────────────────────┘
   
   ⚠️ IV identifies LATE (Local Average Treatment Effect):
   - Effect for "compliers" only
   - May not equal ATE
```

---

## ⛔ POLICY LEARNING FRAMEWORK (v5.8)

### Evidence-Based Decision Rules

```
⛔ POLICY LEARNING PROTOCOL

□ 1. PROBLEM DEFINITION:

   Decision problem structure:
   - Treatment: Binary action (invest/don't, launch/don't)
   - Covariates X: Information available at decision time
   - Outcome Y: Payoff to maximize
   - Current policy: Status quo decision rule
   - Target: Optimal personalized decision rule π*(x)

□ 2. POLICY VALUE ESTIMATION:

   Value of policy π:
   V(Ï€) = E[Y(Ï€(X))]
   
   For a new policy, need to estimate counterfactual:
   - What outcome would we observe if we followed π?
   
   Methods:
   - IPW: Weight by propensity to match policy
   - AIPW: Doubly robust estimation
   - Direct method: Predict outcomes under policy

□ 3. OPTIMAL POLICY LEARNING:

   Simple approach:
   - Estimate τ̂(x) = E[Y(1) - Y(0) | X = x]
   - Treat if τ̂(x) > 0 (or > cost threshold)
   
   Direct optimization:
   - Learn π to maximize V̂(π) directly
   - Policy tree, policy forest methods

□ 4. REPORTING FORMAT:

   "Policy learning analysis:
   - Treatment decision: [Description]
   - Covariates for personalization: [List]
   - Current policy: [Description]
   
   Optimal policy:
   - Rule: [Description or tree]
   - Proportion treated under optimal: [X]%
   
   Policy values:
   - Current policy: VÌ' = [Value], 95% CI: [L, U]
   - Optimal policy: VÌ' = [Value], 95% CI: [L, U]
   - Improvement: ΔV̂ = [Value], 95% CI: [L, U]
   
   Assumptions:
   - Unconfoundedness (backdoor criterion satisfied)
   - Positivity (overlap adequate)
   - Transportability to deployment context"
```

---

## ⛔ TRANSPORTABILITY FOR BUSINESS DECISIONS (v5.8)

### Cross-Market Generalization

```
⛔ TRANSPORTABILITY PROTOCOL FOR STRATEGIC ANALYSIS

□ 1. WHEN TRANSPORTABILITY APPLIES:

   Any claim that findings from SOURCE apply to TARGET:
   - US market → EU market
   - Consumer segment A → Segment B
   - Historical period → Future period
   - Pilot market → Full rollout

□ 2. CONSTRUCT SELECTION DIAGRAM:

   Source (π*)                    Target (π†)
   ┌─────────────┐               ┌─────────────┐
   │ Market A    │──────S₁──────→│ Market B    │
   │ Customers   │──────S₂──────→│ Customers   │
   │ Competition │──────S₃──────→│ Competition │
   │ Regulation  │──────S₄──────→│ Regulation  │
   └─────────────┘               └─────────────┘
   
   S-nodes: Mechanisms that DIFFER between domains

□ 3. TYPES OF TRANSPORTABILITY:

   DIRECT TRANSPORTABILITY:
   - No S-nodes affect outcome mechanisms
   - P†(Y|do(X)) = P*(Y|do(X))
   - Can directly apply findings
   
   TRIVIAL TRANSPORTABILITY:
   - S-nodes only affect treatment distribution
   - Adjustment for covariate differences sufficient
   
   GENERAL TRANSPORTABILITY:
   - S-nodes affect mechanisms
   - May need target domain data
   - Apply do-calculus with S-nodes
   
   NOT TRANSPORTABLE:
   - Fundamental mechanism differences
   - Cannot generalize without target experiments

□ 4. SOFT VS. HARD INTERVENTIONS (σ-Calculus):

   ⚠️ In business, interventions are often "soft":
   
   HARD INTERVENTION (do(x)):
   - Force X to value x
   - Example: Set price to exactly $100
   
   SOFT INTERVENTION (σ_π(X)):
   - Change mechanism determining X
   - Example: Offer 20% discount (customers choose)
   
   Different identification conditions:
   - Soft interventions may be easier to identify
   - But effect differs from hard intervention

□ 5. DOCUMENTATION:

   "Transportability assessment:
   - Source: [Market/Segment/Period]
   - Target: [Market/Segment/Period]
   
   Selection diagram analysis:
   - Population differences (S₁): [Description]
   - Customer behavior (S₂): [Same/Different]
   - Competition (S₃): [Same/Different]
   - Regulation (S₄): [Same/Different]
   
   Transportability type: [Direct/Trivial/General/Not]
   
   Required adjustments: [None/List]
   
   Confidence in generalization: [High/Medium/Low]
   
   Recommended validation: [Description]"
```

---

## ⛔ MARKET DATA HALLUCINATION DETECTION (v5.7)

### The Core Problem

**LLMs exhibit specific hallucination patterns in market/business contexts:**

1. **Fabricated Market Sizes**
   - Confidently stating market is "$X billion" without verifiable source
   - Mixing up TAM/SAM/SOM figures
   - Inventing growth rates (CAGR)

2. **Competitor Confabulation**
   - Creating plausible but non-existent competitor products
   - Incorrect revenue or market share figures
   - Wrong partnership or acquisition claims

3. **Financial Data Hallucination**
   - Fabricated stock prices or valuations
   - Incorrect clinical trial timelines
   - Wrong regulatory approval dates/status

### Hallucination Risk Assessment

```
MARKET DATA HALLUCINATION RISK LEVELS:

HIGH RISK (Verification MANDATORY):
□ Specific market size figures ($ amounts)
□ CAGR or growth rate claims
□ Competitor revenue or market share
□ Stock prices or market capitalization
□ Clinical trial phase claims
□ Regulatory approval status
□ Partnership or deal values
□ Pipeline asset status

MODERATE RISK (Verification RECOMMENDED):
□ General market trends
□ Competitive landscape overview
□ Industry analyst consensus views
□ Historical regulatory precedents

LOW RISK (Standard confidence):
□ Well-known company descriptions
□ Established drug mechanisms
□ General business model descriptions
□ Public company basic facts
```

---

## ⛔ MARKET SIZE VERIFICATION PROTOCOL (v5.7)

```
MARKET SIZE VERIFICATION CHECKLIST:

For EVERY market size claim:
□ 1. Identify source (analyst report, SEC filing, industry database)
□ 2. Document source date (market data ages quickly)
□ 3. Specify TAM vs SAM vs SOM
□ 4. Note methodology (top-down vs bottom-up)
□ 5. Include uncertainty range if available

VERIFICATION SOURCES (in order of preference):
1. SEC filings (10-K, 10-Q, S-1) - Most reliable for public company data
2. Analyst reports (specific firm, specific date)
3. Industry reports (specify: McKinsey, BCG, Evaluate, IQVIA, etc.)
4. Trade publications (with date)
5. Company investor presentations (with date)

⛔ NOT ACCEPTABLE AS SOLE SOURCE:
- "Industry estimates suggest..."
- "The market is approximately..."
- "Analysts expect..."
- Any claim without specific source

MARKET SIZE CLAIM FORMAT:

✓ CORRECT:
"The global immuno-oncology market was valued at $85B in 2023 
 (Source: IQVIA Global Oncology Trends 2024, published May 2024)"

"Bladder cancer drug market: $4.2B TAM, $1.8B SAM for checkpoint 
 inhibitors (Source: Evaluate Pharma Bladder Cancer Report, Q2 2024)"

"Company X reported $2.1B revenue in FY2023 (Source: 10-K filed Feb 2024)"

✗ INCORRECT:
"The market is approximately $50B" (no source)
"Industry analysts estimate $30B opportunity" (which analysts? when?)
"The company has ~$5B in sales" (approximate figures need source)
```

---

## ⛔ COMPETITIVE INTELLIGENCE VERIFICATION (v5.7)

```
COMPETITIVE INTELLIGENCE VERIFICATION CHECKLIST:

For EVERY competitor claim:
□ 1. Verify company/product exists
□ 2. Confirm current status (not acquired, not discontinued)
□ 3. Verify pipeline stage if applicable
□ 4. Check most recent public information
□ 5. Flag if information may be outdated

HIGH-RISK COMPETITOR CLAIMS (require verification):
□ Pipeline asset phase/status
□ Partnership or collaboration claims
□ Market position or share claims
□ Comparative efficacy claims
□ Pricing information
□ Launch dates or timelines

VERIFICATION SOURCES:
1. ClinicalTrials.gov (for pipeline status)
2. SEC filings (for financials, partnerships)
3. FDA/EMA databases (for approval status)
4. Company press releases (with date)
5. Analyst reports (specific source and date)
```

---

## ⛔ FINANCIAL CLAIM CITATION PROTOCOL (v5.7)

```
FINANCIAL CLAIM REQUIREMENTS:

PUBLIC COMPANY:
□ Revenue/earnings → SEC filing (10-K, 10-Q) REQUIRED
□ Stock price → Real-time source, flagged as point-in-time
□ Market cap → Calculated from shares outstanding, source required
□ Guidance → Earnings release or SEC filing

PRIVATE COMPANY:
□ Valuation → Press release with date, note uncertainty
□ Revenue estimates → Source explicitly stated as estimate
□ Funding → Press release or Crunchbase with date

ANALYST ESTIMATES:
□ Firm name required
□ Report date required
□ Note as estimate, not fact

FORMAT:
"[Company] reported revenue of $X in [period] (Source: [Filing], [Date])"
"[Analyst firm] estimates [metric] at $X (Report: [Date])"
```

---

## ⛔ TIME-SENSITIVE DATA FLAGGING (v5.7)

```
TIME-SENSITIVE DATA PROTOCOL:

NEVER CITE WITHOUT LIVE VERIFICATION:
□ Stock prices or market capitalization
□ Current pipeline status
□ Ongoing trial enrollment
□ Current regulatory status

FLAG AS POINT-IN-TIME:
□ Market size estimates (include report date)
□ Competitive position claims (include date)
□ Partnership status (include announcement date)

EXPIRATION GUIDANCE:
- Stock prices: Valid only at moment of query
- Pipeline status: Verify if >1 month old
- Regulatory status: Verify if >1 week old for pending decisions
- Market reports: Note year, flag if >2 years old

FORMAT:
"As of [DATE], [claim]. This is point-in-time information and 
may have changed. Verification recommended for decisions."
```

---

## ⛔ REGULATORY STATUS VERIFICATION (v5.7)

```
REGULATORY STATUS VERIFICATION CHECKLIST:

For FDA/EMA status claims:
□ 1. Check FDA Orange Book (approved drugs)
□ 2. Check FDA Drugs@FDA database
□ 3. Check ClinicalTrials.gov for trial status
□ 4. Check FDA CDER calendar for upcoming decisions
□ 5. Note date of verification

VERIFICATION SOURCES:
1. Drugs@FDA (fda.gov/drugsatfda)
2. FDA Orange Book (fda.gov/orangebook)
3. EMA Union Register
4. ClinicalTrials.gov
5. FDA PDUFA calendar

HIGH-RISK CLAIMS:
□ "FDA approved" → Verify in Orange Book
□ "Phase 3" → Verify on ClinicalTrials.gov
□ "PDUFA date" → Dates change; verify current
□ "Breakthrough designation" → Verify announcement
□ "Under review" → Verify filing accepted

FORMAT:
"[Drug] approved by FDA on [DATE] for [INDICATION]
 (Source: Drugs@FDA, verified [DATE])"
```

---

## ⛔ SURVIVORSHIP BIAS DETECTION PROTOCOL (v5.6)

```
SURVIVORSHIP BIAS CHECKLIST:

□ 1. IDENTIFY THE ORIGINAL UNIVERSE:

   Ask: What was the FULL set of entities at the START?
   - All companies in industry at time T
   - All drug candidates entering phase X
   - All investments made in period Y
   
   Document:
   - Original N: [value]
   - Current N: [value]
   - Survival rate: [value]%

□ 2. ASSESS SURVIVAL SELECTION:

   ┌─────────────────────────────────────────────────────────────┐
   │ Question                                    │ Risk Level    │
   ├─────────────────────────────────────────────┼───────────────┤
   │ Are failed/acquired entities included?      │ [YES/NO]      │
   │ Could survivors differ systematically?      │ [YES/NO]      │
   │ Is the analysis using only current leaders? │ [YES/NO]      │
   │ Are delisted/bankrupt companies missing?    │ [YES/NO]      │
   └─────────────────────────────────────────────┴───────────────┘

□ 3. QUANTIFY POTENTIAL BIAS:

   If original universe reconstructable:
   - Repeat analysis with full universe
   - Compare results
   
   If not reconstructable:
   - State as limitation
   - Consider sensitivity to survival assumptions

□ 4. REPORTING:

   "Survivorship bias assessment:
   - Original universe: [N] entities at [date]
   - Current survivors: [N] ([X]%)
   - Selection mechanism: [Description]
   - Bias risk: [LOW/MODERATE/HIGH/CRITICAL]
   - Mitigation: [Steps taken or limitations noted]"
```

---

## ⛔ ENHANCED UNCERTAINTY PROPAGATION (v5.6)

```
UNCERTAINTY PROPAGATION FOR NPV/DCF:

□ 1. IDENTIFY INPUT UNCERTAINTIES:

   For each input parameter:
   - Point estimate: [value]
   - Uncertainty: [distribution or range]
   - Source of uncertainty estimate: [reference]

□ 2. PROPAGATION METHOD:

   Monte Carlo simulation:
   - N ≥ 10,000 iterations
   - Sample from input distributions
   - Track output distribution
   
   Sensitivity analysis:
   - One-way sensitivity for each input
   - Tornado diagram for key drivers

□ 3. REPORTING:

   "NPV analysis with uncertainty:
   - Point estimate: $[X]M
   - 95% CI: [$L, $U]M (Monte Carlo, N = 10,000)
   
   Key sensitivities:
   - [Input 1]: ±$[Y]M per [unit change]
   - [Input 2]: ±$[Z]M per [unit change]
   
   Probability of NPV > 0: [X]%"
```

---

## ⛔ WALK-FORWARD VALIDATION PROTOCOLS (v5.4)

```
WALK-FORWARD VALIDATION FOR TIME-SERIES:

⛔ STANDARD CV IS INVALID FOR TIME-SERIES
(Cannot use future data to predict past)

CORRECT PROTOCOL:

FOR each time period t:
    TRAINING: All data from periods 1 to t-1
    TEST: Data from period t
    
Track: Performance over time

EXPANDING WINDOW:
- Training set grows over time
- More data, but older patterns may be obsolete

ROLLING WINDOW:
- Fixed training window
- Discards old data
- May be more adaptive

REPORTING:
"Walk-forward validation with [expanding/rolling] window:
- Training window: [description]
- Test periods: [N]
- Mean performance: [value] ± [SE]
- Performance trend over time: [description]"
```

---

## Output Template v6.0 (RWW-Specific)

```markdown
### **Header**
**Analysis Title:** [Title]
**SILAS Version:** 6.0 Consolidated
**Companion:** RWW Strategic Analysis v6.0

---

### **Causal Strategy Assessment**

**Claim Classification:**
- Strategic claims identified: [X]
- L₁ (observational): [X] claims
- L₂ (interventional): [X] claims
- L₃ (counterfactual): [X] claims
- CHT compliance: [COMPLIANT/VIOLATION]

**Natural Experiment Identification:**
- Method: [DiD/RDD/IV/Backdoor/None]
- Assumptions checked: [List]
- Validity assessment: [Strong/Conditional/Weak]

**For DiD:**
- Parallel trends: [Supported/Warning]
- Pre-trend visualization: [Included/Not included]
- Estimate: [Value], 95% CI: [L, U]

**For RDD:**
- Running variable: [Name]
- Manipulation test: [Pass/Fail]
- Bandwidth: [Value], Sensitivity: [Stable/Sensitive]

**For IV:**
- Instrument: [Name]
- First-stage F: [Value]
- Exclusion restriction: [Justified/Questionable]

---

### **Policy Learning Analysis** (if applicable)

**Decision Problem:**
- Treatment: [Description]
- Target outcome: [Y]
- Current policy: [Description]

**Optimal Policy:**
- Rule: [Description]
- Proportion treated: [X]%

**Policy Value:**
- Current: [VÌ'], 95% CI: [L, U]
- Optimal: [VÌ'], 95% CI: [L, U]
- Improvement: [ΔV], 95% CI: [L, U]

---

### **Transportability Assessment**

**Generalization:**
- Source: [Description]
- Target: [Description]
- S-nodes identified: [List]
- Transportability: [Direct/Conditional/Not]
- Adjustment: [Required/None]

---

### **Market Data Verification**

- Market size claims: [X] verified
- Financial claims: [X] cited
- Regulatory status: [Verified/Pending]

---

### **Survivorship Bias Assessment**

- Universe at start: [N]
- Survival rate: [X]%
- Bias risk: [Low/Moderate/High]

---

### **Causal Validity Score:** [1-5]
### **LLM System Integrity Score:** [1-5]
```

---

## Quick Reference Card v6.0 (RWW)

### Strategic Claim Classification
```
"Companies with X do better" → L₁ (descriptive)
"Doing X will improve outcomes" → L₂ (need identification)
"We would have succeeded with X" → L₃ (counterfactual)
```

### Natural Experiment Quick Check
```
Policy/event affects some? → Consider DiD
Cutoff determines treatment? → Consider RDD
External factor affects treatment? → Consider IV
All fail? → Bounds or L₁ only
```

### DiD Quick Check
```
Pre-trends parallel? → VISUALIZE [mandatory]
Anticipation effects? → Check
Spillovers? → Check
Event study? → Recommended
```

### Market Data Quick Check
```
$ figure mentioned? → Source required (report, filing, date)
Growth rate? → Source and methodology required
Market share? → Source and date required
Format: "[Value] (Source: [Report], [Date])"
```

### Competitor Quick Check
```
Pipeline claim? → Verify on ClinicalTrials.gov
Revenue claim? → SEC filing or press release required
Partnership claim? → Press release with date required
"First/only" claim? → Competitive verification required
```

### Time-Sensitivity Quick Check
```
Stock price/market cap → Never cite without live verification
Pipeline status → Verify current on ClinicalTrials.gov
Regulatory status → Verify on FDA/EMA database
PDUFA date → Dates change - verify current
```

---

## Version History

| Version | Date | Key Changes |
|---------|------|-------------|
| 5.0 | 2024 | Initial companion |
| 5.4 | Dec 2025 | Walk-forward validation |
| 5.6 | Dec 2025 | Survivorship bias, uncertainty propagation |
| 5.7 | Dec 2025 | LLM Hallucination Safeguards |
| **5.8** | **Dec 2025** | **Causal Strategy: Natural experiments (DiD, RDD, IV), policy learning, transportability** |
| 5.8 Consolidated | Dec 2025 | Self-contained document with all protocols |
| **6.0** | **Feb 2026** | **Version alignment with core framework v6.0; periodic review protocol inheritance; updated cross-references** |

---

**Document Version:** 6.0 Consolidated  
**Last Reviewed:** February 2026  
**Next Scheduled Review:** August 2026 (semi-annual)  
**Statistical Foundation:** Holmes, S. & Huber, W. (2018). *Modern Statistics for Modern Biology*. Cambridge University Press. + James, G., Witten, D., Hastie, T., Tibshirani, R., & Taylor, J. (2023). *An Introduction to Statistical Learning with Applications in Python*. Springer. https://www.statlearning.com  
**Causal Foundation:** Bareinboim (2025), Wager (2024)  
**Hallucination Prevention:** Source verification + database confirmation

---
## License

**SILAS v6.0 (Systematic Integrated Logical Analytical System) — RWW Companion**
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

**End of RWW Companion Document**
