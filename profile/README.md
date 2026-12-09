<div align="center">

# lvlath

### **Prometheus’ Gift - the Stolen Fire of the Gods, No Longer Concealed.**

**Mathematical ideas. Inspectable algorithms. Reproducible computation.**

[Go library](https://github.com/lvlath/go) · [API reference](https://pkg.go.dev/github.com/lvlath/go) · [Documentation](https://github.com/lvlath/go/tree/main/docs) · [Applied examples](https://github.com/lvlath/go/blob/main/examples/README.md)

</div>

---

## What we build

lvlath is an independent algorithm-engineering project at the intersection of mathematics, computer science and software engineering. Its purpose is to make rigorous computational methods usable as composable software - without concealing the assumptions that give a result its meaning.

A shortest path is more than its distance: it depends on topology, costs and an admissible path. A forecast score is more than its average: it depends on the target, availability and comparison cohort. A simulated distribution is more than a set of random numbers: it depends on the model, random streams and reduction policy.

**The mathematics belongs in the contract, not in hidden implementation details.**

> Same admitted input. Same policy. Same observable result within the documented reproducibility contract.

## The first forge: Go

[![Go Reference](https://pkg.go.dev/badge/github.com/lvlath/go.svg)](https://pkg.go.dev/github.com/lvlath/go)
[![CI](https://github.com/lvlath/go/actions/workflows/go.yml/badge.svg?branch=main)](https://github.com/lvlath/go/actions/workflows/go.yml)
[![License: AGPL-3.0-only](https://img.shields.io/badge/License-AGPL--3.0--only-blue.svg)](https://github.com/lvlath/go/blob/main/LICENSE)

[lvlath/go](https://github.com/lvlath/go) is the first maintained implementation: one pure-Go module, no external runtime dependencies, **55 algorithm packages in nine domain directories**. It brings together discrete optimization, numerical methods, temporal analysis and statistical modeling without requiring a general-purpose framework.

| Domain | Packages | What it solves |
| --- | --- | --- |
| [Graph (10)](https://github.com/lvlath/go/blob/main/graph/README.md) | `core`, `builder`, `gridgraph`, `bfs`, `dfs`, `dijkstra`, `mst`, `flow`, `match`, `tsp` | Reachability, routing, network design, capacity, matching and tours. |
| [Numeric (2)](https://github.com/lvlath/go/blob/main/numeric/README.md) | `matrix`, `stats` | Dense algebra, graph representations, factorization, solves, SVD and stable statistics. |
| [Time series (9)](https://github.com/lvlath/go/blob/main/timeseries/README.md) | `series`, `acf`, `pacf`, `paa`, `sax`, `dtw`, `tfsax`, `pivots`, `cusum` | Temporal grids, dependence, compression, pattern retrieval, alignment and confirmed events. |
| [Machine learning (4)](https://github.com/lvlath/go/blob/main/ml/README.md) | `ols`, `ridge`, `pca`, `lstm` | Fitted linear models, regularization, projection and recurrent inference. |
| [Stochastic (5)](https://github.com/lvlath/go/blob/main/stochastic/README.md) | `rng`, `bootstrap`, `montecarlo`, `gbm`, `jumpdiffusion` | Reproducible sampling, dependent-data resampling, path simulation and scenario distributions. |
| [Econometrics (3)](https://github.com/lvlath/go/blob/main/econometrics/README.md) | `hmm`, `arima`, `gjrgarch` | Hidden regimes, conditional forecasting and asymmetric return variance. |
| [Indicators (10)](https://github.com/lvlath/go/blob/main/indicators/README.md) | `ema`, `rsi`, `macd`, `atr`, `bbands`, `keltner`, `donchian`, `mfi`, `obv`, `ad` | Causal smoothing, momentum, volatility, ranges and candle-volume features. |
| [Market (7)](https://github.com/lvlath/go/blob/main/market/README.md) | `vwap`, `cvd`, `volumeprofile`, `sessionlevels`, `candleshape`, `fvg`, `doubleturn` | Execution measurements, anchored levels, finalized-bar geometry and structural confirmation. |
| [Evaluation (5)](https://github.com/lvlath/go/blob/main/evaluation/README.md) | `drawdown`, `sharpe`, `sortino`, `profitfactor`, `pairedloss` | Sampled equity risk, risk-adjusted returns, realized cycles and matched forecast quality. |

The family directories organize responsibility, not compulsory import layers. Import only the packages a problem needs, using the paths at the selected module version. See the [complete package index](https://github.com/lvlath/go/blob/main/docs/README.md) and [package layout](https://github.com/lvlath/go/blob/main/docs/PACKAGE_LAYOUT.md).

## From mathematical kernels to applied systems

lvlath is intended for applications that need more than a textbook implementation. Its examples connect several algorithms with explicit data boundaries and independent checks. The following are runnable, engineered demonstrations, not claims about deployed applications or observed commercial outcomes.

| Applied problem | Example | Evidence |
| --- | --- | --- |
| Infrastructure routing and capacity | [Infrastructure resilience](https://github.com/lvlath/go/blob/main/examples/infrastructure_resilience.go) | Hop and weighted routes, dense topology representation, max-flow/min-cut. |
| Network design and inspection | [Steiner networks](https://github.com/lvlath/go/blob/main/examples/mst_steiner_networks.go) | Required-terminal network, original-edge witnesses, installed cost versus travel distance. |
| Signal and pattern retrieval | [Telemetry pattern retrieval](https://github.com/lvlath/go/blob/main/examples/telemetry_pattern_retrieval.go) | Fractional representation, exact alignment and research ranking audit. |
| Model fitting and hidden states | [Calibration and regimes](https://github.com/lvlath/go/blob/main/examples/calibration_and_regimes.go) | Scaling, regularized models, projection and independent regime inference. |
| Stochastic scenario generation | [Stress ensemble](https://github.com/lvlath/go/blob/main/examples/stochastic_stress_ensemble.go) | Logical RNG identities, GBM/Merton paths and ordered sampling results. |
| Causal market structure | [Structure surveillance](https://github.com/lvlath/go/blob/main/examples/market_structure_surveillance.go) | Confirmed extrema, gap geometry, neckline events and volatility context. |
| Model quality and realized risk | [Forecast quality](https://github.com/lvlath/go/blob/main/examples/forecast_quality_monitor.go) · [Portfolio risk](https://github.com/lvlath/go/blob/main/examples/portfolio_risk_audit.go) | Matched matured errors, coverage, monitored loss and separately measured realized outcomes. |

[All runnable workflows](https://github.com/lvlath/go/blob/main/examples/README.md) · [How packages compose](https://github.com/lvlath/go/blob/main/docs/PACKAGE_COMPOSITION.md)

## The laws of the forge

1. **Executable assumptions.** Define the admitted domain, dimensionality, information set, units and numerical policy. Validation is part of the algorithm contract.
2. **Observable determinism.** Specify ordering, tie-breaking and random-stream identity where observable; state the actual scope of reproducibility.
3. **Inspectable results.** Publish the witnesses, masks, states or diagnostics that the problem requires. Distinguish an optimum, approximation, heuristic and interrupted result.
4. **Numerical and causal integrity.** Preserve representability, rounding, readiness, provenance, confirmation time and actual availability. Missing, undefined and valid zero are distinct states.
5. **Errors and ownership are API behavior.** Keep error identity, cancellation, result ownership, resource limits and continuation semantics explicit. Do not silently substitute a different mathematical contract.
6. **Correctness is evidenced; performance is measured.** Independent oracles, invariants, adversarial cases, deterministic fixtures and workload-specific benchmarks support claims. A green test suite is not a universal proof.
7. **One coherent specification.** Source, package GoDoc, guides, tests, benchmarks and examples must describe the same behavior at the same revision.

The [Universal Engineering Standard](https://github.com/lvlath/go/blob/main/docs/lvlath_UES.md) and [contribution guide](https://github.com/lvlath/go/blob/main/CONTRIBUTING.md) set the expectations. Verification is performed against the selected implementation and its declared scope.

## Scope and direction

The library supplies mathematical kernels and inspectable evidence, not an end-to-end trading, forecasting or deployment platform. LSTM is a frozen forward-inference implementation, not a training framework. TFSAX is a research audit, not an admitted trend encoder. A detected event is not a trading instruction, and forecast improvement is not proof of profitability. New algorithms and future language implementations should meet the same standards before being presented as maintained capabilities.

## Enter the project

[Read the tutorial](https://github.com/lvlath/go/blob/main/docs/TUTORIAL.md) · [Diagnose a result](https://github.com/lvlath/go/blob/main/docs/FAQ_%26_TIPS.md) · [Engineering instructions](https://github.com/lvlath/go/blob/main/AGENTS.md) · [Issues and proposals](https://github.com/lvlath/go/issues) · [Community standards](https://github.com/lvlath/.github/blob/main/CODE_OF_CONDUCT.md)

Founded and maintained by [Kyrylo Malovychko](https://github.com/katalvlaran). The maintained Go library is distributed under [AGPL-3.0-only](https://github.com/lvlath/go/blob/main/LICENSE); individual repositories and third-party notices retain their own applicable terms.

---

<div align="center">

**The fire is powerful. The contract makes it usable.**

</div>
