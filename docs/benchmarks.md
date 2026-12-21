# Benchmark results

All studies are historical simulations or software checks. They are not independent investment performance, brokerage statements, or real-money results. The software-verification and synthetic stress exhibits are documented in [Engineering verification](engineering.md).

## 1. Configuration screening

![Research screening results](../assets/screening.png)

| Study | Evaluated | Insufficient observations | Economic rejection | Equivalent signals | Eligible for statistical screen | Full hurdles passed |
|---|---:|---:|---:|---:|---:|---:|
| Original | 4,750 | 3,759 | 681 | 225 | 85 | 0 |
| 32 instruments | 4,750 | 2,623 | 1,301 | 775 | 51 | 0 |
| 100 instruments | 4,750 | 1,204 | 2,832 | 620 | 94 | 0 |
| 200 instruments | 4,750 | 941 | 3,324 | 420 | 65 | 0 |

The same 4,750-configuration search size was used in each reported comparison; these figures should not be interpreted as 19,000 unique strategies. Eligibility for the next screen is distinct from satisfying the full statistical and development hurdles. No study produced an independently qualified candidate.

### Preliminary thresholds and candidate sensitivity

| Study | Configurations with preliminary win rate ≥60% | Configurations with preliminary profit factor ≥1.5 | Passing statistical screen |
|---|---:|---:|---:|
| Original | 394 | 610 | 0 |
| 32 instruments | 389 | 379 | 0 |
| 100 instruments | 168 | 217 | 0 |
| 200 instruments | 225 | 305 | 0 |

The thresholds are separate counts and do not imply the same configurations met both. The 85 original statistical candidates were reassessed under each expanded universe:

| Expanded study | Reversed to nonpositive expectancy | Deteriorated | Within five basis points |
|---|---:|---:|---:|
| 32 instruments | 67 | 16 | 2 |
| 100 instruments | 78 | 7 | 0 |
| 200 instruments | 79 | 6 | 0 |

Each comparison accounts for all 85 original candidates. Expanded-market sensitivity is unfavorable evidence, not material to discard. Five-session blocks, neighboring parameters and family-wide multiplicity correction constrained promotion. The reports explicitly concluded that no credible deterministic edge had been established.

## 2. Completed exploratory portfolio study

![Historical simulation fold distributions](../assets/portfolio-folds.png)

- 25 configurations across eight folds; 200 reconciled simulated books.
- Each book started with the same hypothetical $60 equity.
- 143 positive books, 56 negative and one flat.
- 0 configurations reached the $200 simulated equity target; 0 met all financial targets.
- The reported complete-series totals were seven profitable individual configurations, five profitable hybrids, two at the 60% win-rate threshold, six at the 1.5 profit-factor threshold and twelve with 100 or more closed trades.
- The 200 rows record 3,868 total closed trades summed across books. Because strategies and market intervals recur, this is a count across simulated books, not a count of unique market trades.

### All 200 book returns

![Return matrix with all 25 configurations and all eight folds](../assets/portfolio-matrix.png)

The [complete anonymized row-level CSV](../data/portfolio-books.csv) preserves every reported book's starting and ending equity, marked net profit/loss, closed trades, win rate, profit factor, expectancy and drawdown. All book results are included; only the strategy identifiers and precise period labels have been replaced by consistent ordinal aliases. Win rate, expectancy and profit factor are blank for the zero-trade book because the report gave no defined value. The visual rounds derived returns to two decimals; the CSV retains the five-decimal recorded values for the source P&L/equity fields and six-decimal derived return percentage.

