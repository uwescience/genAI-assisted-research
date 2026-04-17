---
title: "The Fundamental Tension: Stochasticity vs. Reproducibility"
description: "Science demands reproducibility; LLMs are stochastic. This episode establishes why this tension is real, why it cannot be wished away, and how to navigate it practically through version control and artifact-focused thinking."
label: "the-fundamental-tension"
tags: [stabilizing, reproducibility]

options:
  teaching: 45
  exercises: 15
  day: 4
  slot: morning
  audience: intermediate

  objectives:
    - "Explain why AI-assisted research processes are not reproducible even when the resulting artifacts can be"
    - "Distinguish between the reproducibility of the AI conversation (non-reproducible) and the committed code artifact (reproducible)"
    - "Apply version control and dependency pinning practices that establish a reproducible record of AI-assisted work"

  questions:
    - "If someone runs your AI-assisted analysis tomorrow with a different model version, will they get the same result?"
    - "What IS the reproducible record in an AI-assisted project — the prompts, or the code?"

  keypoints:
    - "The AI conversation is not reproducible — the committed, tested code artifact is"
    - "The git repo is your reproducible record; pin dependencies alongside AI-generated code as part of that record"
    - "Model drift is real: today's prompt may produce different code from a future model version — capture outputs, not just prompts"

  prerequisites:
    - "verification-and-testing"
    - "version-control-as-safety-net"

  capstone_dependency: false
  stability_tier: "stabilizing"
---

:::::: questions
- If someone runs your AI-assisted analysis tomorrow with a different model version, will they get the same result?
- What IS the reproducible record in an AI-assisted project — the prompts, or the code?
::::::

:::::: objectives
- Explain why AI-assisted research processes are not reproducible even when the resulting artifacts can be
- Distinguish between the reproducibility of the AI conversation (non-reproducible) and the committed code artifact (reproducible)
- Apply version control and dependency pinning practices that establish a reproducible record of AI-assisted work
::::::

<!-- Episode content placeholder — filled by swc-repo-scaffold -->

:::::: keypoints
- The AI conversation is not reproducible — the committed, tested code artifact is
- The git repo is your reproducible record; pin dependencies alongside AI-generated code as part of that record
- Model drift is real: today's prompt may produce different code from a future model version — capture outputs, not just prompts
::::::
