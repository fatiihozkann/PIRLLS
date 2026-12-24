# PIRLS 2021 Türkiye — Bayesian LASSO & Multilevel Analysis

Replication code for:

> **Ozkan, F.** (2026). Bayesian LASSO regression for identifying home and parental predictors of reading achievement: Evidence from PIRLS 2021 Türkiye. *Practical Assessment, Research, & Evaluation*, 31(1), Article 12.

## Contents

- `bayes2_multilevel.qmd` — Quarto analysis script covering data preparation, Bayesian LASSO variable selection, multilevel modeling (`rstanarm`, `glmnet`), diagnostics (`bayesplot`, `bayestestR`), and publication tables/figures.

## Requirements

R with `readxl`, `dplyr`, `tidyr`, `glmnet`, `kableExtra`, `rstanarm`, `broom.mixed`, `ggplot2`, `bayesplot`, and `bayestestR`.

## License

MIT License — see [LICENSE](LICENSE).
