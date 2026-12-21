# TradingBot

**Quantitative trading research with historical simulation, risk controls and evidence-gated validation.**

Developed by Marcus Inglis, TradingBot is a research-stage Python project exploring whether systematic strategies demonstrate a repeatable edge after modeled execution costs, risk constraints and independent evaluation.

## Selected engineering results

| 2.7M+ | 4,750 | 724 |
| :---: | :---: | :---: |
| Minute-level bars processed across an initial 32-instrument dataset | Strategy configurations evaluated per screening study | Passing regression tests in a later recorded run |

![Strategy screening across research universes](assets/screening.svg)

The research expanded from a smaller universe to 32-, 100- and 200-instrument screening studies. Despite promising preliminary candidates, **none cleared the full development hurdles or independent qualification**. The project therefore does not claim a proven trading edge.

## Historical portfolio simulations

![Distribution of simulated returns across eight historical folds](assets/portfolio-folds.svg)

A completed exploratory study reconciled **200 simulated fold books**, representing 25 configurations evaluated across eight separate historical folds. Some books gained while others lost; 143 were positive, 56 negative and one flat. The largest recorded drawdown among those books was 3.66%. No configuration met all financial targets.

A subsequent development study completed 176 of 176 simulated books across 22 configurations; nine reached a 60% win rate threshold, but zero independently qualified. See [benchmark results](docs/benchmarks.md) for context and a selected comparison.

## Research workflow

1. **Ingest and validate** historical minute-level observations; censor missing or quarantined data rather than assume fills.
2. **Screen** strategy configurations using historical folds, economic and statistical checks.
3. **Simulate** portfolio execution, separately initialized cash books, terminal marks and modeled trading frictions.
4. **Stress-test** outcomes across folds and execution assumptions; evaluate return, win rate, profit factor and drawdown.
5. **Require independent validation** before promoting a candidate.

[Methodology and safeguards](docs/methodology.md) · [Benchmark results and limitations](docs/benchmarks.md) · [Aggregate screening data](data/screening.csv) · [Aggregate portfolio data](data/portfolio-folds.csv)

## Development status

A read-only market-data integration subsequently passed 10 out of 10 authorized request checks. However, only 9 of 200 instruments had complete minute coverage for a sampled validation window. Independent validation remained blocked; a successful API request is not evidence that the dataset is complete.

This is a public **research showcase**, not a trading system release or investment recommendation. All financial outcomes shown are historical simulations using hypothetical capital and modeled execution, not live returns. The source implementation, raw market data, configuration details, account information and development history are excluded.
