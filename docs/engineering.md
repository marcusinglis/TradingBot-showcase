# Engineering verification

![Regression history and acceptance criteria](../assets/engineering.png)

The software evidence evaluates local simulation, accounting, timing, research-governance and data integration behavior—not real trading results. The term *independent review* in the completion records refers to separate project review runs, not an external accredited certification or independent market-performance study.

## M1: simulator and accounting verification

| Recorded checkpoint | Successful tests | Failures and notes |
|---|---:|---|
| Initial independent review | 94 | 3 halt regressions failed |
| First correction | 126 | Further review exposed predecessor-ledger defects |
| Final implementation | 137 | 0 failures or skips in final handover run |
| Final separate software review | 137 | Rebuilt frozen archive offline |
| Final scoped financial review | 86 | Focused suite and predecessor-database checks |

The completion report records **35/35 acceptance criteria passed**. Early review defects were not concealed: durable tradability state and delayed-exit tests were introduced after the halt failures; subsequent recovery review exposed an ambiguous predecessor ledger that needed a safe refusal path.

In a controlled arithmetic experiment, a 60-session fixture with 59 reopenings and 240 confirmed fractional fills reconciled against an independent rational-number cash calculation after each round trip, with no observed realized-P&L residue. Ambiguous predecessor history was rejected on two attempts; a valid control reopened and exact replay added zero new fills.

## M2: research engine, execution and financial checks

| Acceptance disposition | Count |
|---|---:|
| Passed | 57 |
| Blocked by missing entitled historical evidence | 2 |
| Deferred with justification | 1 |
| Total | 60 |

All 324 locked regression tests passed; the unchanged M1 subset of 137 also passed against the final executable. Both runs reported zero failures, errors or skips.

- The final synthetic battery completed 40 treatments. Of 35 specified scenario entries, 34 passed literally; one could not occur under the disjoint strategy windows and was deferred with documented alternative contention/ranking coverage.
- Separate quantitative and financial review runs passed 75 and 126 scoped tests, respectively. The quantitative review reconciled 35 confirmed fixture fills across ten fresh synthetic $60 books using exact rational arithmetic; cash, holdings, fees, equity and per-symbol trade P&L reconciled in every book.
- The first review identified eight quantitative and five financial/software findings, with one shared cause. Rechecks exposed three further coverage issues and two financial boundary cases. Corrections addressed data timing, revalidation and residual-exit obligations. Five predecessor simulator books recovered and reopened flat. Final project reviewers reported zero open Critical or High findings within the reviewed local scope.
- The missing historical-data and quote-execution requirements remained blocked. Software acceptance does not imply live/broker readiness.

## Synthetic stress and cost sensitivity

![Synthetic fixture results under favorable and overnight-gap prices](../assets/synthetic-stress.png)

These are deliberately constructed local fixtures, not historical observations or real financial transactions. Each book begins at hypothetical $60 equity.

| Profile | Favorable final equity | Overnight-gap final equity | Confirmed fills per fixture | Fees per fixture |
|---|---:|---:|---:|---:|
| Baseline | $60.16945 | $59.67245 | 4 | $0.00158 |
| Balanced | $60.34121 | $59.34021 | 4 | $0.00318 |
| Aggressive | $60.68242 | $58.68042 | 4 | $0.00636 |

The missing executable-liquidity control left baseline equity at $60 and zero fills. A hypothetical $3 operating expense reduced favorable baseline net project P&L from +$0.16945 to −$2.83055 while simulated trading equity stayed at $60.16945. This distinguishes project economics from the ledger. No actual expense was charged.

## Measured simulator performance

![Measured synthetic workload performance, including replay correction cost](../assets/performance.png)

The recorded offline benchmark ran controlled synthetic workloads for 10, 50 and 100 instruments. The final 100-instrument run processed 33,200 feature observations and 3,503 replay events in 23.00 seconds and produced three confirmed fixture fills.

| Operation | 95th-percentile latency |
|---|---:|
| Daily feature computation | 0.131 ms |
| Scanner | 0.242 ms |
| Admission snapshot | 2.016 ms |
| Final admission | 3.148 ms |
| Replay event | 2.579 ms |

Peak memory use was 193,972 KiB. The corrected replay phase took 13.08 seconds on the same input that previously took 4.47 seconds, while both runs recorded three confirmed fills. The slower corrected run is retained because empirical correctness takes precedence over a favorable performance statistic. These timings are specific to the recorded synthetic workload, not guaranteed deployment latency.

## Later software and validation milestones

| Recorded checkpoint | Passing regressions | Verdict |
|---|---:|---|
| Frozen research audit | 712 | Insufficient evidence for every frozen strategy |
| Data-rights verification | 719 | Blocked by data rights |
| Read-only integration diagnostic | 724 | API requests passed; incomplete minute coverage |

The frozen audit reviewed 128 previously generated development books across eight folds, four hypothetical starting-equity levels and four designs; it reconciled 112 synthetic stress books. These are audit/reconciliation counts, not new unique historical strategy trials. For the market evidence and validation decision, see [benchmark results](benchmarks.md#4-frozen-audit-and-data-availability).

[Regression history CSV](../data/software-checkpoints.csv) · [Synthetic fixtures CSV](../data/synthetic-fixtures.csv) · [Measured workload CSV](../data/simulator-performance.csv) · [Audit and data coverage CSV](../data/validation.csv)
