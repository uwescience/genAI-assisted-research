---
title: "Process Reproducibility vs. Output Reproducibility"
description: "Concrete strategies for maintaining reproducibility: version-controlling artifacts, pinning dependencies, and documenting AI environment. Learners verify that committed code runs independently of the AI."
label: "process-reproducibility-vs-output-reproducibility"
tags: [stabilizing, reproducibility]

teaching: 40
exercises: 15

objectives:
  - "Construct a reproducible artifact from AI-assisted code by committing code, tests, and dependency specifications"
  - "Evaluate whether a repository contains sufficient information to reproduce results without the AI"
  - "Document AI tool use in a methods section following emerging journal standards"

questions:
  - "What needs to be in your Git repo for another researcher to reproduce your analysis?"
  - "How do you document AI use in a way that's honest but doesn't undermine reproducibility claims?"

keypoints:
  - "The Git repo is the reproducible record, not the AI conversation"
  - "Committed artifacts (code, tests, dependencies) must run independently of the AI"
  - "Methods sections should document AI tool, model, and approximate date—not every prompt"

options:
  day: 3
  slot: "morning"
  audience: "intermediate"
  prerequisites:
    - "the-fundamental-tension"
  capstone_dependency: false
  stability_tier: "stabilizing"
---

:::{admonition} Questions
:class: questions
- What needs to be in your Git repo for another researcher to reproduce your analysis?
- How do you document AI use in a way that's honest but doesn't undermine reproducibility claims?
:::

:::{admonition} Objectives
:class: objectives
- Construct a reproducible artifact from AI-assisted code by committing code, tests, and dependency specifications
- Evaluate whether a repository contains sufficient information to reproduce results without the AI
- Document AI tool use in a methods section following emerging journal standards
:::

:::{admonition} Prerequisites
:class: prereq
This episode assumes you have completed:
- [The Fundamental Tension](07-the-fundamental-tension.md)
:::

## Teaching Content

<!-- 40 min — Write your teaching narrative here. -->
<!-- Address each learning objective above through explanation, demonstration, or guided discussion. -->
<!-- Tip: use concrete examples drawn from the learner personas for your delivery. -->

## Exercises

:::{admonition} Challenge: [title from brief]
:class: challenge

<!-- Write a challenge that asks learners to apply the skills from this episode. -->
<!-- This should take approximately 15 minutes. -->

:::

:::{admonition} Solution
:class: solution dropdown

<!-- Solution goes here. -->

:::

:::{admonition} Key Points
:class: keypoints
- The Git repo is the reproducible record, not the AI conversation
- Committed artifacts (code, tests, dependencies) must run independently of the AI
- Methods sections should document AI tool, model, and approximate date—not every prompt
:::
