# Implementation Plan: `swc-event-orchestrator` Skill

---
**Date:** 2026-04-17
**Author:** AI Assistant
**Status:** Complete
**Related Documents:**
- [Research: Issue #5 — swc-event-orchestrator](research-issue-5-swc-event-orchestrator.md)

---

## Overview

This plan covers building the `swc-event-orchestrator` Claude Code skill — the entry-point skill in the SWC plugin that takes a full topic inventory and event parameters and produces a validated, pedagogically coherent multi-day workshop plan written to disk.

**Goal:** A working `SKILL.md` that, when invoked as a slash command, reads a `workshop-config.yaml` (created by the curriculum developer) and `topic-inventory.md`, applies pedagogical sequencing, fits the configured topics into the event's time budget, and writes a complete workshop plan plus one episode brief file per selected episode.

**Motivation:** Workshop designers currently have no structured tool to go from "here is everything we could teach" to "here is a feasible, sequenced schedule with explicit rationale for what was cut." This skill encodes that process so it can be executed consistently and reproduced across different event parameters.

---

## Current State Analysis

**Existing files:**
- `plugin/skills/swc-event-orchestrator/SKILL.md` — exists but is a single blank line; no skill content
- `plugin/skills/blooms-verbs.md` — fully populated; Bloom's Revised Taxonomy verb list across all six levels plus a "verbs to avoid" list
- `topic-inventory.md:1-625` — full curriculum source material; 10 topic areas, embedded Stability Map at lines 33–61, delivery method context at lines 608–624
- `plugin/.claude-plugin/plugin.json` — empty; not addressed in this plan (separate issue)

**Files to be created by this plan:**
- `plugin/skills/swc-event-orchestrator/episode-brief-schema.md` — canonical episode brief field definitions
- `plugin/skills/swc-event-orchestrator/workshop-config-schema.md` — canonical config file field definitions and slug derivation rules
- `plugin/skills/swc-event-orchestrator/SKILL.md` — the skill itself

**Current behavior:** The skill directory exists but cannot be invoked. No workshop plan generation is possible today.

---

## Desired End State

After implementation, the curriculum developer's workflow is:

1. Create `workshop-config.yaml` in the project root specifying event parameters and topic selections
2. Invoke `/swc-event-orchestrator`
3. The skill reads the config, confirms parameters with the user, then writes to disk:

```
workshop-config.yaml               ← created by curriculum developer before invocation
workshop/
  plan.md                          ← day-by-day schedule, prerequisite chain, cut topics
  episodes/
    01-<slug>.md                   ← one episode brief per selected episode
    02-<slug>.md
    ...
  cut-topics.md                    ← every excluded topic with explicit reason
```

If no `workshop-config.yaml` is present, the skill falls back to interactive parameter collection and prompts the developer to create one before proceeding.

**Success looks like:**
- Every selected episode has a brief file with valid YAML frontmatter and body sections
- Every cut topic appears in `plan.md` with an explicit reason
- The prerequisite chain in `plan.md` has no gaps
- Each day has a coherent arc (not a flat unordered list)
- Sequencing conflicts are flagged in `plan.md`, not silently resolved
- Capstone (if requested) lists all prerequisite thread episodes

---

## What We're NOT Doing

- [ ] Writing episode *content* (narrative, exercises, code examples) — that is `swc-repo-scaffold`'s job
- [ ] Equity review — that is `swc-equity-review`
- [ ] Accessibility review — that is `swc-digital-accessibility-review`
- [ ] Jupyter Book rendering — that is `swc-jupyter-book`
- [ ] Filling in `plugin.json` — tracked separately
- [ ] Writing the `swc-repo-scaffold` SKILL.md — tracked in issue #3

**Rationale:** The orchestrator's sole responsibility is schedule and structure. All content generation and review passes happen downstream.

---

## Implementation Approach

**Technical strategy:** A Claude Code skill is a markdown document (`SKILL.md`) that instructs the agent how to behave when the slash command is invoked. There is no executable code — the skill is a structured prompt that the agent follows. Supporting reference documents placed alongside `SKILL.md` are read by the agent at runtime.

The implementation consists of two files:
1. `plugin/skills/swc-event-orchestrator/episode-brief-schema.md` — the canonical schema definition for episode briefs, shared by this skill and `swc-repo-scaffold`
2. `plugin/skills/swc-event-orchestrator/SKILL.md` — the skill instructions

**Key architectural decisions:**

1. **Decision:** Topic selection is driven by a `workshop-config.yaml` file created by the curriculum developer before invocation
   - **Rationale:** Gives curriculum developers explicit, version-controllable control over which `####`-level topics are included, excluded, or demoted to mention-only. The LLM's role shifts from "choose topics" to "sequence and time the chosen topics" — a better division of labor
   - **Trade-offs:** Requires a pre-invocation step; mitigated by the skill generating a starter config when none is present
   - **Alternatives considered:** Inline flags (`--require`, `--exclude`) — rejected as impractical for selecting from a 60+ topic inventory; interactive selection — retained as fallback only

2. **Decision:** Topic slugs are derived mechanically from `####` heading text in `topic-inventory.md`
   - **Rationale:** Avoids maintaining a separate slug registry; the derivation rule (lowercase, spaces→hyphens, strip punctuation) is deterministic and documented in `workshop-config-schema.md`
   - **Trade-offs:** Heading text changes in `topic-inventory.md` silently break existing config files; mitigated by the skill validating all config slugs against the current inventory at invocation time and reporting any that don't match
   - **Alternatives considered:** Explicit IDs added to inventory headings — deferred; adds maintenance burden to the source document

3. **Decision:** Episode briefs use format-agnostic YAML frontmatter with pedagogical metadata in an `options` block
   - **Rationale:** Both SWC Workbench and Jupyter Book 2.0 / MyST support YAML frontmatter; MyST's `options` field accepts arbitrary key-value pairs validated by templates. This avoids coupling the orchestrator to either renderer.
   - **Trade-offs:** `swc-repo-scaffold` must know which renderer is targeted to correctly use the `options` fields; the orchestrator does not need to know this
   - **Alternatives considered:** Separate schemas per format — rejected because it would require the orchestrator to branch on output format, adding complexity with no benefit at this stage

2. **Decision:** Output is written to disk at `workshop/` relative to the project root
   - **Rationale:** Downstream skills (`swc-repo-scaffold`) need to read these files programmatically; conversation output cannot be reliably consumed by subsequent skill invocations
   - **Trade-offs:** The skill has file-write side effects; users should understand the `workshop/` directory will be created/overwritten on each run

3. **Decision:** Invocation is a slash command `/swc-event-orchestrator` with interactive parameter collection
   - **Rationale:** Slash commands are the standard invocation pattern for Claude Code skills; interactive collection prevents silent defaults and ensures the user has explicitly confirmed event parameters before file writes begin
   - **Trade-offs:** Slightly more friction than a single-line invocation with all flags inline; mitigated by accepting optional inline arguments

4. **Decision:** Workshop purpose and series context are expressed as free-text fields in the config, not as structured metadata
   - **Rationale:** The purpose of a workshop is inherently narrative; forcing it into structured fields (e.g., topic tags or checkboxes) would lose the nuance that makes it useful for backward design. The LLM can reason semantically from a well-written purpose description.
   - **Trade-offs:** Semantic matching of `out_of_scope` against topic content is judgment-based, not deterministic; facilitators should review `cut-topics.md` to verify scope cuts are correct
   - **Alternatives considered:** A controlled vocabulary of "workshop types" — rejected as too rigid for a diverse research audience

5. **Decision:** Time estimation uses fixed per-topic-type defaults: concept episodes 45 min teaching + 15 min exercises; applied/hands-on episodes 30 min teaching + 30 min exercises
   - **Rationale:** `topic-inventory.md` has no duration data; fixed defaults give the skill a basis for fitting topics into a schedule without requiring per-topic annotation of the source document
   - **Trade-offs:** Defaults may not match actual facilitation pace; the skill should state its assumptions explicitly in `plan.md` so facilitators can adjust

---

## Implementation Phases

### Phase 1: Write the Episode Brief Schema Reference

**Objective:** Produce a canonical, human-readable schema document that defines every field in an episode brief file. This document is read by both `swc-event-orchestrator` (to know what to write) and will be read by `swc-repo-scaffold` (to know what to consume). Agreeing on this schema before writing either SKILL.md is the critical interface contract.

**Tasks:**

- [x] Create `plugin/skills/swc-event-orchestrator/episode-brief-schema.md` with the following content:

  **YAML frontmatter fields (all episode brief files):**

  ```yaml
  ---
  title: "Human-readable episode title"           # required; string
  description: "1–2 sentence episode summary"     # required; string ≤500 chars
  label: "episode-slug"                           # required; lowercase-hyphenated, unique across workshop
  tags: [stability-tier, topic-area-slug]         # required; from controlled vocabulary below

  options:
    teaching: 45          # required; integer minutes of instruction
    exercises: 15         # required; integer minutes of hands-on practice
    day: 2                # required; integer 1–N
    slot: "morning"       # required; "morning" | "afternoon"
    audience: "beginner"  # required; "beginner" | "intermediate" | "mixed"

    objectives:           # required; 2–4 items; each must open with a Bloom's action verb
      - "Apply the evaluate-iterate loop to review AI-generated code"
      - "Write tests for AI-generated functions"

    questions:            # required; 2–3 items; priming questions displayed at episode start
      - "How do you know if AI-generated code is correct?"
      - "What makes testing more important when code is AI-generated?"

    keypoints:            # required; 2–4 items; displayed at episode end
      - "Your scientific judgment is the quality gate, not the AI's confidence"
      - "Test AI code because you don't know where it cut corners"

    prerequisites:        # optional; list of episode labels that must precede this one
      - "version-control-as-safety-net"

    capstone_dependency: false   # required; boolean — is this episode required for the capstone?
    stability_tier: "stabilizing"  # required; one of: stabilizing | maturing | cutting-edge
  ---
  ```

  **Controlled vocabulary for `tags`:**
  - Stability tiers: `stabilizing`, `maturing`, `cutting-edge`
  - Topic area slugs (from `topic-inventory.md`): `genai-tools`, `working-with-ai-code`, `when-not-to-use-ai`, `context-engineering`, `rag`, `agents-mcp`, `skills-plugins`, `reproducibility`, `responsible-use`, `team-workflows`

  **Body sections (after frontmatter):**

  The brief body uses fenced divs compatible with both SWC Workbench and MyST:
  ```markdown
  :::::: questions
  - [from options.questions above]
  ::::::

  :::::: objectives
  - [from options.objectives above]
  ::::::

  <!-- Episode content placeholder — filled by swc-repo-scaffold -->

  :::::: keypoints
  - [from options.keypoints above]
  ::::::
  ```

- [x] Verify the file is readable and complete

- [x] Create `plugin/skills/swc-event-orchestrator/workshop-config-schema.md` with the following content:

  **Slug derivation rule:**
  Slugs are derived from `####` heading text in `topic-inventory.md`:
  1. Lowercase the full heading text
  2. Replace spaces and `/` with hyphens
  3. Strip all other punctuation (commas, apostrophes, parentheses, etc.)
  4. Collapse consecutive hyphens to one

  Example: `#### Tokens, cost, and practical economics` → `tokens-cost-and-practical-economics`

  A `###` section slug (e.g., `rag`, `context-engineering`) applied to `exclude` or `mention_only` targets all `####` headings beneath that section.

  **Full annotated example `workshop-config.yaml`:**

  ```yaml
  # workshop-config.yaml — place in project root before invoking /swc-event-orchestrator

  event:
    days: 5                  # required; total event duration in days
    hours_per_day: 6         # required; scheduled hours per day (including breaks)
    audience: beginner       # required; beginner | intermediate | mixed
    capstone: false          # optional; default false
    topic_inventory: topic-inventory.md  # optional; default "topic-inventory.md"
    breaks:                  # optional; defaults: morning 30, lunch 60, afternoon 30
      morning: 30            # mid-morning break in minutes
      lunch: 60              # midday break in minutes; skipped automatically if hours_per_day ≤ 4
      afternoon: 30          # mid-afternoon break in minutes

  topics:
    # include: list of #### slugs to treat as candidates.
    # If present, ONLY these slugs are candidates (plus stability filter still applies).
    # If absent, ALL #### topics are candidates (minus exclude list).
    include:
      - how-llms-actually-work
      - landscape-of-ai-coding-tools
      - tokens-cost-and-practical-economics
      - evaluate-iterate-loop
      - verification-and-testing
      - version-control-as-safety-net
      - debugging-and-error-interpretation
      - why-context-is-everything
      - prompting-techniques
      - project-level-context-documents
      - the-research-plan-implement-pattern

    # exclude: always cut these topics. Accepts #### slugs or ### section slugs.
    exclude:
      - rag                              # entire ### section
      - vendor-lockin-and-portability
      - knowing-when-to-stop

    # mention_only: include as a keypoint in a related episode, not as a standalone episode.
    mention_only:
      - multi-agent-orchestration
      - local-model-deployment-for-individual-researchers

  entry_requirements:
    assumed:
      - basic-python
      - command-line-basics
      - git-basics
    not_assumed:
      - any-ai-tool-experience
      - software-engineering-practices
  ```

  **Field reference:**

  | Field | Required | Type | Notes |
  |---|---|---|---|
  | `event.days` | yes | integer | Total event days |
  | `event.hours_per_day` | yes | integer | Instructional hours per day |
  | `event.audience` | yes | enum | `beginner` \| `intermediate` \| `mixed` |
  | `event.capstone` | no | boolean | Default `false` |
  | `event.topic_inventory` | no | path | Default `topic-inventory.md` |
  | `topics.include` | no | slug list | If absent, all topics are candidates |
  | `topics.exclude` | no | slug list | Overrides include; accepts `###` or `####` slugs |
  | `topics.mention_only` | no | slug list | Demotes to keypoint mention; accepts `###` or `####` slugs |
  | `event.purpose.summary` | no | string | Backward design goal; replaces generic question in step 6 |
  | `event.purpose.series_context` | no | string | Series framing; noted in `plan.md` for facilitators |
  | `event.purpose.out_of_scope` | no | string | Topics matching this description cut with reason `scope-part-2` |
  | `event.breaks.morning` | no | integer (min) | Default 30; mid-morning break |
  | `event.breaks.lunch` | no | integer (min) | Default 60; skipped if `hours_per_day` ≤ 4 |
  | `event.breaks.afternoon` | no | integer (min) | Default 30; mid-afternoon break |
  | `entry_requirements.assumed` | no | vocab list | Skills participants arrive with; affects pruning and time estimates |
  | `entry_requirements.not_assumed` | no | vocab list | Explicit flags for skills that might otherwise be silently assumed |

  **Entry requirements — controlled vocabulary:**

  ```yaml
  entry_requirements:
    # assumed: participants arrive with these skills.
    # The skill will shorten or demote episodes whose primary purpose
    # is teaching these foundations, and will reduce time estimates
    # for episodes that merely build on them.
    assumed:
      - basic-python             # can read and run a script; understands functions and loops
      - command-line-basics      # navigate directories, run commands in a terminal
      - git-basics               # commit, push, pull; understand what a repo is
      - scientific-python        # numpy, pandas, matplotlib at a basic level
      - jupyter-notebooks        # can open, run, and edit a notebook
      - any-ai-tool-experience   # has used a chat interface (ChatGPT, Claude, etc.)
      - software-engineering-practices  # testing, code review, dependency management

    # not_assumed: explicit flags for things that might otherwise be silently assumed.
    # Optional but useful for surface-level assumptions the LLM might make.
    not_assumed:
      - any-ai-tool-experience
      - git-basics
  ```

  **How entry requirements affect skill behavior:**
  - An episode whose *primary purpose* is teaching an assumed skill → demoted to `mention-only` or cut (same as `mention_only` in `topics`)
  - An episode that *builds on* an assumed skill → teaching time estimate reduced by ~25%; setup scaffolding removed from episode brief
  - A skill in `not_assumed` → the skill adds a note in `plan.md` flagging that this foundational topic needs explicit setup time; related episodes get their time estimates increased

- [x] Verify both schema files exist and are complete

**Verification:**
- [x] `plugin/skills/swc-event-orchestrator/episode-brief-schema.md` exists and contains the full schema with all fields documented
- [x] `plugin/skills/swc-event-orchestrator/workshop-config-schema.md` exists and contains slug derivation rule, annotated example, and field reference table

---

### Phase 2: Write the SKILL.md

**Objective:** Write the complete `plugin/skills/swc-event-orchestrator/SKILL.md` that instructs the Claude Code agent how to execute the workshop planning process when `/swc-event-orchestrator` is invoked.

**Tasks:**

- [x] Write `plugin/skills/swc-event-orchestrator/SKILL.md` with the following sections:

  **Section 1 — Skill metadata and trigger:**
  ```markdown
  # Skill: swc-event-orchestrator

  **Trigger:** This skill runs when the user invokes `/swc-event-orchestrator`.

  **Purpose:** Takes a full topic inventory and event parameters and produces a
  validated, pedagogically coherent multi-day workshop plan written to disk.
  This is the entry-point skill — it runs before any episode-level skills.
  ```

  **Section 2 — Input parameter collection:**

  On invocation, the skill checks for `workshop-config.yaml` in the project root:

  - **If found:** Read and parse it. Display a summary of the event parameters and topic selections to the user and ask for confirmation before writing any files.
  - **If not found:** Inform the user that no `workshop-config.yaml` was found. Collect event parameters interactively (`days`, `hours_per_day`, `audience`, `capstone`). After collecting them, generate a starter `workshop-config.yaml` with all `####` topic slugs from the inventory listed under `topics.include` (all checked by default), write it to the project root, and ask the user to review and edit it before re-invoking the skill. Do not proceed to plan generation without a config file.

  The config file is the contract between the curriculum developer and the skill. The skill never silently infers topic selections.

  **Section 3 — Workflow steps:**

  The skill instructs the agent to execute these steps in order:

  1. **Read source material**
     - Read `workshop-config.yaml` (already confirmed present before this step)
     - Read the topic inventory at the path specified in config (default: `topic-inventory.md`)
     - Read `plugin/skills/blooms-verbs.md` for learning objective verb vocabulary
     - Read `plugin/skills/swc-event-orchestrator/episode-brief-schema.md` for output format
     - Read `plugin/skills/swc-event-orchestrator/workshop-config-schema.md` for slug derivation rules

  1a. **Validate config slugs**
     - Derive the full list of valid `####` slugs from the topic inventory using the slug derivation rule
     - Check every slug in `topics.include`, `topics.exclude`, and `topics.mention_only` against that list
     - If any slug is unrecognized: halt, report the unrecognized slugs with the closest valid matches, and ask the user to correct `workshop-config.yaml` before proceeding
     - If `topics.include` is absent: treat all `####` slugs not in `exclude` or `mention_only` as candidates

  2. **Compute time budget**
     - Read break durations from config; apply defaults if absent: `morning: 30, lunch: 60, afternoon: 30`
     - If `hours_per_day` ≤ 4: set `lunch: 0` regardless of config value (half-day events have no lunch break)
     - Daily break total = `morning + lunch + afternoon`
     - Usable minutes per day = `(hours_per_day × 60) − daily break total`
     - Total usable minutes = `usable minutes per day × days`
     - State the full budget calculation explicitly in `workshop/plan.md` (scheduled time, break deductions, usable time) so facilitators can verify
     - Apply default episode durations: concept episode = 60 min total (45 teaching + 15 exercises); applied episode = 60 min total (30 teaching + 30 exercises); adjust episode estimates up or down based on entry requirements (step 3)

  3. **Apply entry requirements**
     - For each skill in `entry_requirements.assumed`:
       - Identify any `####` episode whose *primary purpose* is teaching that skill → demote to `candidate: mention-only` (same effect as listing it in `topics.mention_only`)
       - Identify any `####` episode that *builds on* that skill → flag for reduced time estimate (~25% reduction applied in step 2 budget calculation) and note removal of setup scaffolding in the episode brief
     - For each skill in `entry_requirements.not_assumed`:
       - Identify related episodes → flag for increased time estimate; add a note in `workshop/plan.md` that foundational setup time is required
     - Record all entry-requirement-driven decisions in `workshop/plan.md` under an "Entry Requirements" section for facilitator review

  4. **Apply config selections**
     - Start from the validated candidate list (from step 1a), modified by entry requirement demotions in step 3
     - Force `candidate: cut` on every slug in `topics.exclude`
     - Force `candidate: mention-only` on every slug in `topics.mention_only`
     - Remaining candidates: apply stability filter below

  5. **Apply stability filter to remaining candidates**
     - "cutting-edge" topics not already forced to `include` → downgrade to `candidate: mention-only`
     - "stabilizing" topics → `candidate: include`
     - "maturing" topics → `candidate: include-concept-only`

  6. **Apply backward design**
     - Starting from: "What should participants be able to do by the end of this event?"
     - Select episodes that serve that goal within the time budget
     - Prioritize: stabilizing > maturing > cutting-edge
     - Prioritize: hands-on applicability for the stated audience level

  7. **Build prerequisite chain**
     - For each selected episode, identify its prerequisites
     - Verify all prerequisites are either: (a) in the selected episode list, or (b) listed as entry requirements
     - Flag any prerequisite gap explicitly — do not silently reorder to patch it

  8. **Sequence episodes into days**
     - Each day should have a coherent arc: opening concept → applied practice → synthesis
     - No day should be a flat list of unrelated topics
     - Flag any sequencing conflict explicitly

  9. **Capstone (if requested)**
     - Identify which selected episodes are required for the capstone
     - Verify all capstone prerequisite threads are present
     - Flag missing threads explicitly; do not silently include extra episodes to compensate

  10. **Write output files**
     - Create `workshop/` directory if it does not exist
     - Write `workshop/plan.md` (see spec below)
     - Write one `workshop/episodes/NN-<label>.md` per selected episode (see schema)
     - Write `workshop/cut-topics.md` (see spec below)

  **Section 4 — Output file specifications:**

  **`workshop/plan.md` must contain:**
  - Event parameters summary (days, hours/day, audience, capstone flag)
  - Entry requirements summary: assumed skills, not-assumed skills, and any episodes affected by these (demoted, time-adjusted, or flagged for extra setup time)
  - Time budget calculation (total minutes, usable minutes, minutes allocated)
  - Day-by-day schedule table: day, slot, episode title, duration, episode file link
  - Prerequisite chain: ordered list of prerequisite dependencies across all episodes
  - Sequencing conflicts (if any): explicit flag with description
  - Capstone section (if requested): scope, required threads, dependency list

  **`workshop/cut-topics.md` must contain:**
  - Table: topic name | reason for cut | stability tier | could be added if... 
  - Every topic from the inventory that was NOT selected must appear here
  - Reason must be one of: `time-budget`, `audience-level`, `stability-tier`, `explicitly-excluded`, `entry-requirement`, `prerequisite-missing`, `sequencing-conflict`, `scope-part-2`

  **Episode brief files (`workshop/episodes/NN-<label>.md`):**
  - Named `NN-<label>.md` where `NN` is zero-padded sequence number (01, 02, ...)
  - Content follows the schema defined in `episode-brief-schema.md` exactly
  - Objectives must use Bloom's action verbs from `blooms-verbs.md`; avoid verbs from the "verbs to avoid" list

  **Section 5 — Constraints and edge cases:**
  - If mandatory inclusions exceed the time budget: halt, report the conflict, and ask the user to resolve it before proceeding
  - If a prerequisite gap cannot be resolved: flag it in `plan.md` under "Sequencing conflicts" and proceed; do not silently reorder
  - Stability tier "cutting-edge": include as a brief mention within a related episode's keypoints, not as a standalone episode, unless explicitly required
  - Audience `mixed`: select at beginner level by default; note intermediate extensions in episode brief `description` field

**Verification:**
- [x] `plugin/skills/swc-event-orchestrator/SKILL.md` exists and is non-empty
- [x] File contains all five sections: metadata/trigger, input parameters, workflow steps, output file specs, constraints
- [x] Workflow steps reference `topic-inventory.md`, `blooms-verbs.md`, and `episode-brief-schema.md` by path

---

## Success Criteria

### Automated Verification

- [ ] File exists: `plugin/skills/swc-event-orchestrator/SKILL.md` (non-empty)
- [ ] File exists: `plugin/skills/swc-event-orchestrator/episode-brief-schema.md` (non-empty)
- [ ] File exists: `plugin/skills/swc-event-orchestrator/workshop-config-schema.md` (non-empty)
- [ ] `SKILL.md` references `blooms-verbs.md`: `grep -l "blooms-verbs" plugin/skills/swc-event-orchestrator/SKILL.md`
- [ ] `SKILL.md` references `episode-brief-schema.md`: `grep -l "episode-brief-schema" plugin/skills/swc-event-orchestrator/SKILL.md`
- [ ] `SKILL.md` references `workshop-config-schema.md`: `grep -l "workshop-config-schema" plugin/skills/swc-event-orchestrator/SKILL.md`
- [ ] `SKILL.md` references `workshop-config.yaml`: `grep -l "workshop-config.yaml" plugin/skills/swc-event-orchestrator/SKILL.md`
- [ ] `SKILL.md` references `topic-inventory.md`: `grep -l "topic-inventory" plugin/skills/swc-event-orchestrator/SKILL.md`
- [ ] `SKILL.md` contains slash command trigger: `grep -l "swc-event-orchestrator" plugin/skills/swc-event-orchestrator/SKILL.md`
- [ ] Episode brief schema contains all required fields: `grep -c "teaching\|exercises\|objectives\|keypoints\|prerequisites\|stability_tier" plugin/skills/swc-event-orchestrator/episode-brief-schema.md` returns ≥ 6
- [ ] Config schema contains slug derivation rule: `grep -l "slug derivation" plugin/skills/swc-event-orchestrator/workshop-config-schema.md`
- [ ] Config schema contains entry requirements vocabulary: `grep -l "entry_requirements" plugin/skills/swc-event-orchestrator/workshop-config-schema.md`

### Manual Verification

- [ ] Invoke `/swc-event-orchestrator` without `workshop-config.yaml` present; skill reports the missing file, collects parameters interactively, writes a starter config with all topic slugs included, and halts — it does NOT write `workshop/` output on this first run
- [ ] Edit the generated starter config to exclude a full `###` section (e.g., `rag`); re-invoke; skill confirms the config contents before writing
- [ ] Invoke with a valid `workshop-config.yaml`: 2 days, 6 hours/day, beginner audience, no capstone; skill confirms parameters before writing
- [ ] After confirmation, `workshop/plan.md` is written to disk with day-by-day schedule
- [ ] `workshop/episodes/` directory contains one `.md` file per selected episode
- [ ] Each episode file has valid YAML frontmatter with all required fields from schema
- [ ] Each episode's `objectives` list uses only action verbs present in `blooms-verbs.md`
- [ ] `workshop/cut-topics.md` exists and every topic not in the schedule appears with an explicit reason
- [ ] Run again with `--days 1`; output is a coherent single-day schedule (not just the first N episodes of the 2-day run)
- [ ] Run with a `--require` topic that exceeds the time budget; skill halts and reports the conflict rather than silently dropping it

---

## Testing Strategy

**Manual testing scenarios:**

- [ ] No config file present: verifies starter config is generated with all slugs and skill halts before writing `workshop/`
- [ ] Invalid slug in config: verifies skill halts with helpful message naming the unrecognized slug and closest valid match
- [ ] Minimal event: config with 1 day, 4 hours, beginner, small `include` list — verifies time budget math works at small scale
- [ ] Full event: config with 5 days, 6 hours, mixed, full `include` list — verifies complete schedule fits within budget
- [ ] Section-level exclusion: `exclude: [rag]` — verifies all `####` slugs beneath `### RAG` are cut and appear in `cut-topics.md`
- [ ] `mention_only`: a cutting-edge topic in `mention_only` appears as a keypoint in a related episode, not as its own episode file
- [ ] Entry requirements: config with `git-basics` assumed and `any-ai-tool-experience` not_assumed — verify time estimates and `plan.md` entry requirements section reflect both
- [ ] Capstone: config with `capstone: true`, 3 days — verifies prerequisite thread check runs and any missing threads are flagged
- [ ] Entry requirements — assumed: config with `git-basics` in `assumed`; verify `version-control-as-safety-net` episode is either demoted to mention-only or carries a reduced time estimate, and that `plan.md` documents the reason
- [ ] Entry requirements — not_assumed: config with `git-basics` in `not_assumed`; verify related episodes show increased time estimates and `plan.md` flags the need for setup time
- [ ] Entry requirements — unrecognized value: config with an unknown value (e.g., `advanced-statistics`) in `assumed`; verify skill halts and reports the unrecognized term with the list of valid vocabulary

**No automated test suite** is applicable here — the deliverable is a markdown skill document, not executable code. Verification is by inspection and manual invocation.

---

## Edge Cases and Error Handling

1. **Case:** `workshop-config.yaml` is absent on first invocation
   - **Expected behavior:** Skill collects event parameters interactively, generates a starter `workshop-config.yaml` with every `####` slug listed under `topics.include`, writes it to the project root, and stops — asking the developer to review and edit before re-invoking
   - **Implementation:** Stated in SKILL.md Section 2

2. **Case:** Config contains an unrecognized slug (e.g., heading text changed in inventory)
   - **Expected behavior:** Skill halts before writing any files, reports each unrecognized slug with the closest valid match from the current inventory, and asks the user to correct `workshop-config.yaml`
   - **Implementation:** Stated in SKILL.md workflow step 1a

3. **Case:** Unrecognized value in `entry_requirements.assumed` or `not_assumed`
   - **Expected behavior:** Skill halts before writing any files, reports the unrecognized term, and lists the full controlled vocabulary from `workshop-config-schema.md`
   - **Implementation:** Stated in SKILL.md workflow step 3 (entry requirements validation mirrors slug validation in step 1a)

4. **Case:** Mandatory inclusions exceed time budget
   - **Expected behavior:** Skill halts before writing any files, reports which inclusions conflict with budget, asks user to remove inclusions or increase event duration
   - **Implementation:** Stated explicitly in SKILL.md Section 5 constraints

2. **Case:** Prerequisite for a selected episode is not in the selected set and not an entry requirement
   - **Expected behavior:** Flag explicitly in `plan.md` "Sequencing conflicts" section; proceed with writing all other output
   - **Implementation:** Stated explicitly in SKILL.md Section 5 constraints

3. **Case:** Cutting-edge topic in the `--require` list
   - **Expected behavior:** Include it; label it `stability_tier: cutting-edge` in the brief; add a note in `plan.md` that this topic is explicitly required despite its stability tier
   - **Implementation:** Stability filter step in workflow explicitly notes that `--require` overrides stability tier

4. **Case:** `workshop/` directory already exists from a previous run
   - **Expected behavior:** Overwrite files; do not append or merge with prior output
   - **Implementation:** Stated in workflow step 9

---

## Risk Assessment

1. **Risk:** Skill instructions are ambiguous enough that different Claude invocations produce structurally inconsistent output
   - **Likelihood:** Medium
   - **Impact:** High — downstream `swc-repo-scaffold` cannot reliably consume inconsistent briefs
   - **Mitigation:** Schema reference document (`episode-brief-schema.md`) is the single source of truth; SKILL.md instructs the agent to read it before writing any output

2. **Risk:** Time budget math is wrong for edge cases (e.g., half-day events, 8-hour days)
   - **Likelihood:** Low
   - **Impact:** Medium — schedule is infeasible but won't break downstream skills
   - **Mitigation:** `plan.md` states the time budget calculation explicitly; facilitator can catch and correct before passing to `swc-repo-scaffold`

---

## References

**Research Documents:**
- [Research: Issue #5 — swc-event-orchestrator](research-issue-5-swc-event-orchestrator.md)

**Files Analyzed:**
- `topic-inventory.md` — primary curriculum source (625 lines)
- `plugin/skills/blooms-verbs.md` — shared Bloom's taxonomy asset
- `plugin/skills/swc-event-orchestrator/SKILL.md` — target file (currently empty)
- `plugin/skills/swc-event-orchestrator/episode-brief-schema.md` — to be created (Phase 1)
- `plugin/skills/swc-event-orchestrator/workshop-config-schema.md` — to be created (Phase 1)
- `plugin/skills/swc-repo-scaffold/SKILL.md` — downstream consumer (currently empty)
- `plugin/.claude-plugin/plugin.json` — plugin registration (currently empty)

**External Documentation:**
- [The Carpentries Workbench: Episode Structure](https://carpentries.github.io/sandpaper-docs/instructor/episodes.html)
- [MyST Markdown: Content frontmatter options](https://mystmd.org/guide/frontmatter)

---

## Review History

### Version 1.0 — 2026-04-17
- Initial plan created
- Episode brief schema confirmed as format-agnostic YAML frontmatter with `options` block
- Output confirmed as disk-written files under `workshop/`
- Invocation confirmed as slash command `/swc-event-orchestrator`

### Version 1.1 — 2026-04-17
- Added `event.purpose` block (`summary`, `series_context`, `out_of_scope`) to config schema
- `purpose.summary` replaces generic backward design goal in SKILL.md step 6
- `purpose.out_of_scope` produces `scope-part-2` cut reason; keeps cut list self-documenting for series planning
- Added `scope-part-2` to valid cut reason vocabulary in cut-topics.md spec
- Added architectural decision documenting free-text approach to purpose fields
