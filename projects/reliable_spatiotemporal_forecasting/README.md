# Reliable Spatiotemporal Forecasting

## Project Title

Reliable Spatiotemporal Forecasting under Dynamic Distribution Shift:
Calibration, Uncertainty Quantification and Risk-Aware Decision-Making

## Objective

Build a reproducible prototype for spatiotemporal forecasting reliability
under dynamic distribution shift, combining baseline forecasting,
uncertainty quantification, conformal calibration, shift stress testing,
and risk-aware decision evaluation.

## Research Positioning

This project starts from reliable spatiotemporal forecasting under dynamic
distribution shift.

The immediate goal is not to solve continual learning directly. The current
focus is to build the reliability foundation needed before that question is
well-posed: understanding how forecasting models behave when graph structure,
sensor observations, environmental conditions, and temporal regimes change.

The longer-term direction is Continual Structured Representation Learning:
studying how a learning system can keep reorganizing its internal
representations as new data and tasks arrive, while preserving useful old
knowledge and separating stable world structure from context-specific
accidental features.

Reliable forecasting is the first testbed in this path. It gives concrete ways
to study drift, uncertainty, calibration, graph validity, monitoring, and
representation stability before moving toward continual representation
learning.

This project will remain focused on reliable spatiotemporal forecasting. The
continual representation learning direction is a long-term extension, not a
replacement for the current project.

## Current Phase

Research-protocol initialization.

No prior prototype code has been migrated.

No experimental results are claimed.

## Core Modules

1. Forecasting baseline: DCRNN or STGCN with traffic / PM2.5-style data and MAE / RMSE tables.
2. Uncertainty quantification: MC Dropout, Deep Ensemble or Quantile Regression, coverage, interval width, and CRPS where feasible.
3. Conformal calibration: split conformal wrapper, multi-step coverage, coverage degradation under shift, and change-point experiment.
4. Dynamic distribution shift: synthetic change point, temporal shift, missingness, noise, and spike corruption.
5. Risk-aware decision evaluation: Top-K allocation regret, selective risk, abstention or review-rate option, and decision-cost comparison.
6. Technical reporting: paper notes, experiment tables, reliability figures, a 6-8 page technical report, and a 1-page public project summary.

## Direction Path

```text
Reliable spatiotemporal forecasting
-> drift and robustness evaluation
-> uncertainty calibration and monitoring
-> graph / mechanism validity
-> representation stability under shift
-> continual structured representation learning
```

* Reliable spatiotemporal forecasting: learns prediction models on structured
  dynamic systems such as traffic, air quality, and environmental signals.
* Drift and robustness evaluation: studies how the model behaves when the data
  distribution, sensors, missingness, or noise changes.
* Uncertainty calibration and monitoring: turns model confidence into
  measurable reliability signals.
* Graph / mechanism validity: checks whether the assumed graph or propagation
  structure reflects stable relations rather than accidental correlations.
* Representation stability under shift: studies whether internal
  representations preserve meaningful structure when environments change.
* Continual structured representation learning: asks how models can update
  their world representation over time without overwriting old knowledge or
  accumulating unstable correlations.

## Trustworthiness Focus

Trustworthiness in this project is not treated as a separate label attached
after training. It is studied through concrete failure modes:

* when the model becomes overconfident;
* when calibration breaks under shift;
* when graph assumptions stop matching the environment;
* when prediction quality is uneven across time, nodes, or regimes;
* when the model cannot distinguish stable structure from temporary
  correlation.

This keeps reliable forecasting connected to the broader question of
structured representation learning without replacing the current project
scope.

## Starting Plan

Near-term work should focus on making the current forecasting project reliable
and inspectable before expanding its scope.

Initial steps:

1. Establish a clean forecasting baseline.
2. Define controlled perturbations for missing observations, sensor noise,
   temporal regime shift, graph perturbation, and distribution drift.
3. Track prediction error together with uncertainty and calibration.
4. Add monitoring metrics for drift and failure modes.
5. Inspect whether learned or assumed graph structure remains meaningful under
   shift.
6. Begin recording representation-level diagnostics only after the forecasting
   and reliability pipeline is stable.

Do not start with a broad continual-learning system. Start with a reliable
forecasting pipeline whose failure modes can be measured clearly.

## Documentation

* `reports/project-charter.md`
* `reports/prior-prototype-reassessment.md`
* `reports/model-relearning-plan.md`
* `reports/innovation-and-critique-map.md`
* `reports/experiment-protocol.md`
* `reports/8-week-execution-plan.md`
* `reports/planned-code-structure.md`
* `templates/experiment-record-template.md`
