# GoalAI — Prediction Intelligence Lab

- **Upstream:** [adityamallia7/GoalAI-Score-predictor-26](https://github.com/adityamallia7/GoalAI-Score-predictor-26)
- **Pull request:** [#1 — feat: add Prediction Intelligence Lab with reproducible Monte Carlo analysis](https://github.com/adityamallia7/GoalAI-Score-predictor-26/pull/1)
- **Status:** Merged into `main`
- **Merged:** 23 December 2026
- **Merge commit:** [`d542fe9`](https://github.com/adityamallia7/GoalAI-Score-predictor-26/commit/d542fe9a4275ef677949432ae9d4da1d1cbe7360)

## Contribution

Built a reproducible Prediction Intelligence Lab on top of the repository's existing Poisson + Dixon-Coles match prediction model, without replacing the predictor.

- Deterministic seeded Monte Carlo simulation with configurable run counts.
- Win/draw/loss probabilities and exact scoreline frequency analysis.
- Expected goals, goal variance and prediction entropy.
- Model invariant checks and deterministic self-tests.
- 95% Wilson confidence intervals for outcome estimates.
- Controlled sensitivity scenarios and a bounded stability diagnostic.
- Integrated Prediction Lab interface, methodology documentation and CI checks for type checking, model validation and production builds.

## Upstream evidence

GitHub records the PR as merged on 23 December 2026. The merged PR contains 13 commits and changes 8 files (+638 / -2).

## Scope and interpretation

The work adds a reproducible analysis and robustness layer over the existing model. Monte Carlo frequencies and confidence intervals describe sampling uncertainty; they do not establish real-world match-prediction accuracy.
