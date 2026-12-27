# Project guide: hernan.causal

`hernan.causal` is a learnr2 tutorial package with one tutorial per
chapter of *Causal Inference: What If* (revised August 19, 2026) by
Miguel A. Hernán and James M. Robins, covering nonparametric
counterfactual identification and causal diagrams (Part I), inverse
probability weighting and marginal structural models, the parametric
g-formula, g-estimation of structural nested models, outcome regression
and propensity scores, instrumental variables, causal survival analysis,
and doubly robust variable selection on the NHEFS cohort (Part II), and
time-varying treatments, treatment-confounder feedback, longitudinal
g-methods, target trial emulation, and causal mediation (Part III).

## Read first: making-tutorials

The rules for every tutorial live in
**[learnr2-tutorials/making-tutorials](https://github.com/learnr2-tutorials/making-tutorials)**
(locally:
[`../making-tutorials/`](https://learnr2-tutorials.github.io/making-tutorials/)):
its
[guide](https://github.com/learnr2-tutorials/making-tutorials/blob/main/guide.md)
and [style
rules](https://github.com/learnr2-tutorials/making-tutorials/blob/main/style.md).
Read them first. They are the default wherever this file is silent.

## The source

**[*Causal Inference: What If*](https://miguelhernan.org/whatifbook)**
(revised August 19, 2026; copyright 2020, 2026; Chapman & Hall/CRC) by
Miguel A. Hernán and James M. Robins.

**License: All rights reserved (“Copyright 2020, 2026 Miguel Hernán and
James Robins. All rights reserved.”).**

**The guide’s *restate* rules apply** (§7, *The source’s license*).
Restate every chapter’s points in our own words and write original R
code and graphics rather than copying prose, code, or figures from the
book. There is no license acknowledgment sentence in Summary: the
Introduction’s first sentence names the chapter and links
`<https://miguelhernan.org/whatifbook>`, and the Summary repeats that
link in the past tense. Every tutorial is checked against the chapter’s
extracted PDF text with
`python3 tools/overlap.py <tutorial.qmd> <chapter.txt>`, which must
report `0 copied run(s) of 8+ words`.

Each chapter’s tutorial:

| \# | Directory | Chapter | Book pages | PDF pages |
|----|----|----|----|----|
| 1 | `definition-of-causal-effect` | Chapter 1: A Definition of Causal Effect | 3-12 | 12-21 |
| 2 | `randomized-experiments` | Chapter 2: Randomized Experiments | 13-26 | 22-35 |
| 3 | `observational-studies` | Chapter 3: Observational Studies | 27-46 | 36-55 |
| 4 | `effect-modification` | Chapter 4: Effect Modification | 47-60 | 56-69 |
| 5 | `interaction` | Chapter 5: Interaction | 61-74 | 70-83 |
| 6 | `graphical-representation` | Chapter 6: Graphical Representation of Causal Effects | 75-90 | 84-99 |
| 7 | `confounding` | Chapter 7: Confounding | 91-108 | 100-117 |
| 8 | `selection-bias` | Chapter 8: Selection Bias | 109-124 | 118-133 |
| 9 | `measurement-bias` | Chapter 9: Measurement Bias and Noncausal Diagrams | 125-136 | 134-145 |
| 10 | `random-variability` | Chapter 10: Random Variability | 137-150 | 146-161 |
| 11 | `why-model` | Chapter 11: Why Model? | 153-162 | 162-171 |
| 12 | `ip-weighting-and-msms` | Chapter 12: IP Weighting and Marginal Structural Models | 163-174 | 172-183 |
| 13 | `standardization-g-formula` | Chapter 13: Standardization and the Parametric G-Formula | 175-186 | 184-195 |
| 14 | `g-estimation-snms` | Chapter 14: G-Estimation of Structural Nested Models | 187-198 | 196-207 |
| 15 | `outcome-regression-pscores` | Chapter 15: Outcome Regression and Propensity Scores | 199-208 | 208-217 |
| 16 | `instrumental-variables` | Chapter 16: Instrumental Variable Estimation | 209-226 | 218-235 |
| 17 | `causal-survival-analysis` | Chapter 17: Causal Survival Analysis | 227-240 | 236-249 |
| 18 | `variable-selection` | Chapter 18: Variable Selection and High-Dimensional Data | 241-252 | 250-263 |
| 19 | `time-varying-treatments` | Chapter 19: Time-Varying Treatments | 255-266 | 264-275 |
| 20 | `treatment-confounder` | Chapter 20: Treatment-Confounder Feedback | 267-276 | 276-285 |
| 21 | `g-methods-time-varying` | Chapter 21: G-Methods for Time-Varying Treatments | 277-304 | 286-313 |
| 22 | `target-trial-emulation` | Chapter 22: Target Trial Emulation | 305-322 | 314-331 |
| 23 | `causal-mediation` | Chapter 23: Causal Mediation | 323-331 | 332-340 |

## What this package sets

- **Package name:** `hernan.causal` takes lead author Miguel A. Hernán’s
  surname and `causal` from *Causal Inference: What If*.
- **Data and computation:** Use CRAN **causaldata** (`greek_data`,
  `nhefs`, `nhefs_complete`, `nhefs_codebook`) together with
  **tidyverse**, **broom**, **geepack**, **MatchIt**, **WeightIt**,
  **AER**, **survival**, **boot**, **marginaleffects**, **patchwork**,
  and **scales**, plus reproducible longitudinal structural simulations
  (`set.seed(1)` given in both prompt and answer chunk) for time-varying
  treatment-confounder feedback, target trial emulation, and causal
  mediation. Keep bootstrap replications around `200` to `500` so every
  tutorial renders in under 15 seconds with no `cache: true`.
- **Help-page exercises:** each of the first two tutorials (Chapters 1
  and 2) has exactly one help-page exercise (`?<dataset_or_function>`);
  Chapters 3 to 23 have none.
- **Voice questions:** every tutorial has three
  (`allow_audio = TRUE, allow_text = FALSE, max_seconds = 45`), usually
  one after each topic’s finished plot and one on a recent knowledge
  drop. The Introduction tells students to open the tutorial in Chrome
  or Edge.

## Departures from the guide

None. Record any departure here: name the rule, say what this package
does instead, and why. Mark a known gap that is not yet fixed *not yet
done*.
