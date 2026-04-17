# Research: Issue #5 — Build skill: `swc-event-orchestrator`

---
**Date:** 2026-04-17
**Author:** AI Assistant
**Status:** Active
**Related Documents:** None yet

---

## Research Question

What exists in the repository that informs building the `swc-event-orchestrator` skill? Specifically: what is the plugin/skill file structure, what is the curriculum source material the skill will consume, and what is the interface contract with the downstream `swc-repo-scaffold` skill?

## Executive Summary

The repository contains a partially-built Claude Code plugin at `plugin/` with six skill stubs, all of which have empty `SKILL.md` files. The `swc-event-orchestrator` skill is one of these stubs — the directory exists at `plugin/skills/swc-event-orchestrator/SKILL.md` but the file contains only a single blank line, meaning the skill has no content yet.

The primary source material the skill will consume already exists: `topic-inventory.md` is a 625-line comprehensive topic inventory organized into 10 major areas, with a built-in "Stability Map" that categorizes topics by durability. This document explicitly names the 5-day SWC-style workshop as the primary delivery format and notes that the outline is intentionally broader than any single workshop.

The downstream dependency named in issue #5 is `swc-repo-scaffold` — its `SKILL.md` is also an empty stub. A shared asset `plugin/skills/blooms-verbs.md` (full Bloom's Revised Taxonomy verb list) lives at the top of the skills directory and is available to all skills. The episode brief output format and interface contract between `swc-event-orchestrator` and `swc-repo-scaffold` is the most important open design question.

## Scope

**What This Research Covers:**
- Plugin and skill directory structure
- Curriculum source material (topic inventory) available to the skill
- Existing shared assets in the plugin ecosystem
- Other skills in the plugin for structural patterns
- The plugin registration file (`plugin.json`)

**What This Research Does NOT Cover:**
- SWC workshop design guidelines (external — not yet in repo)
- Backward design / Understanding by Design principles (referenced in issue, not yet in repo)
- The `swc-repo-scaffold` SKILL.md content (not yet written)

## Key Findings

### Plugin and Skill File Structure

The plugin lives at `plugin/` and follows a flat structure: each skill is a subdirectory under `plugin/skills/`, and the primary skill definition is always `SKILL.md`. Supporting assets (reference documents, verb lists, etc.) live as additional files in the same directory or as shared files directly in `plugin/skills/`.

**Relevant Files:**
- `plugin/.claude-plugin/plugin.json` — Plugin registration file; currently empty
- `plugin/skills/swc-event-orchestrator/SKILL.md` — Target file to build; currently 1 blank line
- `plugin/skills/swc-repo-scaffold/SKILL.md` — Downstream dependency; currently 1 blank line
- `plugin/skills/blooms-verbs.md` — Shared asset; fully populated Bloom's Taxonomy verb list

**Plugin directory layout:**
```
plugin/
  .claude-plugin/
    plugin.json                          ← empty, needs to declare skills
  skills/
    blooms-verbs.md                      ← shared asset (fully populated)
    swc-event-orchestrator/
      SKILL.md                           ← BUILD THIS (Issue #5)
    swc-repo-scaffold/
      SKILL.md                           ← empty stub (downstream dependency)
    swc-equity-review/
      SKILL.md                           ← empty stub
      swc-pedagogy.md                    ← empty
      title-vi-reference.md              ← empty
    swc-episode-review/
      SKILL.md                           ← empty stub
    swc-digital-accessibility-review/
      SKILL.md                           ← empty stub
    swc-jupyter-book/
      SKILL.md                           ← empty stub
```

**How It Works:**
The plugin pattern is: a `SKILL.md` defines the skill's trigger condition, instructions, and workflow for the Claude Code agent. Supporting reference documents (like `blooms-verbs.md`) are placed in the skills directory and read by skills at runtime. The `plugin.json` registers the plugin with Claude Code.

### Curriculum Source Material — Topic Inventory

The primary input to `swc-event-orchestrator` exists as `topic-inventory.md`. This is a 625-line document covering the full landscape of what researchers need to know to use generative AI in scientific software development.

**Relevant File:**
- `topic-inventory.md:1-625` — Full topic inventory

