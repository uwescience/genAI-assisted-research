# Glossary and Jargon Navigation

The gen-AI field has a severe jargon problem. Researchers new to these tools 
encounter an avalanche of terms that are undefined, overloaded, or used 
inconsistently. Every concept below should be accompanied by a plain-language 
explanation and a grounding analogy when first introduced.

This should live as a **reference page** in the published materials (Jupyter 
Book glossary page) that accumulates terms as participants encounter them, 
AND each term should be introduced with its analogy inline when it first 
appears in the teaching content.

This is an initial draft and will require more details to cover additional subcategories of terminology.

**Core terms needing accessible definitions:**

| Term | Plain-Language Explanation | Analogy |
|------|--------------------------|---------|
| LLM (Large Language Model) | Software trained on vast amounts of text that predicts what words come next | Your phone's autocomplete, but trained on everything ever written |
| Token | A fragment of text (~¾ of a word) that the AI reads and generates; the unit you pay for | Like characters in a text message that count toward your limit |
| Context window | The maximum amount of text the AI can hold in "working memory" at once | A desk that can only hold so many papers — add more and older ones fall off |
| Prompt | The text you give the AI as input — your question, instruction, or task description | The brief you'd give to a research assistant |
| Stochastic / non-deterministic | Involving randomness; same input can produce different output | Rolling dice vs. using a calculator |
| Hallucination | When the AI generates confident-sounding content that is factually wrong | A researcher who makes statements of fact without having backed these up with peer-reviewed research |
| RAG (Retrieval-Augmented Generation) | Giving the AI access to your own documents so it can look things up instead of guessing | Giving an exam with open notes vs. from memory |
| MCP (Model Context Protocol) | A standardized way to let the AI use external tools — databases, APIs, file systems | Giving the AI a USB-C port so it can access other tools and information |
| Agent | An AI that can take actions (read files, run code, call tools) not just generate text | The difference between asking someone for directions vs. having them actually drive you there |
| Skill | A document that packages expertise and process instructions for an agent | A recipe card that tells the AI how to do a specific kind of task |
| Plugin | A bundle of skills, agents, and/or MCP connections that extends a coding agent's capabilities | An app you install to add new features |
| Embedding | A numerical representation of text that captures its meaning, used for similarity search | A GPS coordinate for a concept — nearby concepts have nearby coordinates |
| Vector database | A database that stores embeddings and lets you find similar documents | A library where books are shelved by topic similarity, not alphabetically |
| Fine-tuning | Additional training of an existing model on your specific data | Specialized training for someone who already has a general education |
| Quantization | Compressing a model to run on less powerful hardware | Reducing a high-res photo to fit on your phone |
| Temperature | A parameter that controls how "creative" vs. "predictable" the AI's output is | A dial between "play it safe" and "surprise me" |
| Inference | The process of the AI generating a response to your prompt | The AI "thinking" — as opposed to its original "learning" (training) |
| Chain of thought | Getting the AI to show its reasoning steps before giving a final answer | Showing your work on a math exam |
