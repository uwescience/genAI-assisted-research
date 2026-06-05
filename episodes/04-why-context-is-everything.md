---
title: "Why Context is Everything"
description: "The quality of AI output depends on the quality of context provided. Learners practice the 'context ladder' and verify outputs against specified constraints."
label: "why-context-is-everything"
tags: [stabilizing, context-engineering]

teaching: 40
exercises: 15

objectives:
  - "Apply the context ladder (current line → file → project → domain) to improve a prompt"
  - "Compare AI outputs from minimal versus rich context and evaluate which meets requirements"
  - "Diagnose why an AI output missed a requirement by identifying which context level was insufficient"

questions:
  - "You gave the AI a clear task, but the output is generic—what context was missing?"
  - "How is providing context to an AI similar to providing context in your research methods?"

keypoints:
  - "Same prompt, different context, dramatically different results"
  - "AI cannot infer what you haven't stated—ambiguity produces generic outputs"
  - "Scientists already know how to build context—research methodology is context engineering"

options:
  day: 2
  slot: "morning"
  audience: "intermediate"
  prerequisites:
    - "understanding-what-the-ai-can-and-cannot-see"
  capstone_dependency: false
  stability_tier: "stabilizing"
---

:::{admonition} Questions
:class: questions
- You gave the AI a clear task, but the output is generic—what context was missing?
- How is providing context to an AI similar to providing context in your research methods?
:::

:::{admonition} Objectives
:class: objectives
- Apply the context ladder (current line → file → project → domain) to improve a prompt
- Compare AI outputs from minimal versus rich context and evaluate which meets requirements
- Diagnose why an AI output missed a requirement by identifying which context level was insufficient
:::

:::{admonition} Prerequisites
:class: prereq
This episode assumes you have completed:
- [Understanding What the AI Can and Cannot See](03-understanding-what-the-ai-can-and-cannot-see.md)
:::

## Teaching Content

### Setup: A Data Loading Task

You've done this dozens of times: you have a CSV file from an instrument or data source, and you need to load it into pandas for analysis. 

In the past, you'd search Stack Overflow, find a close-enough example, adapt it to your column names, test it, debug issues, maybe search again for missing value handling. It works, but it takes time and iteration.

Today we're going to try the AI approach. You'll discover something important: **the quality of the output depends entirely on the information you provide.**

Here's the data file you'll work with:

```csv
timestamp,temp_c,humidity_pct,pressure_mb,wind_speed_ms
2024-01-15T08:00:00,-999,65,1013.2,3.4
2024-01-15T09:00:00,2.3,68,1013.0,4.1
2024-01-15T10:00:00,3.1,-999,1012.8,3.9
2024-01-15T11:00:00,150.5,72,1012.5,5.2
```

Save this as `weather_data.csv` on your machine.

### What "Working Code" Means