| Fold | Positive | Negative | Flat | Minimum return | Median return | Maximum return | Largest drawdown |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1 | 24 | 1 | 0 | -0.08% | 1.27% | 3.98% | 2.23% |
| 2 | 23 | 2 | 0 | -0.29% | 0.32% | 1.18% | 2.24% |
| 3 | 22 | 3 | 0 | -0.53% | 0.93% | 4.63% | 2.63% |
| 4 | 24 | 1 | 0 | -2.43% | 0.83% | 3.14% | 2.62% |
| 5 | 5 | 20 | 0 | -2.15% | -0.31% | 3.65% | 3.66% |
| 6 | 24 | 1 | 0 | -0.96% | 0.29% | 1.06% | 2.53% |
| 7 | 15 | 10 | 0 | -2.02% | 0.14% | 0.68% | 2.50% |
| 8 | 6 | 18 | 1 | -1.48% | -0.36% | 1.61% | 3.36% |

Fold labels have been replaced with ordinal identifiers. Returns were calculated from reported net marked P&L divided by the $60 hypothetical starting equity; medians and drawdowns are rounded to two decimal places. The same configurations recur across folds, so the 200 books are not 200 independent strategy discoveries. The largest drawdown in this study was 3.66%.

## 3. Subsequent portfolio and capital-sensitivity study

![Capital sensitivity and selected later portfolio metrics](../assets/capital-study.png)

The subsequent development summary reported 176/176 completed books across 22 configurations. Nine configurations met a preliminary 60% win-rate threshold; none independently qualified.

Two selected configurations illustrate why win rate alone is insufficient:

| Development configuration | Hypothetical starting equity per fold | Closed trades (aggregate) | Win rate | Profit factor | Summed marked net P&L across folds |
|---|---:|---:|---:|---:|---:|
| A | $500 | 159 | 53.46% | 1.749 | +$58.92 |
| B | $60 | 154 | 65.58% | 1.636 | +$2.20 |

The selected rows are examples from the development summary, not independently verified or directly comparable live accounts. With eight separately initialized folds, configuration A's summed profit corresponds to approximately 1.47% mean fold return and B's to approximately 0.46%. Summed profit across independently funded folds is not the return on a continuously compounded portfolio. No assertion of robust profitability follows from either row.

## 4. Frozen audit and data availability

![Frozen audit and unresolved validation coverage](../assets/validation.png)

At the frozen audit, 128 historical development books across eight folds, four capital levels and four strategy designs were audited, alongside 112 reconciled synthetic stress books. The recorded verdict was **insufficient evidence for all four strategies**. The protected independent studies were not opened; no paper or live execution was performed.

The frozen audit included a selected $60 configuration with 1.462% mean fold return and 53.16% win rate; the other reported baseline example had 65.58% winning campaigns but an average win only 0.86× the average loss. These are development figures, not independent returns.

At the next checkpoint the data-rights requirement remained blocked. No independent or benchmark returns were generated.

| Check | Recorded result |
|---|---:|
| Frozen audit regression tests passing | 712 |
| Data-rights verification regression tests passing | 719 |
| Later regression tests passing | 724 |
| Read-only integration request checks passing | 10/10 |
| Complete minute coverage for sampled validation window A | 9/200 instruments (4.5%) |
| Complete minute coverage for sampled validation window B | 14/200 instruments (7.0%) |

The later integration check succeeded, yet independent validation remained blocked due to insufficient complete data coverage.

## Interpretation and limitations

These exhibits draw on available recorded development reports and later status summaries. Screening and all 200 exploratory book results are transcribed or derived from complete accessible reports; the later portfolio study, frozen audit and integration results are recovered project status summaries. The private implementation and source market data are not included, so readers can inspect the reported evidence and recompute the published summaries, but cannot independently reproduce the actual simulator or full study from this repository alone.

- No independent profitability claim, no live-trading results, and no guaranteed returns.
- Development selection bias, repeated configuration searches and execution modeling limit inference.
- Data completeness can block evaluation even when the provider integration is functional.
- Strategies should not be promoted without qualifying independent evidence.

[Screening CSV](../data/screening.csv) · [Screening threshold and robustness CSV](../data/screening-robustness.csv) · [Fold summary CSV](../data/portfolio-folds.csv) · [All 200 exploratory books CSV](../data/portfolio-books.csv) · [Selected capital-study comparison CSV](../data/capital-study.csv) · [Validation CSV](../data/validation.csv)
