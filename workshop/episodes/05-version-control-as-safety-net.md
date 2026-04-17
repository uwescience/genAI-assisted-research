---
title: "Version Control as a Safety Net"
description: "How git practices — committing after review, using diffs to audit AI changes, working on branches — protect research projects from AI-induced regressions and enable confident iteration."
label: "version-control-as-safety-net"
tags: [stabilizing, working-with-ai-code]

options:
  teaching: 25
  exercises: 20
  day: 2
  slot: morning
  audience: intermediate

  objectives:
    - "Apply git workflows that protect a research project from AI-induced regressions"
    - "Use diffs to audit what an AI changed across multiple iterations"
    - "Demonstrate the practice of committing after review rather than before"

  questions:
    - "What happens if an AI makes things worse and you've already overwritten your code?"
    - "How do you track what the AI actually changed across five rounds of iteration?"

  keypoints:
    - "Commit AI-generated code after review — diffs let you see exactly what changed before it becomes permanent"
    - "Branches are your experiment containers: if the AI makes a mess, discard the branch and start fresh"
    - "Git is your undo button and your audit trail for AI-assisted work"

  prerequisites: []

  capstone_dependency: false
  stability_tier: "stabilizing"
---

:::::: questions
- What happens if an AI makes things worse and you've already overwritten your code?
- How do you track what the AI actually changed across five rounds of iteration?
::::::

:::::: objectives
- Apply git workflows that protect a research project from AI-induced regressions
- Use diffs to audit what an AI changed across multiple iterations
- Demonstrate the practice of committing after review rather than before
::::::

<!-- Episode content placeholder — filled by swc-repo-scaffold -->

:::::: keypoints
- Commit AI-generated code after review — diffs let you see exactly what changed before it becomes permanent
- Branches are your experiment containers: if the AI makes a mess, discard the branch and start fresh
- Git is your undo button and your audit trail for AI-assisted work
::::::