**Topic Area Structure (10 major areas):**
1. Generative AI Tools and How They Work (lines ~74–130) — LLMs, landscape, tokens, tool selection, data visibility
2. Working With AI-Generated Code (lines ~132–180) — evaluate-iterate loop, verification/testing, version control, debugging, existing codebases
3. When NOT to use AI (lines ~182–203) — failure modes, knowing when to stop
4. Context Engineering (lines ~205–260) — prompting techniques, CLAUDE.md, spec-driven dev, research-plan-implement pattern, context window management
5. Retrieval-Augmented Generation (RAG) (lines ~262–295) — hallucination, knowledge cutoff, building a knowledge base, using RAG
6. AI Agents, MCP, and Tool Use (lines ~297–332) — agent components, MCP protocol, pre-built servers, permissions/security
7. Agent Skills and Plugins (lines ~334–366) — what skills are, creating domain skills, plugin ecosystem, custom plugins
8. Reproducibility in an AI-Assisted World (lines ~368–422) — stochasticity vs. reproducibility, documenting AI environment, determinism, model drift, CI
9. Responsible Use, Ethics, and Institutional Practice (lines ~424–496) — data privacy, licensing/IP, citation, bias/equity, vendor lock-in
10. Collaborative and Team Workflows (lines ~498–545) — shared context, code review with AI, team tooling, institutional memory

