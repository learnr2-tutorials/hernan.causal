
<!-- README.md is generated from README.Rmd. Edit ONLY this file if you need to make a change in README.md. But, after you edit it, you run `rmarkdown::render("README.Rmd")` in order to create the new README.md, which is the thing which is actually used. -->

# Causal Inference: What If Tutorials

<!-- badges: start -->

[![R build
status](https://github.com/learnr2-tutorials/hernan.causal/workflows/R-CMD-check/badge.svg)](https://github.com/learnr2-tutorials/hernan.causal/actions)
<!-- badges: end -->

Package website: <https://learnr2-tutorials.github.io/hernan.causal/>

## About this package

**hernan.causal** is a collection of tutorials, one per chapter,
accompanying [*Causal Inference: What
If*](https://miguelhernan.org/whatifbook) by Miguel A. Hernán and James
M. Robins. Students work through counterfactual identification without
models (Part I), parametric estimation via inverse probability
weighting, standardization, g-estimation, propensity scores,
instrumental variables, causal survival analysis, and doubly robust
variable selection on the NHEFS cohort (Part II), and time-varying
treatments, treatment-confounder feedback, longitudinal g-methods,
target trial emulation, and causal mediation (Part III) in R, using AI
to build an analysis in their own Quarto document. Built with
**[learnr2](https://github.com/PPBDS/learnr2)**.

## Installation

``` r
remotes::install_github("learnr2-tutorials/hernan.causal", dependencies = TRUE)
```

## Suggested paths

- **Full causal inference sequence:** Tutorials 1 through 23 in order
  across Part I (nonparametric identification), Part II (parametric
  estimation with time-fixed treatments), and Part III (time-varying
  treatments, target trial emulation, and mediation).
- **Introductory causal inference without models (Part I):** Tutorials 1
  through 10 covering counterfactuals, randomized experiments,
  exchangeability and positivity, effect modification,
  sufficient-component interaction, causal DAGs, confounding, selection
  bias, measurement error, and random variability.
- **Applied observational causal inference (Parts I and II):** Tutorials
  1 through 3, 6 through 8, and 11 through 17 for courses focused on
  DAGs, IP weighting, marginal structural models, the parametric
  g-formula, g-estimation, propensity scores, instrumental variables,
  and survival analysis on **causaldata**’s NHEFS cohort.
- **Longitudinal causal inference and target trials (Part III):**
  Tutorials 1 through 3, 12, 13, and 19 through 23 for epidemiologists
  and clinical researchers studying treatment-confounder feedback,
  time-varying g-methods, clone-censor-weight target trial emulation,
  and interventional mediation.

## Tutorials

    learnr2::run_tutorial(name = "definition-of-causal-effect",
                         package = "hernan.causal")

- *A Definition of Causal Effect* (“definition-of-causal-effect”).
  Chapter 1.
- *Randomized Experiments* (“randomized-experiments”). Chapter 2.
- *Observational Studies* (“observational-studies”). Chapter 3.
- *Effect Modification* (“effect-modification”). Chapter 4.
- *Interaction* (“interaction”). Chapter 5.
- *Graphical Representation of Causal Effects*
  (“graphical-representation”). Chapter 6.
- *Confounding* (“confounding”). Chapter 7.
- *Selection Bias* (“selection-bias”). Chapter 8.
- *Measurement Bias and Noncausal Diagrams* (“measurement-bias”).
  Chapter 9.
- *Random Variability* (“random-variability”). Chapter 10.
- *Why Model?* (“why-model”). Chapter 11.
- *IP Weighting and Marginal Structural Models*
  (“ip-weighting-and-msms”). Chapter 12.
- *Standardization and the Parametric G-Formula*
  (“standardization-g-formula”). Chapter 13.
- *G-Estimation of Structural Nested Models* (“g-estimation-snms”).
  Chapter 14.
- *Outcome Regression and Propensity Scores*
  (“outcome-regression-pscores”). Chapter 15.
- *Instrumental Variable Estimation* (“instrumental-variables”). Chapter
  16.
- *Causal Survival Analysis* (“causal-survival-analysis”). Chapter 17.
- *Variable Selection and High-Dimensional Data* (“variable-selection”).
  Chapter 18.
- *Time-Varying Treatments* (“time-varying-treatments”). Chapter 19.
- *Treatment-Confounder Feedback* (“treatment-confounder”). Chapter 20.
- *G-Methods for Time-Varying Treatments* (“g-methods-time-varying”).
  Chapter 21.
- *Target Trial Emulation* (“target-trial-emulation”). Chapter 22.
- *Causal Mediation* (“causal-mediation”). Chapter 23.
