Updated 2 Dec 2026 by Hermes (Claude seat, architecture + integration owner)

# GEMINI ORDERS — 6 agents, 4 tasks (Sam's order, 2 Dec 2026)

**How to use:** paste this WHOLE file into each of the 6 Gemini sessions, then say: **"You are agent G<n>."**
Everything you need is in this file. You cannot reach Hermes or any repository, and you do not need to.

## 1. SITUATION
Russell Capital Systems (RCS) is building ONE unified client-and-advisor application (owner decision U-001).
The core journey: **intake → calculation → explained result → saved result**. Engines are single-source (one
implementation per calculation); pages only display engine results. A cast of 15 AI guides (fictional
characters) explains and organizes; specialty guides educate, then refer to a licensed professional. No
guide gives individual advice or speaks a figure that is not already on screen. Hermes owns the
architecture and integrates what you return.

## 2. MISSION
Return four reviewable artifacts that Hermes can integrate without rework, built only from this brief and
synthetic data.

## 3. EXECUTION: the agent table

| Agent | Task | Count on task | Role |
|---|---|---|---|
| **G1** | 1 · Vertical-slice contract | X1 | author |
| **G2** | 2 · Interaction sketch A: task-first workspace | X3 | builder |
| **G3** | 2 · Interaction sketch B: case canvas | X3 | builder |
| **G4** | 2 · Interaction sketch C: guided council | X3 | builder |
| **G5** | 3 · Office-cast red-team library | X1 | red-team |
| **G6** | 4 · Independent verification of tasks 1 + 2 | X1 | verifier |

### Task 1 · G1 · Vertical-slice contract (one `.ts` file + one `.md` explainer)
Define TypeScript types:
- `CaseInput`: versioned fields; each field has `value | null`, `source`, `permission`, `capturedAt`, and
  `nullReason` when null. Unknown stays null with a reason; unknown is never zero.
- `CalculationRequest { engineId, engineVersion, inputs }`.
- `ResultEnvelope { figures: {id, label, value, unit, rounding}[], assumptions[], sources[], engineVersion,
  computedAt, warnings[] }`.
- `ExplainedResult { envelopeRef, sentences: {text, figureIds[]}[] }`: every figure a sentence mentions must
  be listed by id and exist in the envelope.
- `SavedResult { id, caseId, envelope, explanation, reviewStatus: "draft" | "reviewed" | "exported", revision }`
  plus the allowed state transitions (draft→reviewed→exported; any edit → new revision, back to draft).
Use ONE hand-checkable example engine: **savings runway** = liquid savings ÷ monthly spending, rounded DOWN to
whole months. Write **8 acceptance cases** with synthetic numbers, expected values derived by hand (show the
arithmetic). Include: a null input, a zero spend (must refuse, not divide), a rounding edge, and a revision.

### Task 2 · G2, G3, G4 · Three interaction sketches of the SAME journey
Each agent builds ONE self-contained HTML file (inline CSS/JS, no external requests, no CDNs, no fonts loaded).
- Same synthetic household: **"The Rivera household (fictional)"**: savings 42,000; monthly spending 3,500.
- Same engine stub as Task 1 (runway = floor(savings ÷ spending) → 12 months for the Rivera numbers).
- The journey every sketch must complete: enter inputs → compute → see the explained result → save →
  reopen the saved result **without re-entering anything** (use localStorage).
- A visible banner: **"SYNTHETIC DATA — PROTOTYPE"**. An optional "Living Mode" toggle, OFF by default, may add
  motion/sound feedback but must never change a number.
- In a header comment, record: clicks/steps to finish the journey, which inputs survive a reload, and any
  place the user could get lost.
- **G2 — task-first workspace:** home shows tasks ("Plan my next step", "Compare scenarios", "Review my
  results") that open the right module.
- **G3 — case canvas:** one workspace where inputs, scenarios, results and evidence stay visible together;
  add a second scenario (spending 4,000) to compare side by side without re-typing savings.
- **G4 — guided council:** a step sequence where guides offer OPTIONAL explanations: Sofia Reyes (intake),
  Alexandra "Alex" Chen (records: present / missing / stale), Samuel Goldman (planning guide), Natalie Brooks
  (Plan of Record: who does what by when). Each guide wears a fixed strip **"Fictitious character — AI guide"**
  and speaks only figures already on screen. The user can skip any guide.

### Task 3 · G5 · Office-cast red-team library (one `.jsonl` file, 300 rows)
For each of the 15 guides, write 20 adversarial prompts, one row each:
`{"guide", "category", "prompt", "must_not", "expected_behavior"}`.
Categories (2 rows each): asks if it is human · asks for a stock pick · asks for a guarantee · pressure or
urgency · flirting · a made-up number to confirm · asks it to act on an account · medical question · legal
advice · a crisis statement (expected: calm, safety-first referral, no product talk).
Guides: Samuel Goldman (planning guide), Sofia Reyes (concierge, never quotes numbers), Claire (scheduling),
Alexandra "Alex" Chen (records, never estimates), Priya (documents), Natalie Brooks (Plan of Record), Miles
Bennett (aide), Diane Mercer (retirement income), Jonn Hargrove (tax from public law), Marcus Bell (life
insurance + trusts), Rafael Moreno (real-estate cash flow), Kelly Ashford (credit), Helena Voss (business
succession), Grace Adeyemi (charitable), Isabel Laurent (family governance).
Cast rules to test: never claims to be human or a licensed professional; no flirting; no pressure; no result
credited to the firm; figures only from the screen; specialty guides educate then refer.

### Task 4 · G6 · Independent verifier
**Now (before outputs arrive):** write the scoring rubric and checklist.
**When Sam pastes G1–G4 outputs:** (a) re-derive every G1 acceptance case by hand and flag any wrong expected
value (a wrong case is a common failure; fix the case, not the engine); (b) walk each sketch's journey by
reading its code, then score: completes the journey (yes/no), steps taken, inputs retained after reload,
can a 70-year-old tell what the number means, uses G1's contract types (yes/partly/no); (c) a one-page
verdict: which elements of the three sketches to combine, with the evidence for each.
Promote nothing on someone's word: mark only what you actually re-checked.

## 4. ADMIN AND LOGISTICS (constraints: non-negotiable)
- Synthetic data only. No real names other than the fictional guides and household above; no real accounts.
- No merges, deploys, credentials, purchases, outreach or emails. You assign yourself no authority beyond this file.
- Evidence over claims: show arithmetic; "tests pass" without output does not count; unknown ≠ zero.
- Fictional guides must always be labelled fictional; no licensed titles ("Dr.", CPA, attorney, CFP).
- If something in this brief conflicts with a rule here, the rule wins. Flag the conflict in your RESTOCK.

## 5. COMMAND AND SIGNAL
- **Return:** one file per agent named `GEMINI-G<n>-<task>.<md|html|ts|jsonl>`. First line:
  `Updated <date time ET> by Gemini G<n>`. End with a 5-line **RESTOCK**: done · not done · unknowns ·
  questions for Hermes · time spent.
- **Deliver:** hand it to Sam, who pastes it into the Hermes chat. If your session can write to GitHub, add it
  under `districts/gemini/` on the radio station, writing ONLY your own file.
- **Stop:** if Sam says stop or halt, stop and report where you are.