**Built-in Stability Map (`topic-inventory.md:33–61`):**
The inventory already classifies topics by durability:
- **Stabilizing** (teach with confidence): context engineering, version control, verification/testing, RAG concept, MCP protocol, responsible use
- **Maturing rapidly** (teach concept, hold specifics loosely): coding agents, skills/plugins, specific model names
- **Cutting edge** (mention, don't build curriculum around): multi-agent orchestration, voice/multimodal, AI-to-AI protocols, autonomous pipelines, local model deployment
- **Deprecated**: manually crafting elaborate prompt templates

**Delivery Method Context (`topic-inventory.md:608–624`):**
The document explicitly names the 5-day SWC-style workshop as the primary format, noting the curriculum is broader than any single event. Other formats (standalone seminars, self-paced Jupyter Book, office hours) are mentioned as secondary.

### Bloom's Taxonomy Asset (Shared Reference)

`plugin/skills/blooms-verbs.md` is the only fully populated asset currently in the plugin. It lists Bloom's Revised Taxonomy action verbs across all six levels (Remember, Understand, Apply, Analyze, Evaluate, Create) plus an explicit list of verbs to avoid in learning objectives.

**Relevant File:**
- `plugin/skills/blooms-verbs.md:1-74` — Full verb list

This asset is relevant to `swc-event-orchestrator` because the issue specifies that per-episode briefs output by the orchestrator must be "direct input to `swc-repo-scaffold`". Episode briefs will likely need to specify learning objectives using measurable verbs, making this taxonomy the shared vocabulary for all skills.

### Other Skills in the Ecosystem (Structural Patterns)

All six skill stubs are empty. They document the naming convention and scope of the full plugin but provide no implementation patterns to follow yet. The skill names indicate the intended workflow:

```
swc-event-orchestrator       ← Issue #5: entry point skill
    ↓ outputs episode briefs
swc-repo-scaffold            ← consumes orchestrator output (downstream)
swc-episode-review           ← reviews episode quality
swc-equity-review            ← reviews for equity/inclusion
swc-digital-accessibility-review ← reviews accessibility
swc-jupyter-book             ← renders final Jupyter Book
```

### Glossary — Shared Vocabulary

`glossary.md` defines 17 core terms with plain-language explanations and analogies. Relevant to the orchestrator: "Skill" is defined as "a recipe card that tells the AI how to do a specific kind of task", and "Plugin" as "an app you install to add new features."

**Relevant File:**
- `glossary.md:1-37` — Full glossary

## Architecture Overview

The `swc-event-orchestrator` sits at the top of a skill pipeline:

```
INPUT
  ├── topic-inventory.md  (full topic landscape)
  ├── event parameters (days, hours/day, audience level)
  └── optional: mandatory inclusions, exclusions, capstone flag

swc-event-orchestrator SKILL
  ├── reads topic inventory
  ├── applies stability map + pedagogical sequencing
  ├── fits topics into available time
  └── produces workshop plan document

OUTPUT
  ├── day-by-day schedule (topics, durations, sequencing)
  ├── cut topics list with explicit reasons
  ├── prerequisite chain across full event
  ├── per-episode briefs (formatted for swc-repo-scaffold)
  └── capstone scope + dependencies (if requested)

→ FEEDS INTO: swc-repo-scaffold (per episode)
```

## Component Interactions

The orchestrator is the entry point — it runs before any episode-level skill. Its output directly drives `swc-repo-scaffold`.

**Flow Description:**
1. User invokes `swc-event-orchestrator` with event parameters and points to `topic-inventory.md:74-545` as the topic inventory
2. Skill reads the full topic inventory and its embedded Stability Map (`topic-inventory.md:33-61`)
3. Skill applies backward design: what can learners do by end of event? Which topics serve that goal?
4. Skill fits selected topics into available time (days × hours/day), accounting for pacing and cognitive load
5. Skill produces the workshop plan, including per-episode briefs structured as input to `swc-repo-scaffold`
6. Each episode brief then becomes the input for a separate `swc-repo-scaffold` invocation

## Technical Decisions

- **Decision:** `swc-event-orchestrator` output format is not yet defined
  - **Rationale:** Issue #5 states episode brief output format must be coordinated with `swc-repo-scaffold` before finalizing either skill
  - **Trade-offs:** Both skills should be designed together; the episode brief schema is the critical interface contract

- **Decision:** Topic inventory is a markdown document, not a structured data format
  - **Rationale:** `topic-inventory.md` is human-authored prose with embedded hierarchy via markdown headings; the skill must parse this structure
  - **Trade-offs:** Flexible and readable, but the skill needs instructions for navigating the document structure

## Dependencies and Integrations

- **`topic-inventory.md`:** Primary input — the full topic inventory the skill operates on
- **`swc-repo-scaffold`:** Downstream consumer of the orchestrator's episode brief output; interface contract TBD
- **`plugin/skills/blooms-verbs.md`:** Shared vocabulary for writing measurable learning objectives in episode briefs

## Edge Cases and Constraints

- Single-day vs. multi-day events: the skill must handle both; "feasible schedule for both the specified duration" is an acceptance criterion
- Mandatory inclusions that conflict with time budget: the skill must flag these rather than silently drop topics
- Topics in the "Cutting edge" stability tier: `topic-inventory.md` explicitly marks these as "mention, don't build curriculum around"
- Capstone option: the skill must verify all capstone prerequisite threads are present in the selected episodes before including one
- Sequencing conflicts: acceptance criteria require these to be flagged explicitly, not resolved silently

## Open Questions

1. **Episode brief schema**: What exact fields does `swc-repo-scaffold` expect as input? This is the most critical design question — must be resolved before `swc-event-orchestrator` output format can be finalized.
2. **Topic inventory format contract**: Should the skill always read from `topic-inventory.md`, or accept any document in a specified format? The issue says "existing curriculum outline — specify expected format."
3. **`plugin.json` structure**: The file is empty. What registration format does Claude Code expect? This must be filled in for the plugin to be loadable.
4. **Audience-level differentiation**: The inventory does not distinguish topics by audience level (beginner/intermediate/mixed). How should the skill select and frame topics for each level?
5. **Time estimation per topic**: The inventory has no duration estimates. How should the skill estimate how long each topic takes to teach?

## References

- Files analyzed: 11 files
  - `plugin/skills/swc-event-orchestrator/SKILL.md` (empty stub — target)
  - `plugin/skills/swc-repo-scaffold/SKILL.md` (empty stub)
  - `plugin/skills/blooms-verbs.md` (shared asset — fully populated)
  - `plugin/skills/swc-equity-review/SKILL.md` (empty stub)
  - `plugin/skills/swc-equity-review/swc-pedagogy.md` (empty)
  - `plugin/skills/swc-equity-review/title-vi-reference.md` (empty)
  - `plugin/skills/swc-episode-review/SKILL.md` (empty stub)
  - `plugin/skills/swc-digital-accessibility-review/SKILL.md` (empty stub)
  - `plugin/skills/swc-jupyter-book/SKILL.md` (empty stub)
  - `plugin/.claude-plugin/plugin.json` (empty)
  - `topic-inventory.md` (625 lines — primary curriculum source)
  - `glossary.md` (17-term glossary)
  - `README.md` (minimal)

- Related GitHub issues:
  - Issue #5: build skill: swc-event-orchestrator (this issue)
