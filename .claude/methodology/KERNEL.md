# KERNEL Score — Forgekeel

KERNEL is the gating filter every ticket must pass before execution.
6 orthogonal dimensions, 100 points total. Minimum 80 to execute.

## Dimensions

| Dimension | Weight | Question |
|-----------|--------|----------|
| Clarity    | 20 | Is the objective unambiguous in one sentence? |
| Scope      | 20 | Are inclusions and exclusions explicit? |
| Context    | 15 | Enough context (files, dependencies, prior decisions) for Claude Code to execute without asking? |
| Risk       | 15 | Risks identified and mitigated? (auth, DB, migrations, deletes, PII) |
| Validation | 15 | Acceptance criteria verifiable and reproducible? (concrete commands) |
| Priority   | 15 | Does this advance an active KPI or unblock a critical path? |

## Execution rules

- **< 60** → REJECT. Return to CTO with concrete flags per dimension.
- **60-79** → CONDITIONAL. Delegate to `architect` (Opus, read-only) before any write action.
- **>= 80** → EXECUTE. `builder` (Sonnet) proceeds directly.

## How to score

For each dimension, give a value between 0 and its weight. Be honest, not generous. Dimensions are orthogonal; do not let one inflate another. A ticket with Clarity=20 and Risk=5 still totals well, but the low Risk must trigger architect review before any DB/auth touch.

The score is not a vanity metric. A ticket that scores 95 and breaks production is worse than one that scored 65, was flagged, and got a plan first.

## Author
Alex Cano — Forgekeel
