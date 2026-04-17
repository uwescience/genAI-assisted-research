---
title: "Process vs. Output Reproducibility"
description: "The AI-assisted process is not reproducible; the artifacts it produces are, once committed and version-controlled. Covers documentation practices, minimum methods descriptions for publications, and the provenance chain."
label: "process-reproducibility-vs-output-reproducibility"
tags: [stabilizing, reproducibility]

options:
  teaching: 45
  exercises: 15
  day: 4
  slot: morning
  audience: intermediate

  objectives:
    - "Distinguish between the non-reproducible AI-assisted process and the reproducible artifacts it produces"
    - "Compose a minimum AI environment description suitable for a research methods section"
    - "Evaluate whether a given AI-assisted workflow meets the reproducibility standards of your research field"

  questions:
    - "What would you put in a methods section to describe your AI-assisted analysis?"
    - "What is the difference between saving your prompts and saving your code?"

  keypoints:
    - "'I used AI to help write my analysis' is not a reproducible methods description — specify model, version, and approximate date"
    - "Minimum methods description: 'Code developed with assistance from Claude Sonnet 4.6 (Anthropic, April 2026)'"
    - "Prompt logs are lab notebooks recording your reasoning process — the committed artifact is what others can run"

  prerequisites:
    - "the-fundamental-tension"

  capstone_dependency: false
  stability_tier: "stabilizing"
---

:::::: questions
- What would you put in a methods section to describe your AI-assisted analysis?
- What is the difference between saving your prompts and saving your code?
::::::

:::::: objectives
- Distinguish between the non-reproducible AI-assisted process and the reproducible artifacts it produces
- Compose a minimum AI environment description suitable for a research methods section
- Evaluate whether a given AI-assisted workflow meets the reproducibility standards of your research field
::::::

<!-- Episode content placeholder — filled by swc-repo-scaffold -->
<!-- Facilitator note: participants may be unfamiliar with dependency lock files and CI concepts — introduce briefly when the provenance chain section references them -->

:::::: keypoints
- 'I used AI to help write my analysis' is not a reproducible methods description — specify model, version, and approximate date
- Minimum methods description: 'Code developed with assistance from Claude Sonnet 4.6 (Anthropic, April 2026)'
- Prompt logs are lab notebooks recording your reasoning process — the committed artifact is what others can run
::::::
