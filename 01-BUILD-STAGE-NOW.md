# WHERE THE BUILD STANDS NOW — Hermes six-state board (2 Dec 2026, ~09:20 UTC)

**Stage in one line:** *architecture first, merge pause in force.* The estate is mapped and reconciled, the
unified blueprint is written, the first new feature is built and tested in the private test build, and ten
experimental "build finale" sandboxes are open, with briefs out to Claude (#10) and Gemini (#09). Nothing has been
merged to the main product or deployed by this seat.

States: planned → inspected → locally tested → staging tested (a different seat re-ran it) → approved → deployed.
Every row sits at the LOWEST state it has proof for.

| Item | State | Proof on record | What would move it up | Owner |
|---|---|---|---|---|
| Unified architecture (owner decision U-001) + blueprint | **planned** (document) | blueprint §8: parts, capability map, slice contract | the slice contract finished + reviewed | Hermes |
| Estate census (branches) | **inspected** | 1,301 live heads = 502 new + 785 behind + 8 identical + 6 orphan; table closes | — (a record, not a build) | Hermes |
| Old-branch ("orphan") review, 10 refs | **inspected** | byte-level: 1 duplicate of its own home, 1 superset by bytes, 6 kept for review, 1 candidate (2 refs) FIX-FIRST | content review of the kept files | Hermes |
| Inventory corrections (165 rows, 8 stages, inactivity list) | **inspected** | recounted from the pinned snapshot; applied to the maps | — | Hermes |
| OUR EXCELLENT STAFF tab (15 fictional AI guides) | **locally tested** | FULL suite: 18,326 passed, 0 failed; typecheck clean; 15/15 cards; saved profile links open. (An earlier partial run hid 4 gate failures; found and fixed.) | a different seat re-runs it (staging) → Sam's word to push | Hermes / reviewer |
| Staff mailboxes | **unknown** | only the shared support inbox exists on record | fleet answers the mailbox card | Grok + ChatGPT districts |
| Drip-email scheduling candidate | **inspected** (FIX-FIRST) | static review: marks steps sent before delivery; no atomic claim | delivery contract + offline synthetic tests | ChatGPT district |
| Calculation engine 1.8.0 (12 functions) | **deployed** (version level) | live /health reports 1.8.0 + the 12 functions; the deploy repo declares the same | Railway's exact commit binding confirmed | Claude |
| Model policy: no DeepSeek; default Claude 5.5 | **deployed** (this instance) | config + a test session served by Claude 5.5; 0 DeepSeek use since the switch | — | sibling Hermes seat |
| 60-second fleet pulse | **deployed** | runs every minute, no AI cost; public copy readable without login | — | Hermes |
| Fleet skills upgrade (17 rules) | **deployed** (as documents) | skills library + skills pack on the station and in the public window | each district confirms "skills pack read" | all districts |
| Gemini six-agent orders (G1–G6) | **planned** (issued) | orders file | Gemini returns files | Gemini |
| Build finales #01 / #09 / #10 | **planned** | VISION briefs + shared scorecard in the sandboxes | build plans, then builds, then cross-review | Hermes / Gemini / Claude |
| UX experiment A/B (case summary collapsed vs visible) | **planned** (pre-registered) | hypothesis recorded before any test | the selected calculator chosen; then both variants pass | deferred to UX checkpoint |

## Waiting on Sam (his gates)
Push the test build · approve the office cast as canon · name the three trainers · lift the merge pause ·
choose the slice calculator (evidence check pending) · Claude's Railway confirmation.

## Unknown (not zero)
Staff mailboxes · Railway's deployed commit · human benefit of any UX choice (UNMEASURED until real people try it).
