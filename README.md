# TradingBot

**Quantitative trading research with historical simulation, risk controls, software verification and evidence-gated validation.**

Marcus Inglis led the AI-assisted development of TradingBot, a research-stage Python system investigating whether systematic strategies show a repeatable edge after modeled execution costs, risk constraints and independent evaluation. The public materials document the actual engineering evidence and exploratory research, including unsuccessful experiments.

![Engineering verification and regression growth](assets/engineering.png)

| 2.7M+ | 4,750 | 724 |
| :---: | :---: | :---: |
| Minute-level bars acquired across an initial 32-instrument dataset | Strategy configurations evaluated per screening study | Passing regression tests in the latest recorded run |

[Research exhibit gallery](docs/gallery.md) · [Engineering verification](docs/engineering.md) · [Benchmark results](docs/benchmarks.md) · [Methodology](docs/methodology.md) · [Evidence inventory](docs/evidence-inventory.md)

## Strategy research

![Strategy screening and robustness across four research studies](assets/screening.png)

Four runs evaluated a search space of 4,750 configurations across the original, 32-, 100- and 200-instrument studies. Hundreds reached preliminary win-rate and profit-factor thresholds, but none survived the full development hurdles. Repeating the screen on expanded universes weakened or reversed many initially promising candidates, an important negative result.

## Historical portfolio simulations

![The 200-book historical portfolio study, all eight folds](assets/portfolio-folds.png)

A completed exploratory study reconciled 200 simulated books across 25 configurations and eight historical folds. **All 200 books** are represented in the [return matrix](docs/gallery.md#complete-200-book-return-matrix) and [anonymized results CSV](data/portfolio-books.csv), including 56 negative books and one flat book. The largest observed drawdown was 3.66%. No configuration met the full financial targets.

A subsequent development study reconciled 176 of 176 books across 22 configurations, with nine reaching a preliminary 60% win-rate threshold. The [capital-sensitivity comparison](docs/gallery.md#capital-sensitivity-and-later-portfolio-research) explains why higher win rate and larger simulated profit are not by themselves evidence of a repeatable edge.

## Engineering and risk controls

- The M1 completion record reports 35/35 accepted local simulation criteria and 137 passing tests, following an initially unsuccessful independent review.
- The M2 record reports 324 passing tests, 57/60 accepted criteria, one justified deferral and two historical-data blockers. Independent project reviewers challenged quantitative and financial accounting behavior, with documented corrections.
- The controlled 100-instrument workload processed 33,200 feature observations and 3,503 replay events in 23.00 seconds. Its [timing exhibit](docs/gallery.md#measured-simulator-performance) includes the observed replay slowdown after correction.
- Synthetic stress experiments tested favorable, gap and missing-liquidity scenarios, and explicitly retained losing outcomes.

[Engineering verification with recorded acceptance and benchmark tables](docs/engineering.md) · [Synthetic stress exhibit](docs/gallery.md#synthetic-stress-risk-changes-the-outcome)

## Validation outcome

![Frozen audit and independent validation blockers](assets/validation.png)

The frozen evaluation audited 128 development books and reconciled 112 synthetic stress books. All four strategy candidates received an insufficient-evidence verdict. A later read-only integration passed 10/10 authorized request checks, but only 9/200 and 14/200 instruments had complete minute coverage in the two sampled validation windows. Independent validation remained blocked.

## Research workflow

1. Ingest and validate historical observations, preserving availability and quarantining invalid data.
2. Screen strategy configurations using historical folds, economic checks and statistical controls.
3. Simulate portfolio execution with separately initialized cash books, fees, modeled trading frictions and terminal marks.
4. Assess market and synthetic sensitivity, accounting consistency, return, win rate, profit factor and drawdown.
5. Require independent validation before any candidate is promoted.

This is a **public research showcase, not a trading system release or investment recommendation**. All financial outcomes shown use hypothetical capital; historical development and synthetic studies are identified separately. No live trading or independently established profitability is claimed.

The materials were reconstructed from recorded research results, not a newly executed test run. No private implementation, strategy parameters, licensed price data, raw terminal logs or credentials are distributed. See the [evidence inventory](docs/evidence-inventory.md) for coverage and provenance.
