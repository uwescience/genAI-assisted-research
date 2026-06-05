# Workshop Plan
Gen-AI Assisted Scientific Software Research Development — Part 1

Generated: 2026-04-24

---

## Quick-View Schedule

| Time | Day 1: Foundations & First Steps | Day 2: Context Engineering & When Not to Use AI | Day 3: Reproducibility & Responsible Use |
|---|---|---|---|
| 09:00 | How LLMs Actually Work (60 min) | Why Context is Everything (60 min) | The Fundamental Tension (60 min) |
| 10:00 | *☕ break (30 min)* | *☕ break (30 min)* | *☕ break (30 min)* |
| 10:30 | The Landscape of AI Coding Tools (60 min) | Prompting Techniques (60 min) | Process vs. Output Reproducibility (60 min) |
| 11:30 | Understanding What the AI Can See (60 min) | Things to Watch Out For (60 min) | Data Privacy & Institutional Compliance (60 min) |
| 12:30 | *☕ break (30 min)* | *☕ break (30 min)* | *☕ break (30 min)* |
| 13:00 | END | END | END |

**Note:** Each day is 4 hours (09:00–13:00) with 60 min breaks, yielding 180 min usable time per day.

---

## Event Parameters

**Duration:** 3 days × 4 hours/day  
**Audience:** Intermediate  
**Workshop type:** genAI — exercises use acceptance criteria; see genai-teaching-reference.md Section 2  
**Content shelf life:** tool-specific details (model names, API endpoints, pricing) should be reviewed before each delivery — see genai-teaching-reference.md Section 5  
**Capstone:** No  
**Topic inventory:** outline/topic-inventory.md  
**Series context:** Part 2 will cover customizing LLMs (fine-tuning, RAG, local models) to address limitations participants encounter after Part 1. Topics that belong to Part 2 should be cut here or demoted to mention-only.

---

## Entry Requirements

**Assumed skills:**
- `basic-python` — can read and run a script; understands functions and loops
- `command-line-basics` — navigate directories, run commands in a terminal
- `git-basics` — commit, push, pull; understand what a repo is
- `scientific-python` — numpy, pandas, matplotlib at a basic level
- `jupyter-notebooks` — can open, run, and edit a notebook
- `any-ai-tool-experience` — has used a chat AI interface at least once

**Episodes affected by assumed skills:**
- Episodes on version control and debugging: time reduced by ~25% (no Git/command-line setup needed)
- Episodes do not teach basic Python or scientific Python from scratch

**Not assumed:**
- `software-engineering-practices` — testing, code review, dependency management

**Episodes affected:**
- Verification and testing episode: includes setup time for testing frameworks and concepts
- CI as reproducibility guardrail: additional time allocated for CI/CD introduction

---

## Time Budget

**Calculation:**
```
daily_breaks = 30 (morning) + 0 (lunch, half-day) + 30 (afternoon) = 60 min
usable_per_day = (4 × 60) − 60 = 180 min
total_usable = 180 × 3 = 540 min (9 hours)
```

**Allocated to episodes:** 540 min  
**Buffer:** 0 min (tight schedule — may need to adjust if pacing issues arise)

---

## Day-by-Day Schedule

| Day | Slot | Episode | Duration | File |
|---|---|---|---|---|
| 1 | Morning (1) | How LLMs Actually Work | 60 min | [01-how-llms-actually-work.md](episodes/01-how-llms-actually-work.md) |
| 1 | Morning (2) | The Landscape of AI Coding Tools | 60 min | [02-the-landscape-of-ai-coding-tools.md](episodes/02-the-landscape-of-ai-coding-tools.md) |
| 1 | Afternoon | Understanding What the AI Can and Cannot See | 60 min | [03-understanding-what-the-ai-can-and-cannot-see.md](episodes/03-understanding-what-the-ai-can-and-cannot-see.md) |
| 2 | Morning (1) | Why Context is Everything | 60 min | [04-why-context-is-everything.md](episodes/04-why-context-is-everything.md) |
| 2 | Morning (2) | Prompting Techniques That Improve Results | 60 min | [05-prompting-techniques-that-improve-results.md](episodes/05-prompting-techniques-that-improve-results.md) |
| 2 | Afternoon | Things to Watch Out For | 60 min | [06-things-to-watch-out-for.md](episodes/06-things-to-watch-out-for.md) |
| 3 | Morning (1) | The Fundamental Tension | 60 min | [07-the-fundamental-tension.md](episodes/07-the-fundamental-tension.md) |
| 3 | Morning (2) | Process Reproducibility vs. Output Reproducibility | 60 min | [08-process-reproducibility-vs-output-reproducibility.md](episodes/08-process-reproducibility-vs-output-reproducibility.md) |
| 3 | Afternoon | Data Privacy and Institutional Compliance | 60 min | [09-data-privacy-and-institutional-compliance.md](episodes/09-data-privacy-and-institutional-compliance.md) |

---

## Prerequisite Chain

1. **How LLMs Actually Work** → foundational for all other episodes
2. **The Landscape of AI Coding Tools** → informs tool selection throughout
3. **Understanding What the AI Can See** → prerequisite for Context Engineering episodes (Day 2)
4. **Why Context is Everything** → foundational for Prompting Techniques
5. **Prompting Techniques** → practical application of context principles
6. **Things to Watch Out For** → requires understanding from Days 1-2 to recognize failure modes
7. **The Fundamental Tension** → builds on stochastic nature from Day 1
8. **Process vs. Output Reproducibility** → applies tension to concrete workflows
9. **Data Privacy** → connects to "what AI can see" and responsible use

**No prerequisite gaps detected.**

---

## Workshop Arc

**Day 1: Foundations and First Steps**  
Learners understand how LLMs work (pattern matching, not reasoning), survey the tool landscape, and grasp what context the AI has access to. By end of day, they can prompt a basic AI tool and understand why outputs vary.

**Day 2: Context Engineering and When Not to Use AI**  
Learners develop skills in providing effective context and writing better prompts. The "Things to Watch Out For" episode teaches critical evaluation and when AI is not the right tool. This sets up guardrails before Day 3.

**Day 3: Reproducibility and Responsible Use**  
Learners confront the stochastic/reproducibility tension and learn strategies to maintain scientific rigor. The day ends with data privacy and institutional compliance, ensuring learners can use these tools within their institution's rules.

---

## Notes

**Tight schedule:** 540 minutes allocated across 9 episodes leaves no buffer time. If any episode runs long, consider adjusting:
- Reducing Day 1 Ep 3 (Understanding What AI Can See) to 45 min
- Combining some content into keypoints rather than full teaching

**Testing and version control:** While these topics are in the config's include list, they do not fit the 3-day time budget given the backward design goal (introduction to AI tools, not software engineering practices). They are cut with reason `time-budget` — see cut-topics.md.

**Verification emphasis:** The genAI workshop type requires evaluate-level objectives. Each episode includes concrete acceptance criteria for exercises (see episode briefs).

**Personas:** workshop-personas.md defines 4 learners across domains. Use their motivations and concerns when drafting exercise scenarios and examples.
