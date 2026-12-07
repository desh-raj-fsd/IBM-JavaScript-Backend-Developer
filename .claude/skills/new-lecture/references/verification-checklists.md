# Verification Checklists (shared by /new-lecture and /repo-audit)

**How checking works in `/new-lecture`:** `scripts/audit.py` (coverage via `--keys`, `--leak-file`, `--acronyms`, links, anchors, Mermaid, SVG, names, badge/quiz-line count) and `riskcheck.py` are the checks. One light model review (no web) follows when it is triggered. `/repo-audit` still uses the stricter per-chunk passes below when the user asks for a deep review.

---

## A. Notes — what a good note has (self-check while writing)

- [ ] Section order and rules of `master-prompt.md` §6 (Jargon → Topics → Deep Dive → Examples → Code → Related Concepts).
- [ ] Every key phrase of the transcript is present (`--keys`).
- [ ] Jargon: official definition + simple words + analogy; acronyms expanded; B1 English.
- [ ] One Mermaid `flowchart TD` per major topic; no `( ) < > "` in edge labels.
- [ ] Modern Best Practice blocks: "Lecture says / Industry today" quote, real tools, the why, a table or code.
- [ ] Every corrected claim: `⚠️ **Correction:**` badge + `**Lecture wording (for the quiz):**` line, and the wrong wording nowhere else (`--leak-file`).
- [ ] Every fact you added is correct (verified once online, Phase 1); code examples were run and their output pasted.
- [ ] Often-missed parts and a "done enough when…" checklist; summary table with a `✅ Modern best practice` column; 2+ SVGs embedded.

## B. Notes — final deep check

Replaced by the scripted checks and the single review described at the top.

## D. Internet verification (time-sensitive note facts)

- [ ] List every **time-sensitive** fact you added or changed: standard editions (OWASP, ASVS, ISO, WCAG, OpenAPI, Scrum Guide…), laws and deadlines (GDPR, EAA, CRA…), tool and runtime versions and behavior (Node.js LTS lines, npm, Express, GitHub Actions…), statistics, RFC numbers.
- [ ] Check each one against a **primary source** (the standard's own site, official docs, the RFC, the law's official page) with WebSearch, and read the page (WebFetch or the web-fetch agent) when the search result is not clear. Not blogs or opinion posts.
- [ ] Fix anything that is wrong or outdated in the note.
- [ ] Name the source next to the fact (or in the report). Anything you could not verify is hedged or listed as "not verified" — never presented as verified.
- [ ] Never add a tool, version or statistic you could not verify.
