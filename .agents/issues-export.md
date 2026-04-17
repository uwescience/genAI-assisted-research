# GitHub Issues Export
Exported from uwescience/training-genAI-assisted-research — 2026-04-17
For recreation in the swc-workshop-plugin repo.

---

## Status notes

| # | Title | State | Notes |
|---|---|---|---|
| 2 | build skill: swc-equity-review | OPEN | Stub exists, not yet implemented |
| 3 | build skill: swc-episode-scaffold | CLOSED | Superseded by swc-repo-scaffold (#6) |
| 4 | build skill: swc-episode-review | OPEN | Stub exists, not yet implemented |
| 5 | build skill: swc-event-orchestrator | OPEN | **COMPLETE** — close on recreation |
| 6 | build skill: swc-repo-scaffold | OPEN | Not yet implemented |
| 7 | build skill: swc-digital-accessibility-review | OPEN | Stub exists, not yet implemented |
| — | build skill: swc-workshop-personas | not created | New — create as OPEN |
| — | build skill: swc-narrative-review | not created | New — create as OPEN |
| — | build skill: swc-instructor-guide | not created | New — create as OPEN |

---

## Issue #2 — build skill: swc-equity-review

## Skill: swc-equity-review

**Purpose:** Review draft lesson content against equity/inclusion standards

**Invoked by:** User manually (not Claude auto-trigger)

**Input:** A draft lesson section or full episode markdown

**Output:** Structured report with flagged items, passed checks, verdict

**Must check:**
- [UW Title VI language requirements](https://www.washington.edu/civilrights/prevention-and-education/title-vi-information-and-education/)
- SWC [toolkit of ideas](https://github.com/carpentries/toolkit-of-ideas/)
- Accessible language for international audience

**Out of scope:** Timing validation, Bloom's taxonomy checking (separate skills)

**Acceptance criteria:**
- Produces a complete verdict without requiring follow-up clarification questions
- Reviews a full episode without needing to be prompted to check each section separately
- Output is structured enough to act on directly without further summarization

---

## Issue #4 — build skill: swc-episode-review

# Build skill: `swc-episode-review`

## Purpose

Review a completed episode against content quality and self-containment standards. Runs after the instructor has written content into the scaffold. Produces a structured report, not inline edits.

## Input

- A completed episode `.md` file
- Optional: list of episodes that precede this one in the curriculum sequence

## Output

A structured report with: flagged issues with specific line or section references, passed checks, and a verdict of READY / NEEDS REVISION / REQUIRES SUBSTANTIAL REWORK.

## Out of scope

Equity and inclusion review, accessibility review, Jupyter Book rendering, scaffolding new episodes. Those are separate skills.

## Reference material for research phase

- [ ] Workbench episode spec: https://carpentries.github.io/sandpaper-docs/episodes.html
- [ ] SWC curriculum development handbook
- [ ] Bloom's verb list: `blooms-verbs.md`
- [ ] Adult learning / self-contained episode design principles

## Acceptance criteria

- [ ] Every concept used in the episode is either taught within it or listed as a prerequisite
- [ ] Challenge blocks are solvable using only knowledge from this episode or named prerequisites
- [ ] Learning objectives use measurable Bloom's verbs
- [ ] Keypoints map directly to objectives — no keypoint without a corresponding objective
- [ ] Timing labels are present and realistic for the content volume
- [ ] Teaching and exercises times in frontmatter are consistent with section content
- [ ] Flagged items cite specific lines or sections, not general observations
- [ ] Report produced without requiring follow-up prompting from the instructor

---

## Issue #5 — build skill: swc-event-orchestrator (COMPLETE — close on recreation)

# Build skill: `swc-event-orchestrator`

## Purpose

Takes a full topic inventory and event parameters and produces a validated, pedagogically coherent multi-day workshop plan. This is the entry point skill — it runs before any episode-level skills. Its output feeds directly into `swc-repo-scaffold`.

## Input

- Full topic inventory (existing curriculum outline — specify expected format)
- Total event duration in number of days
- Daily event duration in number of hours
- Audience level: beginner / intermediate / mixed
- Optional: mandatory inclusions, explicit exclusions, capstone yes/no

## Output

A structured day-by-day workshop plan including: selected episodes with durations and sequencing, explicit list of cut topics with reasons, prerequisite chain across the full event, and a per-episode brief formatted as direct input to `swc-repo-scaffold`. If capstone included, capstone scope and dependencies.

## Out of scope

Writing episode content, equity review, accessibility review, Jupyter Book rendering. Those are separate skills.

## Dependencies

Requires the full topic inventory as input.

## Acceptance criteria

- [x] Produces a feasible schedule for the specified duration
- [x] Every cut topic appears in output with an explicit reason
- [x] Prerequisite chain is complete — no episode uses a concept not taught earlier or listed as an entry requirement
- [x] Capstone (if included) has all prerequisite threads present in selected episodes
- [x] Episode briefs are structured as direct input to `swc-repo-scaffold`
- [x] Each day has a coherent arc, not a flat list of unrelated topics
- [x] Sequencing conflicts are flagged explicitly, not silently resolved

---

## Issue #6 — build skill: swc-repo-scaffold

# Build skill: `swc-repo-scaffold`

## Purpose

Takes the structured workshop plan output from `swc-event-orchestrator` and generates a complete, ready-to-write lesson repository in one shot. All episode shells, repo configuration, and supporting files are created with correct structure and cross-episode context intact.

## Input

- Structured workshop plan from `swc-event-orchestrator`
- Target format: Workbench or Jupyter Book 2.0 (default: Jupyter Book 2.0)
- Optional: instructor names, lesson title, GitHub org/repo name, license

## Output

A complete lesson repo directory including:

- All episode `.md` files stubbed out with correct frontmatter, questions/objectives/keypoints blocks, timed sections, challenge/solution blocks, and instructional placeholders
- `config.yaml` with correct episode order, titles, and lesson metadata (Workbench)
- `myst.yml` with project metadata if Jupyter Book 2.0 target
- `episodes/` directory with all episode files in correct sequence
- `instructors/`, `learners/`, `profiles/` directories with placeholder files (Workbench)
- `README.md` with lesson title, event duration, audience level, and setup instructions stub
- `index.md` with lesson overview, prerequisites, and schedule summary

## What this skill preserves from the orchestrator output

- Episode sequence and day structure
- Per-episode durations (teaching + exercises)
- Cross-episode prerequisite relationships — prerequisite callouts reference actual preceding episode titles, not generic placeholders
- Cut topics noted in a `NOTES.md` for instructor reference
- Capstone episode flagged as optional with dependency notes

## Out of scope

Writing instructional content, equity review, accessibility review, web rendering. Those are separate skills.

## Reference material for research phase

- [ ] Workbench episode spec: https://carpentries.github.io/sandpaper-docs/episodes.html
- [ ] Workbench repo structure: https://carpentries.github.io/sandpaper-docs/editing.html
- [ ] MyST frontmatter spec (for Jupyter Book target): https://mystmd.org/guide/frontmatter
- [ ] MyST project config (for Jupyter Book target): https://mystmd.org/guide/configuration
- [ ] Bloom's verb list: `blooms-verbs.md`

## Dependencies

- Requires `swc-event-orchestrator` output as input

## Acceptance criteria

- [ ] Repo structure is valid for stated target format and builds without errors
- [ ] All episodes from the workshop plan are present in correct sequence
- [ ] `config.yaml` / `myst.yml` episode order matches orchestrator plan
- [ ] Each episode file has valid frontmatter; teaching + exercises = duration from plan
- [ ] Prerequisite callouts reference actual preceding episode titles
- [ ] Capstone episode (if included) is marked optional with dependency notes
- [ ] Cut topics from orchestrator output appear in `NOTES.md`
- [ ] All placeholder text is instructional, not lorem ipsum
- [ ] README and index files present and populated from plan metadata

---

## Issue #7 — build skill: swc-digital-accessibility-review

# Build skill: `swc-digital-accessibility-review`

## Purpose

Reviews rendered lesson web content against UW APS 9.0 digital accessibility requirements and the WCAG 2.1 Level AA technical standard. Runs after content is written and rendered — not on source markdown. Produces a structured report with flagged issues and a compliance verdict.

Note: UW APS 9.0 compliance for academic course content is required as of April 24, 2026.

## Input

- Path or URL to rendered episode HTML (Workbench or Jupyter Book output)
- Optional: path to source `.md` file for cross-referencing fixable issues back to source

## Output

Structured report with: flagged issues citing specific elements, severity (critical / moderate / minor), suggested fix for each issue, passed checks, and a verdict of COMPLIANT / NEEDS REMEDIATION / NON-COMPLIANT.

## Out of scope

Source markdown review, equity and inclusion review, content quality review. Those are separate skills.

## Reference material for research phase

- [ ] UW APS 9.0 Digital Accessibility policy: https://policy.uw.edu/directory/aps/section-00-organization-communications-information-management/aps-9-0-digital-accessibility/
- [ ] UW IT Accessibility Standards (WCAG 2.1 AA): https://www.washington.edu/accesstech/policy-resources/standards/
- [ ] WCAG 2.1 Level AA success criteria: https://www.w3.org/TR/WCAG21/

## Notes on tooling

Consider whether this skill should invoke an automated accessibility checker (e.g. `axe`, `pa11y`) via shell injection to produce a machine scan as input context, with Claude then interpreting and prioritizing results.

## Acceptance criteria

- [ ] Checks for missing or inadequate alt text on all images and code output figures
- [ ] Checks heading hierarchy is logical and not skipped
- [ ] Checks color contrast meets WCAG 2.1 AA minimums (4.5:1 for normal text, 3:1 for large text)
- [ ] Checks all links have descriptive text (no "click here" or bare URLs)
- [ ] Checks code blocks are accessible to screen readers
- [ ] Checks any video or audio content has captions or transcripts
- [ ] Checks keyboard navigability of interactive elements
- [ ] Each flagged issue includes element reference, severity, and specific suggested fix
- [ ] Report produced without requiring follow-up prompting

---

## New issues to create (no existing issue)

### build skill: swc-workshop-personas

**Purpose:** Produces structured audience persona profiles for a specific workshop delivery. Downstream content-writing skills read these to adapt language, examples, and exercises to a particular research domain and career stage.

**Position in pipeline:** Stage 0 — runs before swc-event-orchestrator.

**Input:** Domain(s), career stage mix, technical background, institutional context.

**Output:** `workshop-personas.md` with 2–4 profiles, each specifying: name, field, career stage, Python comfort level, current AI tool usage, motivation for attending, primary concern, and what success looks like.

**Acceptance criteria:**
- [ ] Produces 2–4 profiles covering the range of likely attendees
- [ ] Each profile includes all required fields
- [ ] Profiles are specific enough to inform domain-appropriate exercise design
- [ ] Output is a standalone `workshop-personas.md` readable by other skills

---

### build skill: swc-narrative-review

**Purpose:** Reads all episode files in a completed workshop together and checks for cross-episode coherence: callbacks, foreshadowing, consistent terminology, and coherent day arcs.

**Position in pipeline:** Stage 5 — after all episodes have draft content, before equity and accessibility review.

**Input:** All episode `.md` files, `workshop/plan.md`, optional `workshop-personas.md`.

**Output:** `workshop/narrative-review.md` with flagged issues and suggested fixes.

**Acceptance criteria:**
- [ ] Identifies terminology inconsistencies across episodes
- [ ] Identifies broken or missing cross-episode callbacks
- [ ] Flags prerequisite references to content not in the schedule
- [ ] Flags days where the arc is incoherent across episodes
- [ ] Each finding includes specific episode and section reference
- [ ] Suggested fixes are flagged as suggestions, not auto-applied

---

### build skill: swc-instructor-guide

**Purpose:** Generates a complete instructor guide — timing guidance, facilitation notes, anticipated misconceptions, pacing notes, and domain adaptation guidance for a human facilitator.

**Position in pipeline:** Stage 8 — after review passes, before rendering. Can be regenerated per delivery.

**Input:** All episode files, `workshop/plan.md`, `workshop-personas.md` (strongly recommended), `workshop/cut-topics.md`.

**Output:** `instructor-guide.md` covering: workshop narrative and pedagogical intent, per-episode facilitation notes, day-level pacing guidance, anticipated questions with suggested responses, domain adaptation notes.

**Acceptance criteria:**
- [ ] Covers all selected episodes with per-episode facilitation notes
- [ ] Includes timing guidance for days with no buffer (Days 3–4 in typical 4-hour events)
- [ ] Documents what to do when running behind
- [ ] Addresses anticipated questions about cut topics
- [ ] Includes domain adaptation notes if `workshop-personas.md` is present
