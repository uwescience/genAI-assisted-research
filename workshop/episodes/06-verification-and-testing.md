---
title: "Verification and Testing for AI-Generated Code"
description: "Why testing is more important for AI-generated code, not less. Test-first approaches, constructing tests that target AI failure modes, and the difference between code that passes tests and code that is scientifically correct."
label: "verification-and-testing"
tags: [stabilizing, working-with-ai-code]

options:
  teaching: 30
  exercises: 30
  day: 2
  slot: afternoon
  audience: intermediate

  objectives:
    - "Construct tests for AI-generated functions before trusting them in an analysis pipeline"
    - "Design test cases that target AI-specific failure modes such as boundary conditions and implicit domain assumptions"
    - "Distinguish between code that passes automated tests and code that is scientifically valid"

  questions:
    - "Why is testing more important when code is AI-generated, not less?"
    - "What would it take for you to fully trust this function with your research data?"

  keypoints:
    - "Test AI code because you don't know where it cut corners — you no longer know your own code's weaknesses"
    - "Test-first: design test cases before asking the AI to generate code, then verify against them"
    - "Passing tests ≠ scientifically correct: tests check behavior, not domain appropriateness"

  prerequisites:
    - "the-evaluate-iterate-loop"

  capstone_dependency: false
  stability_tier: "stabilizing"
---

:::::: questions
- Why is testing more important when code is AI-generated, not less?
- What would it take for you to fully trust this function with your research data?
::::::

:::::: objectives
- Construct tests for AI-generated functions before trusting them in an analysis pipeline
- Design test cases that target AI-specific failure modes such as boundary conditions and implicit domain assumptions
- Distinguish between code that passes automated tests and code that is scientifically valid
::::::

<!-- Episode content placeholder — filled by swc-repo-scaffold -->
<!-- Facilitator note: participants may be unfamiliar with pytest/unittest — plan 10–15 min for testing concept setup before the main exercise -->

:::::: keypoints
- Test AI code because you don't know where it cut corners — you no longer know your own code's weaknesses
- Test-first: design test cases before asking the AI to generate code, then verify against them
- Passing tests ≠ scientifically correct: tests check behavior, not domain appropriateness
::::::
