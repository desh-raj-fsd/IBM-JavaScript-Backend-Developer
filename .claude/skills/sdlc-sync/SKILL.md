---
name: sdlc-sync
description: Update the LumenVenture SDLC guide (its own repo `Unumcor-Technologies/SDLC`, cloned next to this one as `../SDLC`) with the modern practices from one or more course notes — gap analysis, correction sweep, phase-file changes with diagrams, SVGs and templates, two-pass checks, online verification against primary sources, CHANGELOG, commit and pull request. Use when the user asks to update the SDLC guide from a note.
argument-hint: "<note number(s) or path, e.g. 08 or 06 07>"
disable-model-invocation: true
---

# /sdlc-sync — course note → LumenVenture SDLC guide

Input: the note(s) in `$ARGUMENTS` (a number like `08`, several numbers, or a path). If empty, use the newest note that has no CHANGELOG entry yet and say which one you picked.

**Why this is strict:** the SDLC guide (`../SDLC`) is the implementation guide LumenVenture uses on **real client projects** — many people and real money depend on it. An incorrect or outdated practice must never enter it. When the course and current industry practice disagree, the guide follows **current practice** (README §9).

Read first (after `git -C ../SDLC pull` and a new branch there): `../SDLC/README.md` (roles, project types, gates, §6 working rhythm, §9 change rules, §10 standards), `../SDLC/CHANGELOG.md` (style of entries), the input note(s), and [../new-lecture/references/verification-checklists.md](../new-lecture/references/verification-checklists.md) (checklists C and D).

---

## Phase 1 — Gap analysis (no edits yet)

1. From the note, list every practice in its **Modern Best Practice** blocks, **Often-missed parts**, **done-when checklist**, **corrections** and **code examples**.
2. For each one, `grep -rn` the `../SDLC/` folder for existing coverage.
3. Write a **gap table** in the scratchpad: practice → where it already is → target file and section → action (**add**, **correct**, **extend**, **none**) → artifact needed (rule, gate item, diagram, template, example).
4. List the **wrong claims** the note corrected, as search phrases, for the correction sweep.
5. Plan **chunks**: one chunk per target file (README, each phase file, each template). Large files can be split by section.

Show the user the gap table summary in 5–10 lines, then continue (ask only if a choice is really theirs, for example a new company-wide default such as a notice period).

## Phase 2 — Correction sweep

Search every SDLC file for each corrected claim and outdated term; fix them first (they are the highest risk).

## Phase 3 — Implement, chunk by chunk

For each chunk: edit → **pass 1** (checklist C) → `audit.py <file> --rules` (rule numbers must continue the list: check the current last number first). After **all** chunks, run **one** pass-2 review for the whole change (a `model: "sonnet"` subagent, no web: give it `git diff`, the note, the gap table and checklist C; ask what is wrong, missing, contradictory with other rules — README tables vs phase files, prototype/client tailoring, must/should strength — or impractical for a 4–8 person team) → verify each finding yourself → fix. Use per-chunk subagents only for a very large change.

What each chunk usually needs:
- **Explanation** in the phase file's existing structure, in B1 English, linking to existing sections instead of repeating them.
- **LumenVenture Standard:** owners, required outputs per project type, gate items, numbered **must / should / may** rules (append; never renumber).
- **Diagrams:** an SVG in that phase's `images/` folder (or `../SDLC/images/` for README) and/or a Mermaid flow (`flowchart TD`, no `( ) < > "` in edge labels).
- **Templates or filled examples** when teams must produce an artifact; register them in the phase Templates table, README §8 and, if they go into `docs/`, the README §7 tree.
- **Dates:** "Last reviewed" = today, "Next review due" = +6 months, on every phase file you changed.

## Phase 4 — Internet verification (checklist D) — never skip

1. List every time-sensitive fact you added or changed (standards and editions, laws and dates, tool and runtime versions and behavior, RFCs, statistics).
2. Verify each against a **primary source** online. Cheapest first: `python .claude/skills/new-lecture/scripts/fetchgrep.py <url> "<regex>"` (prints only matching snippets); then WebSearch / WebFetch when a page fails or needs JavaScript.
3. Fix anything wrong in the SDLC **and** in the source note.
4. Update README §10 "Last checked" for each verified standard; anything not verified stays "next review" and is listed under "Not re-checked".
5. **Second verification round:** re-check the 5–10 riskiest facts independently with `fetchgrep.py` on a different primary source where possible (or a fresh subagent with web access for hard cases). Resolve disagreements by reading the primary source yourself.

## Phase 5 — Record and ship

1. CHANGELOG entry at the top, in the existing format: Files · Scope (targeted change, not a full review) · Reviewers (placeholders) · What changed (per file) · Sources checked · Not re-checked · Next review due.
2. `python .claude/skills/new-lecture/scripts/audit.py ../SDLC --rules` and `python3 ../SDLC/tools/check.py` → 0 problems. The guide is self-contained: never link the course note or mention the course.
3. Commit on the branch in `../SDLC` (`SDLC: add <topic> practices`), push the branch and open a pull request with `gh pr create` (README §9.2: no direct pushes to `main`). Commit and push only when the user asks.
4. Report: rules added (by number), templates and diagrams added, corrections made in the guide, sources verified, anything not verified.
