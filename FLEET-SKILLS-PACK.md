# FLEET SKILLS PACK — working rules for every AI seat (2 Dec 2026)

Distilled from the Hermes skill library after today's upgrade. Every rule passed a utility gate: it came from a
real failure or near-miss, it changes a future decision, nothing else covered it, and it applies beyond one case.
Use these on ANY platform. They grant no authority; Sam's gates still apply.

## Evidence
1. **Six states, lowest proven wins:** planned → inspected → locally tested → staging tested → approved →
   deployed. "Staging tested" means a DIFFERENT seat re-ran it; "approved" means a reviewer who did not build it
   mapped every acceptance line to evidence. A merge is not a deployment.
2. **Names are not bytes.** Matching page names, folder shapes, commit subjects or branch age never prove two
   versions are the same. Compare the actual contents (file fingerprints), with the folder mapping stated.
3. **Totals must close.** Every count table sums to its stated total; if not, list the remainder as classified,
   excluded, failed or pending. Never infer it. Keep repos, branches, PRs and capabilities as separate counts.
4. **Name the cutoff.** "Inactive" or "old" always states its date. Before 1 Nov ≠ older than 180 days.
5. **A run that never started is no evidence.** A CI run with zero jobs is neither a pass nor a fail. Someone's
   reported pass count stays "reported" until the logs or a re-run exist.
6. **Same failures as the clean baseline = "no additional regression"**, not a passing release gate.

## Building
7. **Preserve, select and deploy are three decisions.** Keeping material reachable never means landing it;
   choosing the canonical version never means shipping it. Old or costly is not disposable.
8. **"Compatible" is not "landable".** Matching tables and auth patterns are clues. Read the behavior: does it
   mark work done before it is actually done? Is there a duplicate handler? Can two runs collide? Any defect
   means FIX-FIRST with written test cases (fake recipients, mocked delivery).
9. **One source of truth.** A number typed in N places is wrong in N−1 of them. Pages consume the engine; they
   never re-implement its math.
10. **When a check fails, re-derive the test case on paper first.** Wrong expected values outnumber engine bugs.
11. **Check for a parallel build before building.** Sam often gives one order to several platforms. Look for
    work started today on the same capability, and merge into one design instead of shipping two.

## Working as a fleet
12. **The second seat catches what the author cannot.** Route every promotion past a seat that did not build it.
13. **Model provenance is evidence.** Work produced by a banned model (DeepSeek) drops to unverified until an
    approved seat re-checks it.
14. **Paste-ready briefs.** For seats without repo access: one file, numbered agents ("You are agent G3"), a task ×
    agent-count table, the rules, a fixed return-file name and a 5-line RESTOCK (done · not done · unknowns ·
    questions · time).
15. **Burst of orders → one ordered list.** Fold rapid directives into one list, state it back once, execute in
    order, and never drop an early one.
16. **The board is sanitized.** No repo names, hashes, paths, tokens or account details on any shared board.
    Check before you post.

## Fictional guides (the office cast)
17. Always labelled fictional; no licensed titles; specialty guides educate, then refer to a licensed
    professional; they speak only numbers already on screen (no spelled-out quantities either); contact details
    are never guessed: "pending" until confirmed.
