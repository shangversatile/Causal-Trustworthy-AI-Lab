# Reliable Spatiotemporal Forecasting

## Project Title

Reliable Spatiotemporal Forecasting under Dynamic Distribution Shift:
Calibration, Uncertainty Quantification and Risk-Aware Decision-Making

## Objective

Build a reproducible prototype for spatiotemporal forecasting reliability
under dynamic distribution shift, combining baseline forecasting,
uncertainty quantification, conformal calibration, shift stress testing,
and risk-aware decision evaluation.

## Current Scope and Longer-Term Direction

The current focus is reliable spatiotemporal forecasting in changing and
imperfect environments. The project should first establish a clean,
reproducible forecasting pipeline and make failure modes measurable: missing
observations, sensor noise, temporal and regime shift, graph perturbations or
invalid graph assumptions, long-horizon degradation, and node-wise or time-wise
reliability differences.

The longer-term research direction is Continual Structured Representation
Learning. The later question is how models revise internal representations as
environments and experience change, retain previously useful structure, and
separate stable cross-environment structure from temporary or context-specific
correlations.

This forecasting project is the experimental entry point for that direction,
not a replacement for it:

```text
forecasting baselines
-> measurable failure modes
-> drift and robustness evaluation
-> uncertainty and calibration
-> model monitoring
-> graph validity
-> representation stability under shift
-> later continual structured representation learning
```

A useful starting sequence is to audit and stabilize the data and forecasting
pipeline, establish clean-setting baselines and reproducible evaluation, define
controlled missingness, noise, temporal-shift, and graph-perturbation tests,
add uncertainty, calibration, and failure-localization metrics, introduce
monitoring and graph-validity checks, and study representation stability only
after the forecasting reliability loop is working.

The project should not jump directly to a broad continual-learning system.
Representation-level analysis and continual-learning extensions are later
stages, after the forecasting pipeline, evaluation protocol, and reliability
diagnostics are stable.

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

## Documentation

* `reports/project-charter.md`
* `reports/prior-prototype-reassessment.md`
* `reports/model-relearning-plan.md`
* `reports/innovation-and-critique-map.md`
* `reports/experiment-protocol.md`
* `reports/8-week-execution-plan.md`
* `reports/planned-code-structure.md`
* `templates/experiment-record-template.md`
