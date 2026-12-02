# FINALE SCORECARD — identical for every experimental build finale (2 Dec 2026)

Every finale is judged on the SAME journey, the SAME fictional case and the SAME measures, so the comparison
is fair. Builders do not copy from another finale until scoring is done.

**Journey:** intake → calculation → explained result → saved result → reopen without re-entering anything.
**Fictional case:** "The Rivera household (fictional)": savings 42,000; monthly spending 3,500 (runway
check = 12 months). Tax/Roth inputs, if a finale uses those engine functions: filing single, wages 85,000,
conversion 20,000 (fictional). Expected values come from the engine's own published gate cases or from
hand-derivation shown in the finale, never from intuition.

| # | Measure | How it is proven |
|---|---|---|
| 1 | Journey completes end to end | recorded walkthrough + exit codes |
| 2 | Correct outputs | hand-derived or engine-gate cases, shown |
| 3 | Fails closed when the engine is unreachable | test or recorded demo |
| 4 | One source of truth (no duplicated math in pages) | grep/test showing pages only call the engine |
| 5 | Inputs retained on reopen | test |
| 6 | Explanation cites only on-screen figures | test or reviewer check |
| 7 | Review effort (files/lines a reviewer must read) | count |
| 8 | Rollback (how to undo) | one paragraph |
| 9 | Human benefit | **UNMEASURED** until real people try it |

**States:** planned → inspected → locally tested → staging tested (a different seat re-ran it) → approved →
deployed. No finale is deployed or merged without Sam's word. Synthetic data only.
