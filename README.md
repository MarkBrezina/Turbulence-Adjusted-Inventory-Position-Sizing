# Turbulence-adjusted inventory and position sizing

**Can a market-state model improve dip-buying inventory control beyond ordinary volatility targeting?**

Mark Brezina · Updated 28 November 2026

This project began as a research design for separating entry logic, state estimation, sizing and execution. Related historical experiments have since been recorded in the [central research archive](https://github.com/TomorrowCapitalResearch/Centralised-system). The current candidate strategies are in backtest and demo evaluation; live-money deployment is planned.

## Start here

- [Results and limitations](RESULTS.md): reported historical tests, with their periods and controls.
- [Original research design](docs/RESEARCH_DESIGN.md): the proposed model and validation plan, retained as a historical document.
- [Professional portfolio](https://github.com/MarkBrezina/MarkBrezina): CVs and other projects.

## What has been learned

Related research reports that volatility targeting did not materially improve average Sharpe across 310 strategy/period pairs, while inverse-volatility sizing reduced a Donchian drawdown from approximately 9% to 4% with unchanged Sharpe. A wick ladder produced positive historical early-BTC results but lost across all six tested configurations on the stated non-crypto tests.

These outcomes support treating the entry edge, sizing contribution and fill model as separate questions. They do **not** complete the proposed matched comparison of the full state-conditioned sizing layer against its volatility-only baseline.

## Evidence status

| Part | Current public evidence |
| --- | --- |
| Full state-conditioned sizing design | Written proposal |
| Related historical strategy tests | Result tables in the central archive; not independently reproduced here |
| Current candidate backtests and demo account | Reported by the author; dated run exports and reconciled equity series are not included |
| Live-money record for these candidates | Not yet available |

No current strategy Sharpe is asserted here without its evaluation period, cost basis and strategy identity. The positive early-BTC backtest in the results record is a different historical experiment.

## Next matched comparison

Freeze one base signal and compare constant size, volatility targeting and the additional state-conditioned sizing policy under the same data, risk budget and execution assumptions. Publish the run configuration, data fingerprints, frozen selection date, net equity and diagnostics for exposure, turnover, time underwater and adverse selection.

A period that has already influenced the research is no longer an untouched holdout. The original proposal's planned split is retained as history, not a claim that those years remain unused.