For this exercise, your code should:
1. Load the CSV into a pandas DataFrame
2. Handle the `-999` values (they're missing data markers, not real measurements)
3. Catch the sensor error in row 4 (150.5°C is physically implausible for Earth's surface)
4. Parse the timestamp column properly

These are the **acceptance criteria** — how you'll know if the output is actually useful.

## Exercises

:::{admonition} Challenge: How Much Context Do You Need?
:class: challenge

### Part 1: Just Give It the File (5 minutes)

Your first attempt: **Paste the CSV data above into your AI tool** and ask it to write Python code to load this into a pandas DataFrame.

That's it. No explanation, no column descriptions. Just the data and a simple request.

**Try the code it gives you.** Check against the acceptance criteria:
- Does it run?
- Does it load the data?
- What happens to the -999 values?
- What happens to the 150.5°C reading?

**Make notes:** What worked? What didn't?

### Part 2: Improve Your Prompt (5 minutes)

Look at what broke or what the AI got wrong. Now **revise your prompt** to fix those issues.

You decide what information to add. Some things you might consider:
- What do the -999 values mean?
- Are there data quality issues the AI should know about?
- Are there specific pandas features or approaches you want it to use?

**Try your revised prompt.** Test the new code against the same criteria.

**Make notes:** What did you change? Did it help?

### Part 3: Iterate Again (5 minutes — if needed)

If your code still doesn't meet all the acceptance criteria, iterate once more.

Ask yourself:
- **What did I assume the AI would know that it clearly didn't?**
- **What information about my specific data is different from "typical" weather station data?**
- **What domain knowledge do I have that the AI can't infer from the CSV alone?**

Add that context and try again.

:::

### Compare with a Partner (2 minutes)

Find a neighbor and compare:
- What did you add to your prompt between attempts?
- Which piece of context made the biggest difference?
- Did you both add the same information, or different things?
- Did you get similar code, or different approaches?

### Debrief (3 minutes)

Let's hear from a few people:
- What broke in your first attempt?
- What specific information did you add that fixed it?
- Was there anything you expected the AI to know that it clearly didn't?

:::

:::{admonition} Instructor Demo and Synthesis
:class: solution dropdown

### What You Just Experienced: The Context Ladder

When your first prompt didn't work, you likely discovered that the AI:
- Treated -999 as a valid number (because you didn't say it wasn't)
- Accepted 150.5°C as legitimate (because you didn't specify valid temperature ranges)
- Maybe didn't parse timestamps (because you didn't mention the format)

Then you added information and things improved. This is **the context ladder**.

**Level 1: Just the data**  
The AI sees the CSV structure and makes reasonable guesses. It might correctly identify this as weather data and generate basic pandas code. But it can't know what -999 means in *your* dataset, what temperature range is valid for *your* location, or what to do about sensor errors.

**Level 2: File-level context**  
When you specify "-999 means missing," the AI can use `na_values=[-999]`. This is information about how your specific file is structured.

**Level 3: Domain-level context**  
When you add "temperatures outside -50°C to 60°C are sensor errors," you give the AI your scientific judgment. The AI can't know what's physically plausible—you have to state it explicitly.

### My Progression (Live Demo)

**Attempt 1:** Just pasted the CSV and asked for pandas code.
```python
df = pd.read_csv('weather_data.csv')
```
Result: -999 shows as numbers, 150.5°C accepted as valid. ❌

**Attempt 2:** Added "-999 means missing values"
```python
df = pd.read_csv('weather_data.csv', na_values=[-999], parse_dates=['timestamp'])
```
Result: Missing values handled, but sensor error still present. ⚠️

**Attempt 3:** Added "temperature range -50 to 60°C, flag outliers as NaN"
```python
import pandas as pd
import numpy as np

df = pd.read_csv('weather_data.csv', 
                 parse_dates=['timestamp'],
                 na_values=[-999])

# Flag sensor errors
temp_mask = (df['temp_c'] < -50) | (df['temp_c'] > 60)
df.loc[temp_mask, 'temp_c'] = np.nan

print(f"Flagged {temp_mask.sum()} temperature readings as sensor errors")
```
Result: All acceptance criteria met. ✓

Your code probably looks different—maybe you gave more context upfront, or got a different pandas approach. That's fine. The skill is learning to diagnose what's missing and add it.

### The Pattern

**The AI sees only what you provide.** Each level up the ladder adds information the AI cannot infer.

This should feel familiar—in your research methods, you already specify context rigorously in data dictionaries, protocols, and methods sections. Prompting an AI is the same skill applied to a different audience.

### Diagnostic Questions for Next Time

When AI output doesn't work:
1. What did I assume it would know? (It didn't.)
2. What's different about my data vs. "typical" data? (Specify that.)
3. What would break if someone used this code on my actual files? (Add those constraints.)

:::

:::{admonition} Key Points
:class: keypoints
- Same prompt, different context, dramatically different results
- AI cannot infer what you haven't stated—ambiguity produces generic outputs
- Scientists already know how to build context—research methodology is context engineering
:::
