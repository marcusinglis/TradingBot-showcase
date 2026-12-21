# Evidence inventory and scope

The repository is an aggregate research showcase by Marcus Inglis, built from accessible recorded project evidence rather than a live execution of the private prototype. The aim is to show what was built, how it was evaluated, and where evidence was insufficient—not to present an attractive but unrepresentative performance result.

## Available evidence, by research stage

| Evidence stage | Public record | Source class |
|---|---|---|
| Local simulator and accounting | M1 acceptance, unsuccessful initial review, successive corrections, scoped independent software/financial rechecks | Recorded completion and review report |
| Quantitative engine and simulated execution | M2 acceptance, scenario deferral and blockers, synthetic treatment and fixture records, accounting review, performance benchmark including slower corrected replay | Recorded completion and review report |
| Initial minute-level historical data | 2.7M+ bars, 32 instruments | Recorded project summary |
| Configuration screening | 4,750 configurations per study; four study-level dispositions, preliminary thresholds, original-candidate sensitivity and no qualifiers | Recorded screening reports |
| Exploratory historical portfolios | All 200 reported books across 25 configurations and eight folds, with return and risk metrics | Complete recorded portfolio table |
| Subsequent portfolio and capital sensitivity | 176/176 books, 22 configurations, nine preliminary candidates, zero qualifiers; two reported comparison rows | Recorded project status summary |
| Frozen audit and data-readiness diagnostics | 128 development books audited; 112 synthetic stress books reconciled; 712 → 719 → 724 passing regressions; insufficient-evidence verdict; coverage 9/200 and 14/200 | Recorded project status summaries |

This is the full set of research stages with material verified numerical evidence recovered for this release. The underlying private system may contain additional implementation milestones, configuration-level screening records and later portfolio rows that were not present in the accessible reports. Those should not be inferred or reconstructed from incomplete evidence. No raw source data, original trading strategy names or parameters, private infrastructure, credentials, account records or developer logs are distributed.

## Data integrity and reproducibility

- Configuration identifiers in the complete public portfolio table have been consistently anonymized across folds; fold labels have been replaced by ordinals.
- Every available row in the 200-book recorded table is included, not only positive outcomes. The only no-trade book has blank undefined win rate, profit factor and expectancy, preserving the reported missing-value semantics.
- CSVs contain recorded source figures and explicitly labeled derived percentages. A reader can recompute the fold distributions, screening totals, robustness counts and selected capital comparisons from the public tables. This is verifiable transcription and arithmetic, not independent replication of the underlying private software.
- Recorded tests at successive checkpoints may overlap. The counts are separate suite results and must not be added together as unique tests. Reassessed strategy configurations, separate historical books, and synthetic stress books must not be added as unique independent trials.
- All financial amounts are simulation-fixture or hypothetical development outcomes, not personal balances, orders, or live returns.
- Graphics are newly rendered from allowlisted public values. They contain no embedded source screenshots, personal file properties, or original report locations.

For an engineering assessment, start with [Engineering verification](engineering.md). For a quantitative assessment, start with [Benchmark results](benchmarks.md). For the visual overview, use the [Research exhibit gallery](gallery.md).
