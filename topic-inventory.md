# Gen-AI Assisted Scientific Software Research Development
## Comprehensive Topic Landscape — Brainstorming Outline

**Purpose:** This document maps the full landscape of what researchers need to 
know to use generative AI tools effectively, responsibly, and reproducibly in 
creating scientific software. It is intentionally broader than any single workshop. 
The the goal is to capture everything we *could* teach, so we can make informed 
decisions about priorities and delivery methods.

**Audience:** Researchers — graduate students, postdocs, staff, and 
faculty across all fields. Assumed: basic familiarity with scientific software.
Not assumed: any prior experience with AI tools.
 
---

## Framing Principles

### Context Engineering as the Core Skill
The unifying idea across the entire curriculum: the quality of AI output is 
determined by the quality of context you provide. Scientists already know how 
to build context. That's what research methodology is. Applying that same 
discipline to AI tools is the transferable skill that outlasts any specific 
product.

### Stochastic vs. Deterministic 
LLMs are fundamentally stochastic processes, but science demands 
reproducibility. This tension must be acknowledged honestly and addressed 
practically as it surfaces in every topic area.

### Stability Map 
Not all topics are equally durable. Our curriculum should invest the most in 
concepts that will remain relevant regardless of which tools dominate next year.

#### Stabilizing — teach with confidence:
- The core interaction pattern: describe intent, evaluate output, iterate
- Context engineering as a principle
- Version control as a safety net for AI-assisted work
- Verification and testing as non-negotiable practice
- RAG as a concept (giving AI access to your domain knowledge)
- MCP as a protocol for tool use (broad industry convergence)
- Responsible use, attribution, and documentation practices

#### Maturing rapidly — teach the concept, hold the specifics loosely:
- Coding agents (Claude Code, Copilot, Cursor) — the category is permanent, 
  specific tools will shift
- Agent skills and plugins — the idea is stable, formats are still evolving
- Specific models (Sonnet, GPT, Gemini) — teach model selection as a skill, 
  not model names as facts
- Prompt patterns (chain-of-thought, few-shot) — useful now, may be absorbed 
  into model improvements over time

#### Cutting edge — mention, don't build curriculum around:
- Multi-agent orchestration (frameworks churning fast)
- Voice and multimodal interaction with coding agents
- AI-to-AI protocols (agents calling other agents)
- Autonomous research pipelines without human checkpoints
- Local model deployment for individual researchers

#### Depreciated or superseded:
- manually crafting elaborate prompt templates will be less needed as models get
better at following instructions
- others?

### The "Before / After" Pattern
A useful framework for researchers will be: "Here's how we used to do this
→ Here's what's possible now → Here's what your judgment still has to provide."
This makes the material immediately relatable and avoids both uncritical 
hype and reflexive skepticism.

---

## Topic Areas

### Generative AI Tools and How They Work

#### How LLMs actually work
- LLMs are not problem-solving machines. Instead they are statistical models of 
language that predict the most likely next text.
- The smartphone predictive text as a useful analogy. Now scale this
to all text ever written.
- Stochastic vs. deterministic: same question, potentially different answer
- LLMs perform pattern-matching on training data but do not 
perform reasoning about your problem
- however, when trained on large enough amounts of data, the AI mimics 
patterns that share some characteristics of the reasoning process
- What this means for you: the AI writes plausible first drafts, while your 
  scientific judgment determines if they're correct

#### The landscape of AI coding tools
- Three categories: autocomplete (Copilot inline), chat (Claude/ChatGPT in 
  browser), agents (Claude Code, Cursor)
- The spectrum from "suggests a line" to "orchestrates a workflow"
- Brief overview of major providers: Anthropic (Claude), OpenAI (ChatGPT/GPT), 
  Google (Gemini), GitHub (Copilot), open-source (OLMo, Llama, Mistral)

