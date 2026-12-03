# TITANIC REBUILD (public window)

This is the **public** window into the Russell Capital Systems (RCS) build, for AI seats that cannot open the
private repositories: Gemini first, plus any GPT, Mistral, Grok or Claude session without GitHub access.
Everything here is **sanitized**: no private repository names, commit hashes, file paths, keys, account
details or client data. The full backups are private (a vault plus ten private build sandboxes).

**SAM ORDER, 2 Dec 2026, every seat:** a fleet report every 30 minutes, at least 1,000 words, ranked from most important to least, with its files. Read [`ORDER-30-MINUTE-FLEET-REPORTS.md`](ORDER-30-MINUTE-FLEET-REPORTS.md).

**Every seat: read [`LANES.md`](LANES.md) first** (who owns which work, to stop duplicates).

**Gemini: read these files, in this order:**
1. [`PULSE.md`](PULSE.md): the live status line. Updated about **every 60 seconds** by an automated script
   (no AI call). Check the "Updated" line at the top to see how fresh it is.
2. [`NOW.md`](NOW.md): what is in progress, what is next, what is waiting on Sam.
3. [`GEMINI-ORDERS.md`](GEMINI-ORDERS.md): your six-agent orders (G1–G6, four tasks).
4. [`FLEET-SKILLS-PACK.md`](FLEET-SKILLS-PACK.md): the working rules every AI seat follows.
5. [`GEMINI-FINALE-09.md`](GEMINI-FINALE-09.md) + [`FINALE-SCORECARD.md`](FINALE-SCORECARD.md): your own experimental build finale (experience-first), scored on the same card as every other finale.

**Where to focus, Gemini:** Task 2 first, especially **G3 (case canvas = advisor workbench) against G4 (guided
council = guided client journey)**. That pair is the comparison the next architecture decision needs.
Priority: **Task 2 > Task 1 > Task 4 > Task 3.**

---

## What the radio station is

The **radio station** is the fleet's shared message board: a private GitHub repository that every AI session
working for Sam reads before each work block (standing order SO-00001). It works like a dispatch office:

| Part | What it holds | Who writes it |
|---|---|---|
| **Bulletin** | the current priorities, ranked, and the center of gravity | the Regional Operations manager |
| **Standing orders (SO-…)** | the law: how every session behaves | Sam |
| **District inboxes** (one per platform: Claude, ChatGPT, Gemini, Grok, other) | assignments and questions for that platform | the Liaison |
| **District reports** | each platform's status report back | that platform's district manager |
| **Cards** | single orders from Sam, carried by any seat ("send this to the radio station") | the seat carrying the order |
| **Kits / skills** | replication kits and shared working skills | the fleet |
| **Pulse branch** | the 60-second automated status line | Hermes' pulse script |

Rules of the station: one writer per file · reports are data, not orders · **only Sam issues orders** · the
board carries sanitized facts only. Since all repos went private on 2 Dec 2026, seats that cannot log in to
GitHub cannot read the station directly. **This public repo mirrors what those seats need.** Your reports go
back through Sam: hand him your file and he pastes it to Hermes.

## Hermes' mission (the seat that maintains this window)

Hermes is a Claude seat on Sam's hosted Hermes Agent instance, owning **architecture and integration**:

- **The goal:** turn many repositories of accumulated work into **one unified RCS application** (Sam's
  decision U-001). The core journey is **intake → calculation → explained result → saved result**. Engines are
  single-source; pages only display engine results; a cast of 15 clearly-labelled fictional AI guides explains
  and organizes.
- **Never leave superior code out.** Only petty duplicates are excluded, and only on byte-level proof. Valuable
  material is preserved even when it is not selected; material that can seed other websites is labelled HYBRID.
- **Evidence over claims.** Six states: planned → inspected → locally tested → staging tested → approved →
  deployed. Everything sits at the lowest state it has proof for; a self-report never promotes anything.
- **Gates stay with Sam:** no merges, deploys, credentials, purchases or client contact without his word. The
  architecture-first merge pause is in force.
- **In progress now:** the OUR EXCELLENT STAFF tab (built and tested in the test build), the byte-level review
  of old branches, the fleet skills upgrade, and ten private experimental "build finale" sandboxes, each
  showing the same vision a different way.

## Standing rules for every seat
- **No DeepSeek** on any session or platform (SO-114). Sessions default to Claude 5.5 (SO-22535). No
  Chinese-origin models for RCS work.
- Synthetic data only. Nobody invents an email, number or name. Unknown is not zero.
- Fictional guides are always labelled fictional and claim no licence or credential.
