# MAPK dynamics lab

When the simulation included the correct answer among its candidate models, the variance-guided rule had the lowest final curve error in [**19 of 20 runs**](results/trials.csv). When the answer lay between candidates, it had the lowest error in [**four of six repeats**](results/stress_trials.csv) at one setting.

[Compare the results](#example-results) · [Read the report](results/report.md) · [Run the model](#quick-start)

## Why this project

Several versions of a model can fit the same short time course. Can choosing the next simulated observation where those versions disagree help predict the full curve? The benchmark compares that rule with a fixed schedule and a random schedule.

MAPK stands for mitogen-activated protein kinase. The [published model](https://pubmed.ncbi.nlm.nih.gov/10712587/) describes three linked layers of a signaling pathway. The [model snapshot](docs/provenance-and-tools.md) supplies the equations. This project supplies the simulated data and comparison of selection rules.

[Model background](docs/biology-and-concepts.md) · [Project context](docs/project-context.md) · [Portfolio guide](https://github.com/TheThunda01/TheThunda01/blob/main/PROJECT_GUIDE.md)

The results describe the stated simulation settings. No measurements from living cells enter the comparison.

Figure 1 separates the information used to choose observations from the information reserved for evaluation. This separation keeps hidden answers out of the selection policy.

![Virtual measurement-loop diagram separating hidden simulated truth, revealed observations, allowed model predictions, posterior updating, selection and evaluation](docs/figures/virtual-loop.svg)

**Figure 1. Data access in the virtual measurement loop.** This is a software schematic, not laboratory automation. It follows [the implemented experiment](mapk_lab/experiment.py); the [methods table](docs/methods.md#finite-hypotheses-and-virtual-observations) gives the corresponding inputs and limits. The [figure builder](tools/build_documentation_figures.py) writes only documentation assets.

## What it does

- Verifies an offline BioModels snapshot released under CC0, an upstream public-domain dedication, and translates its eight species and ten reaction rates.
- Checks conserved totals, nonnegative trajectories, source MathML rates, tighter solver tolerances, and a separately written five-state formulation.
- Provides an optional COPASI import and baseline cross-engine comparison, with a native model, aligned species tables and explicit numerical acceptance checks.
- Compares three policies across 20 matched-model seeds, with 49 parameter hypotheses, 72 available observations and a 12-observation budget.
- Adds six off-grid noise repeats to expose the limits of a finite hypothesis set.
- Exports observations, selections, full posterior weights (updated probabilities over the allowed hypotheses), prediction tables and metrics, then independently replays the likelihood and acquisition calculations.

## Quick start

Use Python 3.11 or later, from the repository root:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python scripts/run_benchmark.py --out .reproduction
python scripts/verify_results.py --results-dir .reproduction
python scripts/compare_results.py results .reproduction
python -m unittest discover -s tests -v
```

The Markdown report is written as UTF-8, including on systems with a different default text encoding.

The benchmark runs offline after installation.
Use `--seeds 2 --grid-size 3` for a smaller exploration. Those flags change the
experiment, so that run should not match the committed reference tables.

## Example results

After 12 observations, each run receives a root-mean-square error (RMSE) score. A lower score means the predicted curve was closer to the simulated curve before noise was added. The [evaluation](docs/methods.md#evaluation-and-stress-case) includes times used for selection as well as a later interval.

**Table 1. Mean final curve error at 12 observations.**

| Selection rule | Matched grid, full curve | Matched grid, late times | Off-grid, full curve | Off-grid, late times |
| --- | ---: | ---: | ---: | ---: |
| Variance guided | 0.002679 | 0.002009 | 0.010007 | 0.010389 |
| Fixed schedule | 0.010577 | 0.008488 | 0.012516 | 0.013014 |
| Random schedule | 0.012998 | 0.010517 | 0.020693 | 0.022097 |

Each entry averages the errors at budget 12 across [20 matched-grid runs](results/summary.csv) or [six off-grid repeats](results/stress_summary.csv). The full curve uses both readouts at 81 times. The late interval uses only the eight times from 3650 through 4000, after the last time any rule could select.

### When did the fixed schedule do better?

The variance-guided rule had the lowest mean error in all four columns. The winning rule for an individual run depended on which times were scored.

| Simulation | Seeds where the fixed rule won on the full curve | Seeds where it won at late times |
| --- | --- | --- |
| [Matched grid](results/trials.csv) | 16 | 7, 16, 18 |
| [Off-grid](results/stress_trials.csv) | 1, 2 | 1, 2, 5 |

To check these rows, select `budget = 12` and compare the three unrounded values within each `seed` for `prediction_rmse` and `late_window_rmse` separately. The variance-guided rule won every other comparison. There were no ties. The six off-grid repeats share one hidden setting between candidate values. Differences between the two simulations also reflect the choice of generating settings.

![Baseline trajectory and mean policy errors on the full and late time windows](results/dynamics_and_design.png)

**Figure 2. Simulated dynamics and the matched-model policy comparison.** Sources: [baseline trajectory](results/baseline_trajectory.csv) and [trial summaries](results/summary.csv). Error bars are descriptive standard errors across computational seeds, not independent biological replicates. The [full report](results/report.md) defines the evaluation scope.

Both outputs are fractions of their kinase-layer totals. All policies share the
same first two observations and, within a seed, the same candidate-indexed noise.
At budget zero, every hypothesis has equal weight.
See the [paired-seed plot](results/paired_final_rmse.png) and [full trials](results/trials.csv).

The [archived COPASI comparison](docs/copasi-comparison.md) checks a different question. For the same baseline model, the [largest absolute difference](examples/copasi-comparison/verification.json) across 648 concentration pairs was about 0.00005 nM, below the specified 0.002 nM limit. This checks numerical agreement between two solvers. Both use the same model.

In the off-grid check, the variance-guided rule had mean final RMSE 0.010007 and
entropy 0.820690 nats. Entropy measures how dispersed the weights are; nats use
natural logarithms. The generating point lies between allowed points but inside
both parameter ranges, so this check tests finite-grid resolution, not
out-of-range extrapolation.

Concentrated weights cannot add an excluded generating point to the hypothesis grid.
These examples support a bounded simulation comparison, not a general claim
that this rule is best.

Figure 3 compares final prediction error with posterior entropy for the variance-guided policy. Entropy describes how concentrated the hypothesis weights are; prediction error describes how close their averaged prediction is to the hidden simulated curve.

![Scatter plot of final curve error against posterior entropy for twenty grid-matched experiments and six noise repeats at one off-grid point](docs/figures/entropy-and-error.svg)

**Figure 3. Concentrated weights and accurate predictions are different summaries.** Sources: budget-12 rows from [matched-model trials](results/trials.csv) and [off-grid trials](results/stress_trials.csv), with exact input hashes in the [figure manifest](docs/figures/figure-manifest.json). Each point is a computational run. The groups use different generating settings, so their contrast does not isolate a causal effect of grid mismatch. No fitted trend or significance test is shown.

## Practical use and limitations

Use this project to test virtual observation-selection logic and audit a small
ordinary differential equation (ODE) translation. ODEs describe how modeled
quantities change over time.

The selection rule scores posterior-weighted variance of the latent (noiseless)
predicted mean, **not exact expected information gain**. The analysis assumes
normally distributed (Gaussian) noise, constant totals and a uniform grid prior.
Only two parameters vary; the others remain fixed.

The compact model omits explicit kinase–substrate complexes.
[Blüthgen et al. (2006)](https://pubmed.ncbi.nlm.nih.gov/16478465/) showed that
sequestration (binding into complexes) can alter the ultrasensitivity (a steep response to input) and oscillations (repeated temporal changes) predicted by this
model class. A numerically stable simulation is not experimental validation.
Read the [worked use case and checks](docs/practical-use.md) before adapting it.

## Documentation

The [21 October 2026 review](docs/review-2026-10-21.md) records the checks completed on that date.

- [Project context](docs/project-context.md) — background, rationale and main themes
- [Biology and concepts](docs/biology-and-concepts.md) — the cascade, feedback and identifiability
- [Methods](docs/methods.md) — equations, design, metrics and numerical checks
- [Practical use](docs/practical-use.md) — inputs, outputs, failures and a worked example
- [Literature review](docs/literature-review.md), [search log](docs/search-log.json) and [references](docs/references.md)
- [Provenance and related tools](docs/provenance-and-tools.md) — exact source, license and reuse boundaries

Definitions and interpretation: [glossary](docs/glossary.md), [assumptions](docs/assumptions.md), [reference audit](docs/reference-audit.json) and [dated review](docs/review-2026-10-20.md).

## Development and reuse

`mapk_lab/model.py` implements the model-specific translation;
`mapk_lab/experiment.py` separates acquisition from hidden-truth evaluation.
The verifier independently computes posterior likelihoods and metrics from CSVs.
Continuous integration (CI) runs tests, reruns the full experiment and compares every CSV numerically.

Original code is [MIT licensed](LICENSE). The encoded model remains
[CC0 with upstream attribution](DATA_LICENSE.md). Please include model and method citations when using
the scientific ideas, and disclose changes to the hypothesis grid, noise or budget.

Rebuild Figures 1 and 3 with `python tools/build_documentation_figures.py`. The builder reads committed CSV files and writes `docs/figures/`; it does not rerun the model or replace analysis outputs.
