# Research methodology

## Research question

Can a systematic equity strategy survive realistic simulation assumptions, risk constraints, parameter variation and genuinely independent validation? A profitable development run alone cannot answer this question.

## System overview

```mermaid
flowchart LR
    A[Historical observations] --> B[Data quality checks]
    B --> C[Configuration screening]
    C --> D[Statistical evaluation]
    D --> E[Portfolio simulation]
    E --> F[Risk and sensitivity analysis]
    F --> G{Independent validation}
    G -->|Eligible evidence| H[Candidate review]
    G -->|Missing or insufficient evidence| I[Do not promote]
```

The AI-assisted Python research prototype separates historical data handling, research screening, simulated execution, and evidence-based promotion. A read-only data adapter is distinct from simulated portfolio execution.

## Historical data integrity

- The initial research dataset contained over 2.7 million minute-level bars spanning 32 instruments.
- Missing observations and split-quarantined bars were censored. Historical bars supported modeled spreads, liquidity, fills and marks.
- Five-session blocks, neighboring parameters and family-wide multiplicity correction constrained development promotion.
- The broader independent evaluation required complete coverage of its defined windows, not simply a successful provider response.

## Execution and risk evaluation

Portfolio studies used separate simulated books with independent settled cash and terminal marks for each fold. The completed exploratory study reported equity, net profit and loss, closed-trade count, win rate, profit factor, expectancy and drawdown.

These measurements evaluate complementary properties:

| Metric | Interpretation |
|---|---|
| Return | Net marked profit or loss divided by hypothetical starting equity |
| Win rate | Fraction of closed trades that were profitable |
| Profit factor | Gross profitable trade results divided by gross losing trade results |
| Drawdown | Peak-to-trough equity decline, reported by the simulator |
| Expectancy | Mean result per closed trade |

Historical minute bars do not establish tick-level order sequencing, guaranteed fills, or achievable live execution. Modeled execution results can be sensitive to spread, liquidity, costs and sizing assumptions.

## Validation policy

Development folds are not independent proof. Multiple candidate searches increase selection bias; candidates must survive the full pre-established development hurdles and subsequent independent validation before any claim of a repeatable edge. The recorded sweeps and later portfolio research produced zero independently qualified candidates.

## Software verification

Recorded offline suite milestones reported 137 and 324 passing tests, followed by 712, 719 and 724 in the later audit/readiness sequence. Earlier failed checks, corrections, scoped reviewer evidence and synthetic accounting results remain visible in [Engineering verification](engineering.md). A separate read-only integration check passed 10 of 10 authorized requests, but the independent coverage requirement was not satisfied. Regression tests and connectivity checks verify software behavior, not investment performance.

The complete exploratory portfolio evidence is published as an anonymized 200-row table; all other released evaluation records are sanitized aggregates and reported selected comparison metrics. See the [evidence inventory](evidence-inventory.md). It is not an executable trading release.