#### Tokens, cost, and practical economics
- What tokens are and how text maps to tokens
- Every AI conversation has a size limit that is the total amount of text 
  (yours and the AI's) that can fit in a single conversation. This is 
  called the "context window," and it's measured in tokens
- The cost model: tokens in × price per token = money spent
- Comparing costs across models and providers
- Practical budgeting: estimating cost of a workflow before running it
- Why "more context" isn't always better — the tension between giving the 
  AI more information and running up costs / hitting limits
- Free tiers, education credits, and how to manage your spending
- practical techniques for minimizing token usage in various scenarios (cache 
  clearing, parsing out tasks)
- The environmental cost: AI inference requires significant compute and 
  energy. Understanding the scale helps inform decisions about when AI 
  assistance is worth the resource expenditure.

#### Evaluating and choosing between AI tools
- Provide a framework for tool selection: what's the task, what's the data
  sensitivity, what's the budget, what level of control do you need?
- Chat interfaces vs. API access vs. coding agents vs. local models
- Proprietary vs. open-source: tradeoffs in capability, cost, privacy, 
  and control
- Note that choosing tools is a transferable skill. In the future the specific
 tools may change, but this evaluation framework won't
  
#### Understanding what the AI can and cannot see
- The AI sees only what you give it: when you paste code into a chat, 
  it receives that text and nothing else — not your other files, not 
  your screen, not the context in your head
- Under what conditions can I let the AI see files on my local computer? 
- When data leaves your machine (API calls) vs. stays local (local models)
- Why this matters for both result quality and data privacy

---

### Working With AI-Generated Code

This section covers code quality regardless of how you got the code. Additional
safety concerns come into play when using agents to generate code (see below).

#### The evaluate-iterate loop
- The core workflow: describe intent → generate → evaluate → refine
- Reading AI-generated code critically — what assumptions did it make?
- Common failure modes: silently wrong results, plausible-looking but 
  incorrect logic, inappropriate method selection
- concrete rubrics for evaluation: accuracy, completeness, relevance, 
hallucination rate
- common AI testing approaches: comparing outputs from different models, 
different prompts, RAG configurations.
-common ideation approaches: using iterative prompting to research an 
unfamiliar problem or solution space, requesting references for further 
research, and using one model to evaluate the judgment of another model.
- Your scientific judgment is the quality gate, not the AI's confidence

#### Verification and testing
- Why testing is MORE important when code is AI-generated, not less
- Writing tests for AI-generated code
- "You used to test your own code because you knew where you cut corners. 
  Now you test AI code because you don't know where it did."
- test-first approaches: designing test cases before asking AI to generate
code, using AI to enumarate edge cases, and instructing AI to document its 
changes to facilitate human review
- Connection to stochastic nature: you can't take output on faith because 
  the process is non-deterministic

#### Version control as safety net
- Git as the foundation for AI-assisted development
- Commit AI-generated code after review, not before
- Using diffs to understand what the AI changed
- The ability to revert when AI makes things worse
- AI-assisted commit messages and code review

#### Debugging and error interpretation
- One of the most immediately useful, lowest-risk applications
- Pasting error tracebacks and asking "what does this mean?"
- Using AI to understand unfamiliar codebases or inherited scripts
- Good entry point for skeptics who aren't ready for code generation

#### Working with existing codebases
- Using AI to understand, refactor, or extend existing code
- "Explain what this function does" as a common workflow
- Helping refactor legacy notebooks into proper packages
- Distinct from starting from scratch — requires different prompting 
  strategies and context provision

---

###  When NOT to use AI

#### Things to watch out for
- Task types where AI currently underperforms: novel statistical reasoning, 
domain-specific edge cases, small-sample inference, precise numerical 
computation
- The stochastic nature means analytical choices vary between runs — 
  different methods, different assumptions, different results
- Risk of narrowing your thinking to patterns the AI has seen
- Attribution and citation implications of AI-assisted work
- provide a consolidated decision framework (flowchart or checklist) to guide
decision making around using AI or not

#### Knowing when to stop
- AI makes it easy to keep iterating, but diminishing returns are real
- Knowing when a result is "good enough" and moving on
- Token cost as a natural brake on over-iteration
- The goal is augmented research productivity, not AI-assisted 
  perfectionism

---

### Context Engineering

#### Why context is everything
- The "context ladder": current line → current file → current project → 
  your domain → external systems
- Same prompt, different context, dramatically different results
- The core insight: AI is not good with ambiguity, so the more specific we
can be, the better.

#### Prompting techniques that improve results
- Chain-of-thought: asking the AI to reason step by step, especially 
  useful for multi-step scientific logic
- Few-shot examples: showing the AI what you want by providing 
  input/output pairs from your domain
- Constraint specification: explicitly stating requirements, libraries, 
  coding standards, or approaches to use (or avoid)
- Output format: specifying what you want back — a function, a class, 
  a test, a diff, an explanation

#### Project-level context documents (CLAUDE.md, AGENTS.md)
- Creating persistent context that the AI reads automatically
- What belongs in a context document: project structure, conventions, 
  domain terminology, common pitfalls, coding standards
- The difference between /init (generic scan) and deliberate context 
  (curated by you)

#### Spec-driven development
- Writing specification documents before writing code
- Using the AI to critique and find ambiguities in specs

#### The research-plan-implement pattern
- Structured workflow: research the problem → plan the approach → 
  implement step by step
- Why jumping straight to code produces worse results
- The RSE plugins' implementation of this pattern
- Best practice is to do research first, converse with others, and refine 
  understanding before going into planning and implementing.

#### Managing the context window in practice
- When to /clear, /compact, or start a new conversation
- Signs that the context is getting stale or confused
- Strategies for long-running tasks that exceed the context window
- problem decomposition: breaking a large task into well-defined subtasks as 
a way to manage the context and keep problems tractable
- The practical tension: more context costs more tokens but produces 
  better results

#### Token optimization for context engineering
- Being deliberate about what goes into the context window
- Writing concise, structured context documents that maximize information 
  per token
- When to use a large model with a big context window vs. a smaller model 
  with focused context
- Relevance to researchers running local models with limited hardware

---

### Retrieval-Augmented Generation (RAG)

#### Why LLMs get your domain wrong
- Hallucination: the AI generates confident-sounding content not grounded 
  in facts
- Knowledge cutoff: the model doesn't know about recent publications or 
  unpublished work
- Domain underrepresentation: niche fields have less training data
- The AI's predictions are only as good as its training data. If your 
  domain is underrepresented, the pattern-matching breaks down.

#### RAG concepts — giving the AI your documents
- The core idea: retrieve relevant documents, then generate an answer 
  grounded in those documents
- What kinds of documents work well: papers, documentation, protocols, 
  notebooks, schema descriptions
- What the AI gets vs. what it doesn't when you use RAG

#### Building a knowledge base
- Preparing documents for ingestion
- Chunking strategies for scientific content (papers, code, mixed content)
- Embedding models: turning text into searchable vectors (conceptual level)
- Vector databases: storing and searching those vectors (conceptual level)
- Privacy considerations: where do your documents go?

#### Using RAG effectively
- Evaluating RAG-augmented answers: did it actually use your documents?
- The "needle in a haystack" problem: finding the right information in 
  a large knowledge base
- When RAG helps and when it doesn't
- Combining RAG with other context engineering approaches

---

### AI Agents, MCP, and Tool Use

#### What makes an agent different from a chat session?
- Agents can take actions: read files, run code, call APIs, modify projects
- The components of an agent: model, tools, instructions, memory
- The spectrum from "I need a quick answer" (chat) to "help me build this 
  feature" (agent)

#### Model Context Protocol (MCP)
- A standardized way to connect AI to external tools
- How MCP works: tool definitions, input schemas, responses
- Broad industry adoption (Anthropic, OpenAI, Google converging)
- You used to write glue code connecting your analysis to data sources. 
  Now you define tools via MCP and let the agent access them.

#### Using pre-built MCP servers
- Connecting to existing MCP servers (publications APIs, databases, file 
  systems, etc.)
- Querying real data through natural language
- Verifying that MCP-retrieved results are correct

#### Permissions and security model
- What have you granted the AI permission to do?
- File system access, code execution, network calls
- Reading vs. writing permissions
- The approval habit: always read what the agent proposes before accepting. 
Commands, file edits, and deletions all deserve a pause.
- Practical safety: Git as your undo button; Work on a branch: if the agent
 makes a mess, you can discard it cleanly.

 *See Also: Agent skills: MCP servers provide the data and tool access, while
 skills provide the domain knowledge and conventions that tell the agent
 how to use them effectively.*

--- 

### Agent Skills and Plugins

#### What are agent skills?
- Documents that package expertise, processes, and domain knowledge for 
  coding agents
- Skills make the agent better at specific tasks without requiring you to 
  re-explain every time
- You used to re-explain your research domain every conversation. Now 
  you encode that expertise once and the agent reads it automatically.

#### Creating skills for your research domain
- What makes a good skill: domain-specific terminology, common pitfalls, 
  preferred methods, data format conventions
- Examples: "when working with geospatial data, always check the CRS"; 
  "when analyzing time series, always check for missing values and 
  irregular sampling"
- Skills as a form of encoded institutional knowledge

#### The plugin ecosystem
- Claude Code plugin marketplace, community plugins, RSE plugins
- Installing and using existing plugins
- How plugins bundle skills, agents, MCP connections, and hooks
- The RSE plugins as a concrete example of domain-specific plugins for 
  scientific computing

#### Creating custom plugins for your lab or domain
- When to create a skill vs. a full plugin
- Packaging domain expertise as a reusable, shareable resource
- Potential for cross-lab and community plugin development
- Connection to open-source scientific software practices

*See also: Model Context Protocol (MCP): skills encode how to work in your 
domain, while MCP provides access to the external data and tools*
---

### Reproducibility in an AI-Assisted World

#### The fundamental tension
- Science demands reproducibility; LLMs are stochastic
- The same prompt produces different code tomorrow, and a different model 
  version next year
- "I used AI to help write my analysis" is not a reproducible methods 
  description

#### Process reproducibility vs. output reproducibility
- The AI-assisted process (conversations, prompts, iterations) is NOT 
  reproducible
- The artifacts produced (code, documents, analysis) ARE reproducible once 
  committed and version-controlled
- The Git repo is the reproducible record, not the AI conversation
- Practice: use AI to generate, but commit and version-control the artifacts
- Pinning dependencies alongside AI-generated code: requirements files, 
  lock files, and environment specs are part of the reproducible artifact, 
  not just the code itself

#### Documenting your AI environment
- Pinning and reporting which model, version, and approximate date
- "Analysis code was developed with assistance from Claude Sonnet 4.5 
  (Anthropic, March 2026)" as a minimum methods description
- Conversation logs and prompt histories as supplementary materials
- The provenance chain: prompt → AI response → human review → human edits 
  → tested code → committed artifact → published result

#### Determinism when you need it
- Temperature and seed parameters via the API for more deterministic output
- Why chat interfaces don't offer this control
- When determinism matters (final analysis) vs. when it doesn't 
  (exploration, brainstorming)

#### Model drift and long-running projects
- Models change between versions; today's prompt may produce different 
  results next year
- Strategies: capture outputs not just prompts; pin model versions where 
  possible; use RAG to ground outputs in stable documents
- The argument for local open-source models for long-term reproducibility

#### Prompt and conversation history as research artifacts
- Should you save your AI conversations?
- Treating prompt logs like lab notebooks — a record of reasoning process
- Practical tools for archiving conversations
- What to include in supplementary materials for publications

#### CI as a reproducibility guardrail
- Continuous integration catches AI-generated code that passes a quick 
  local check but breaks in a clean environment
- AI-generated code often assumes packages or versions that aren't in 
  your project's dependency spec — CI surfaces this immediately
- Using AI to write and maintain CI configurations (GitHub Actions, 
  etc.) — a good use case where AI has strong training data

---

### Responsible Use, Ethics, and Institutional Practice

#### Drawing your own lines — personal AI use policy
- Identifying where your values draw the line
- Drafting a personal policy: what you will use AI for, what you won't, 
  and what you're unsure about
- Revisiting your policy as you gain experience
- Environmental impact as a factor: for some researchers, the energy 
  footprint of large-scale AI use is a consideration in deciding when 
  and how much to use these tools

#### Data privacy and institutional compliance
- What happens to your data when you send it to an API?
- Differences between web interface, API, and local models
- Institutional considerations: IRB-covered data, FERPA, pre-publication 
  data, NDA-covered data
- Provider data retention and training policies (vary by provider and tier)
- When to use a local model vs. a cloud API for sensitive data

#### Licensing and intellectual property
- Who owns AI-generated code?
- Training data licensing concerns (GPL-trained models)
- Practical guidance: review AI-generated code as if a collaborator wrote it
- Licensing decisions based on your project's existing license

#### Citation and attribution
- Evolving journal policies (Nature, Science, APA guidance)
- AI as a tool citation vs. co-authorship (no)
- What to include in a methods section
- The distinction between AI-assisted and AI-generated work

#### Bias, representational harms, and equity of access
- AI models encode biases from training data — these can silently shape 
  research conclusions if unexamined
- Literature bias: models trained predominantly on English-language text 
  systematically underrepresent non-Western research traditions, indigenous 
  knowledge, and non-English-language scholarship
- Demographic bias: models may encode assumptions about gender, race, age, 
  or geography that affect social science, biomedical, or public health 
  analyses — especially in survey design, coding qualitative data, or 
  interpreting results
- Domain skew: popular fields get better AI performance than niche ones; 
  researchers in underrepresented domains face worse outputs and may not 
  realize it
- The sycophancy problem: models tend to agree with your framing rather 
  than challenge it — this can reinforce existing biases in your research 
  design
- Equity of access: paid tiers, institutional API agreements, and GPU 
  resources are unevenly distributed — AI tools risk widening existing 
  disparities between well-funded and under-resourced researchers
- Practical mitigation: critically examine AI suggestions for implicit 
  assumptions; cross-check with domain experts; be especially cautious 
  when AI outputs touch on populations, cultures, or contexts different 
  from the training data's center of gravity


#### Vendor lock-in and portability
- Context documents (CLAUDE.md) may not transfer directly to other agents 
  — but the underlying knowledge they encode (project conventions, domain 
  terminology, coding standards) is portable even if the format changes
- Skills and plugins built for one agent ecosystem may not work in another; 
  invest in the knowledge capture, hold the specific format loosely
- RAG pipelines, MCP server configurations, and API integrations create 
  dependencies on specific providers — understand which parts are standard 
  (MCP is converging) and which are proprietary
- Model-specific behaviors: code or workflows tuned to one model's 
  strengths (e.g., Claude's long context, GPT's function calling) may 
  not transfer cleanly
- Mitigation: keep your AI-assisted artifacts (code, tests, docs) 
  independent of the tool that helped create them — the code should work 
  without the AI, even if it was written with one

---

### Collaborative and Team Workflows

#### Shared context across a team
- When multiple people work on the same project with AI tools, consistency 
  depends on shared context, not shared human-AI conversations
- Project-level context documents (CLAUDE.md, AGENTS.md) as team assets, 
  not individual preferences. They should be version-controlled alongside 
  the code
- Establishing shared conventions: which models to use for what, naming 
  standards, domain terminology that the AI needs to know

#### Code review when everyone is using AI
- What AI catches well (style, common bugs) vs. what it misses 
  (domain-specific logic errors)
- Using AI as a first-pass reviewer to catch obvious issues before human 
  review, freeing human reviewers for domain-specific judgment
- Providing appropriate context for effective review
- AI-generated code changes the code review dynamic: reviewers can't 
  assume the author understands every line they submitted
- what should be the recommended minimum level of understanding of the code 
before submitting a PR? Full comprehension, or general understanding of the
approach?
- PR review practices: requiring tests alongside AI-generated code; 
  flagging sections the author hasn't fully verified
- The risk of "rubber-stamping": when both the author and reviewer use 
  AI, who is actually exercising judgment?


#### Sharing and standardizing AI tooling in a group
- Agreeing on tools, plugins, and MCP configurations across a lab or 
  project team
- Shared plugin and skill libraries: encoding lab-specific expertise once, 
  used by everyone (connects to Section 4)
- Version-controlling tool configurations alongside project code
- Handling different comfort levels: some team members using agents 
  extensively, others preferring manual work — both need to be supported

#### Knowledge management and institutional memory
- AI-assisted work can be opaque: if a postdoc leaves, can the next person 
  understand the AI-generated analysis pipeline?
- Documentation practices for AI-assisted projects: what was the intent, 
  what did the AI contribute, what did the human verify?
- Connection to reproducibility (Section 8): team workflows amplify the 
  need for clear provenance
- Skills and context documents as a form of institutional memory that 
  survives personnel turnover

---

## Further Study — Advanced Technical Content

The following topics are out of scope for a general-audience workshop but 
are important for researchers who want to go deeper. We provide pointers 
rather than building this curriculum ourselves.

**Building RAG systems from components:**
- LangChain framework and chain construction
- Vector database setup and administration (Qdrant, Chroma, etc.)
- Embedding model selection, comparison, and fine-tuning
- Multi-vector embeddings and hybrid search with reranking
- Agentic RAG: using agents to orchestrate the retrieval process itself — 
  deciding what to retrieve, evaluating whether retrieved context is 
  sufficient, and minimizing round trips between the LLM and data sources
- See: LLMaven architecture as a working example
- Document ingestion pipelines for mixed scientific content
- See: SSEC SciPy 2024 tutorial, LLMaven project
 (https://uw-ssec-tutorials.readthedocs.io)

**Running local models:**
- Open-source models: OLMo, Llama, Mistral, Qwen
- Quantization for limited hardware (GGUF, 4-bit, 8-bit)
- Ollama and llama.cpp for local inference
- GPU vs. CPU tradeoffs
- See: SSEC tutorials, HuggingFace documentation

**Building MCP servers:**
- MCP protocol specification
- Wrapping databases and APIs as MCP tools
- Authentication, error handling, and security
- See: MCP documentation, RSE plugins examples

**AI-Orchestrated workflows:**
- Agentic frameworks: pydantic-ai, LangGraph, CrewAI
- Multi-agent system design
- Hooks, sub-agents, and automation
- Deployment and infrastructure (AWS, Docker)

---

## User Personas

*(To be developed as separate documents — see GitHub Issues)*

Personas should represent the range of our UW audience and inform all 
curriculum development. Each persona should have: name, field, career 
stage, Python comfort level, current AI tool usage, motivation for 
attending, primary concern/anxiety, and what success looks like for them.

Suggested personas to develop:
- Early-career PhD student, physical sciences, Python-comfortable, 
  AI-curious
- Mid-career faculty, biology/social science, R user, AI-skeptical
- Postdoc, quantitative social science, uses AI for writing but not code
- Research software engineer, already uses Copilot/Claude Code
- Graduate student, CS-adjacent, very comfortable with AI tools

---

## Delivery Method Notes

*(For team discussion — not prescriptive)*

This landscape is broader than any single workshop. Options for delivery:
- **5-day SWC-style workshop** (our current primary format) — covers a 
  focused subset of this landscape with hands-on exercises
- **Standalone seminars** (1–2 hours) — individual topics from this 
  landscape delivered as eScience seminars or lunch talks
- **Self-paced Jupyter Book** — the full landscape as a reference resource 
  that researchers can work through independently
- **Office hours integration** — specific topics addressed in eScience 
  AI/ML office hours as researchers encounter them
- **Advanced workshop** (Workshop 2) — the AI-Orchestrated track for 
  experienced users

The brainstorming outline should inform all of these delivery methods, not 
just the workshop.
