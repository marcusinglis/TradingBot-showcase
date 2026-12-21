# Benchmark results

All studies are historical simulations or software checks. They are not independent investment performance, brokerage statements, or real-money results.

## 1. Configuration screening

![Research screening results](../assets/screening.svg)

| Study | Evaluated | Insufficient observations | Economic rejection | Equivalent signals | Eligible for statistical screen | Full hurdles passed |
|---|---:|---:|---:|---:|---:|---:|
| Original | 4,750 | 3,759 | 681 | 225 | 85 | 0 |
| 32 instruments | 4,750 | 2,623 | 1,301 | 775 | 51 | 0 |
| 100 instruments | 4,750 | 1,204 | 2,832 | 620 | 94 | 0 |
| 200 instruments | 4,750 | 941 | 3,324 | 420 | 65 | 0 |

The same 4,750-configuration search size was used in each reported comparison; these figures should not be interpreted as 19,000 unique strategies. Eligibility for the next screen is distinct from satisfying the full statistical and development hurdles. No study produced an independently qualified candidate.

## 2. Completed exploratory portfolio study

![Historical simulation fold distributions](../assets/portfolio-folds.svg)

- 25 configurations across eight folds; 200 reconciled simulated books.
- Each book started with the same hypothetical $60 equity.
- 143 positive books, 56 negative and one flat.
- 0 configurations reached the $200 simulated equity target; 0 met all financial targets.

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

The subsequent development summary reported 176/176 completed books across 22 configurations. Nine configurations met a preliminary 60% win-rate threshold; none independently qualified.

Two selected configurations illustrate why win rate alone is insufficient:

| Development configuration | Hypothetical starting equity per fold | Closed trades (aggregate) | Win rate | Profit factor | Summed marked net P&L across folds |
|---|---:|---:|---:|---:|---:|
| A | $500 | 159 | 53.46% | 1.749 | +$58.92 |
| B | $60 | 154 | 65.58% | 1.636 | +$2.20 |

The selected rows are examples from the development summary, not independently verified or directly comparable live accounts. With eight separately initialized folds, configuration A's summed profit corresponds to approximately 1.47% mean fold return and B's to approximately 0.46%. Summed profit across independently funded folds is not the return on a continuously compounded portfolio. No assertion of robust profitability follows from either row.

## 4. Software and data-availability verification

| Check | Recorded result |
|---|---:|
| Regression tests passing | 724 |
| Read-only integration request checks passing | 10/10 |
| Complete minute coverage for a sampled validation window | 9/200 instruments (4.5%) |

The later integration check succeeded, yet independent validation remained blocked due to insufficient complete data coverage.

## Interpretation and limitations

These are selected aggregate summaries of development records. The screening and exploratory fold figures were transcribed or calculated from recorded research reports; the later portfolio and integration figures were recovered from recorded project status summaries. The private implementation and source data are not included, so readers cannot independently reproduce these results from this showcase alone.

- No independent profitability claim, no live-trading results, and no guaranteed returns.
- Development selection bias, repeated configuration searches and execution modeling limit inference.
- Data completeness can block evaluation even when the provider integration is functional.
- Strategies should not be promoted without qualifying independent evidence.

[Screening CSV](../data/screening.csv) · [Fold summary CSV](../data/portfolio-folds.csv)
