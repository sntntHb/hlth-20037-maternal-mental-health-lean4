# HLTH-20037: Lean 4 Mathematical Model Formalization for HLTH-20037: HLTH-20037: Formal Systems Theory for Integrating Maternal Mental Health into MCH Programmes (Lean 4)

[![Verify Lean 4](https://github.com/sntntHb/hlth-20037-maternal-mental-health-lean4/actions/workflows/verify-lean4.yml/badge.svg)](https://github.com/sntntHb/hlth-20037-maternal-mental-health-lean4/actions/workflows/verify-lean4.yml)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25468229.svg)](https://doi.org/10.5281/zenodo.25468229)

Machine-checked, standalone **Lean 4** (`leanprover/lean4:v4.36.0`, zero external dependencies, `Init`-only) resolution of the core health-systems questions in **HLTH-20037** (Atif Rahman, Pamela J. Surkan, Claudina E. Cayetano, Patrick Rwagatare, and Kim E. Dickson, *"Grand Challenges: Integrating Maternal Mental Health into Maternal and Child Health Programmes"*, *PLOS Medicine* **10**(5), e1001442, 2013, `doi:10.1371/journal.pmed.1001442`).

## Main Formalized Theorems (`MaternalMentalHealthResolution.lean`)

| # | Lean 4 Theorem | Mathematical Statement & MCH Policy Meaning |
|---|---|---|
| **1** | `integrated_cascade_dominates_standalone` | Eliminating standalone referral drop-off ($u < 1$) raises effective coverage strictly by $s t (1 - u) > 0$. |
| **2** | `dyadic_mch_benefit_multiplier` | Accounting for child spillover $\kappa M$ strictly reduces ICER by $
rac{\kappa C}{(1+\kappa)M} > 0$. |
| **3** | `task_shifting_coverage_dominance`, `task_shifting_lmic_witness` | CHW task-shifting beats specialist-only delivery iff $e_S c_W < e_W c_S$, with exact rational LMIC witness ($3/10 > 2/25$). |
| **4** | `stepped_care_sos_optimum` | Exact SOS optimality for stepped-care CHW + specialist budget allocation ($
rac{a^2}{x_W} + 
rac{b^2}{x_S}$ on $x_W + x_S = B > 0$). |

## Verification
```bash
lean --version   # leanprover/lean4:v4.36.0
lean MaternalMentalHealthResolution.lean
python3 verify_all.py
```

## Citation

- **Version DOI (v1.0.0):** [10.5281/zenodo.25468229](https://doi.org/10.5281/zenodo.25468229)
- **Concept DOI (all versions):** [10.5281/zenodo.25468228](https://doi.org/10.5281/zenodo.25468228)
- **Zenodo Record:** https://zenodo.org/records/25468229

## Scope & Limitations

This repository provides a standalone Lean 4 (`v4.36.0`, `Init`-only) formalization of a theoretical mathematical model inspired by the cited literature. The machine-checked proofs establish properties of the formal mathematical model itself and **do not claim to resolve the underlying empirical, clinical, epidemiological, or public-health policy open problems** discussed in the referenced work.
