# PIRLS 2021 Türkiye — Bayesian LASSO & Multilevel Analysis

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25590579.svg)](https://doi.org/10.5281/zenodo.25590579) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)

Replication code for:

> **Ozkan, F.** (2026). Bayesian LASSO regression for identifying home and parental predictors of reading achievement: Evidence from PIRLS 2021 Türkiye. *Practical Assessment, Research, & Evaluation*, 31(1), Article 12.

## Contents

- `bayes2_multilevel.qmd` — Quarto analysis script covering data preparation, Bayesian LASSO variable selection, multilevel modeling (`rstanarm`, `glmnet`), diagnostics (`bayesplot`, `bayestestR`), and publication tables/figures.

## Requirements

R with `readxl`, `dplyr`, `tidyr`, `glmnet`, `kableExtra`, `rstanarm`, `broom.mixed`, `ggplot2`, `bayesplot`, and `bayestestR`.

## License

MIT License — see [LICENSE](LICENSE).
