# Results and limitations

[Project overview](README.md) · [Original proposal](docs/RESEARCH_DESIGN.md)

Updated 28 November 2026. The figures below are reported in the central research archive at [snapshot 92009ec](https://github.com/TomorrowCapitalResearch/Centralised-system/blob/92009ecaa7346d35e40c60d9bd4bc13f4fc2445a/hypotheses/strategies/readme.md). They were transcribed, not recomputed. They are related experiments with different markets and policies; they are not a single performance history or a completed full-state sizing ablation.

## Sizing and cross-market tests

| Experiment | Reported result | Interpretation |
| --- | --- | --- |
| Volatility targeting, 310 strategy/period pairs | Mean Sharpe 0.057 to 0.058 | Little average Sharpe improvement in this experiment set |
| Inverse-volatility Donchian sizing | Maximum drawdown about -9% to -4%; Sharpe unchanged | Reduced drawdown without an established additional return edge |
| Regime gates on the non-crypto tests | None passed the stated criterion | Does not establish that every possible state model fails |
| Wick ladder on FX, index, commodity and bond CFDs | All six cells lost in discovery and holdout | The tested crypto rule did not transfer under the stated assumptions |

The non-crypto studies use discovery 2005-2012 and holdout 2013-2020. The source identifies placeholder spreads/costs, mid-quote data and omitted CFD financing. Its study labels should not be read as an independent audit of historical data exposure.

## Historical BTC wick-ladder experiment

The source applies its selected `m=12`, four-hour wick-ladder rule to Bitstamp BTC/USD with assumed Revolut X costs. Those costs are a simulation assumption, not the fees actually charged on historical Bitstamp trades.

| Metric | 2012-2016, described as unused by the earlier edgelab study | January 2017-January 2018, previously seen |
| --- | ---: | ---: |
| Fills | 806 | 59 |
| Mean net return per fill | +151 bp | +73 bp |
| Sign-flipped control mean per fill | +111 bp | -2 bp |
| Win rate | 77% | 85% |
| Worst fill | -13.8% | -5.1% |
| Reported 10-slot-book Sharpe | 4.18 | 3.43 |
| Reported maximum drawdown | -2% | -1% |

All six offset/holding-period cells were reported positive in both periods. However, about three-quarters of the first period's mean profit also appeared in sign-flipped controls. This is consistent with sensitivity to spread capture and bar shape. It does not establish that the same fills would be available on a current exchange, or that the result is caused by the proposed turbulence sizing layer.

The reported Sharpe values are not independently reproducible from this repository alone: the original equity series, full execution ledger and exact annualisation are not included here. Earlier calendar data tested after model development is also not the same thing as a prospective deployment test.

## Current candidates

The author reports preliminary Sharpe estimates above 3 and above 2.5 across backtests and demo-account work. Each estimate still needs to be mapped to its exact strategy version, evaluation type, dates, return frequency and costs before being promoted to a public performance claim. They are not live-money results and must not be conflated with the historical BTC table above.

The proposed full-state policy's incremental benefit remains unestablished by a matched public comparison. A favourable descendant strategy is worth documenting separately; it does not alone identify which component produced the improvement.
