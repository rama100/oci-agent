# OCI Analysis Report — iter_01

## Executive Summary

- **Treatment**: `z` (from `zymu_1.csv`, scenario 1/response 1)
- **Outcome**: `y` (observed potential outcomes)
- **Dataset**: Synthetic ACIC-2016 dataset, `evals/acic2016/`, n = 4,802
- **P1 Confounders**: All 58 pre-treatment covariates `x_1` through `x_58`
- **Estimands**: ATE, ATT, ATO (ato_threshold = 0.1)
- **Estimates**:
  - ATE: **0.994** (95% CI: 0.929 – 1.060)
  - ATT: **1.023** (95% CI: 0.952 – 1.094)
  - ATO: **0.994** (95% CI: 0.929 – 1.060)
- **Overall Satisfaction**: `satisfactory_with_caveats` — covariate balance passes for all estimands, but all three show a strongly significant placebo effect warning, indicating likely residual confounding.

---

## Diagnostic Table

| Estimand | Diagnostic | Target Result | Actual Result | Grade |
|----------|-----------|---------------|---------------|-------|
| ATE | Covariate Balance | Max P1 SMD < 0.2 | Max SMD = 0.081, 0% above 0.2 | ✅ Pass |
| ATE | Overlap | < 10% extreme propensities | 0.08% outside (0.1, 0.9) | ✅ Pass |
| ATE | Placebo Outcome | No significant effect (p ≥ 0.05) | effect = 0.219, p = 9.6e-13 | ⚠️ Warning |
| ATT | Covariate Balance | Max P1 SMD < 0.2 | Max SMD = 0.088, 0% above 0.2 | ✅ Pass |
| ATT | Overlap | < 10% extreme propensities | 0.0% outside (0.1, 0.9) | ✅ Pass |
| ATT | Placebo Outcome | No significant effect (p ≥ 0.05) | effect = 0.229, p = 2.5e-12 | ⚠️ Warning |
| ATO | Covariate Balance | Max P1 SMD < 0.2 | Max SMD = 0.080, 0% above 0.2 | ✅ Pass |
| ATO | Overlap | < 10% extreme propensities | 0.0% outside (0.1, 0.9) | ✅ Pass |
| ATO | Placebo Outcome | No significant effect (p ≥ 0.05) | effect = 0.218, p = 1.2e-12 | ⚠️ Warning |

---

## Discussion

### Covariate Balance
All three estimands achieve excellent balance. The highest SMD across any covariate is 0.088 (ATT, `x_5`), well below the 0.2 threshold. No covariates exceed 0.2 in any estimand. This is a clean pass.

### Overlap
Propensity scores range from 0.082 to 0.896, with means near 0.46–0.52. Virtually no observations fall outside the (0.1, 0.9) band (< 0.1% for ATE; 0% for ATT and ATO after threshold trimming). Overlap is not a concern.

### Placebo Outcome
All three estimands show a highly significant placebo effect (p ≈ 1e-12 to 1e-13). This is a serious warning: the placebo outcome — which should be unaffected by treatment — registers a large, statistically significant effect after adjustment (~0.22). This signals:
1. **High sensitivity** of the results to at least one confounder in the model.
2. **Likely residual confounding** from variables not captured in the model.

Note that the placebo outcome is included as a covariate in the actual analysis, so the placebo failure does not directly invalidate the treatment effect estimates. However, it strongly suggests that the adjustment is incomplete.

---

## Next Steps and Remedies

### Primary Remedy: Identify and Add Missing Covariates
Train a predictive model using the placebo outcome as the target and inspect which of the 58 current covariates have the highest feature importance. These are the variables most correlated with the residual confounding signal. If additional covariates exist in the dataset capturing similar variation, add them to the spec.

**Important caveat**: The spec already includes all 58 available `x_*` columns. If the dataset has no further variables, it may be **insufficient for a credible causal analysis** — there may be unmeasured confounders that cannot be recovered from the available data.

### Secondary Remedy: Improve Propensity Model Flexibility
- Enable `augment_continuous_covariates: true` to add polynomial and bin-encoded features, allowing the propensity model to fit nonlinear covariate–treatment relationships.
- If the current propensity learner is shallow or linear, switch to a more flexible learner (e.g., gradient-boosted trees with greater depth).

### Unobserved Confounders
Given the exhausted covariate set and persistent placebo signal, consider a formal sensitivity analysis (e.g., Rosenbaum bounds or E-values) to quantify how much hidden confounding would be required to explain away the estimated treatment effect (~1.0).

### Confirmatory Experiments
If the data-generating process allows it, a randomised experiment or an instrumental variable design would eliminate residual confounding concerns entirely.
