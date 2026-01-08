# Context Engineering for AI Agents

## Core Principle

**Find the minimum set of high-signal tokens that maximizes the desired outcome.**

---

## Context Engineering vs Prompt Engineering

**Prompt Engineering**: Writing and structuring LLM instructions for best results (one-time task)

**Context Engineering**: Curating and maintaining an optimal set of tokens across multiple reasoning steps (iterative process)

Context engineering manages:
- System instructions
- Tools
- Model Context Protocol (MCP)
- External data
- Message history
- Runtime data retrieval

---

## The Problem: Context Rot

**Key Insight**: LLMs have an "attention budget" that depletes as context grows

- Every token must attend to all other tokens (n² relationship)
- Model accuracy decreases as context length increases
- Models have less training experience with longer sequences
- Context must be treated as a finite resource with diminishing marginal returns

<!-- afs:image id="context-budget-diagram" key="context-budget" desc="Diagram showing LLM attention budget depletion as context length increases, with X-axis representing context length, Y-axis representing model accuracy, and a downward trending curve" -->

---

## System Prompts: Finding the "Right Altitude"

### The Sweet Spot

**Too Prescriptive** ❌
- Hardcoded if-else logic
- Fragile and brittle
- High maintenance complexity

**Too Vague** ❌
- High-level guidance lacking concrete signals
- Incorrectly assumes shared context
- Lacks actionable direction

**Just Right** ✅
- Specific enough to guide behavior effectively
- Flexible enough to provide robust heuristics
- Minimum set of information that fully outlines expected behavior

### Best Practices

- Use simple, direct language
- Organize into distinct sections (`<background_information>`, `<instructions>`, `## Tool Guidance`, etc.)
- Use XML tags or Markdown headings for structure
- Start with minimal prompts, add based on failure modes
- Note: Minimal ≠ short (provide sufficient information upfront)

---

## Tools: Minimal and Clear

### Design Principles

- **Self-contained**: Each tool has a single, clear purpose
- **Error-robust**: Handles edge cases gracefully
- **Extremely clear**: Expected usage is unambiguous
- **Token-efficient**: Returns relevant information without bloat
- **Descriptive parameters**: Clear input names (e.g., `user_id` instead of `user`)

### Key Rule

**If a human engineer can't explicitly state which tool to use in a given situation, an AI Agent can't do better.**

### Common Failure Modes to Avoid

- Bloated toolsets covering too much functionality
- Tools with overlapping purposes
- Ambiguous decision points about which tool to use

---

## Examples: Diverse, Not Exhaustive

**Do** ✅
- Curate a diverse set of canonical examples
- Effectively demonstrate expected behavior
- Think "a picture is worth a thousand words"

**Don't** ❌
- Cram in a long list of edge cases
- Try to articulate every possible rule
- Overwhelm with exhaustive scenarios

---

## Context Retrieval Strategies

### Just-in-Time Context (Recommended for Agents)

**Approach**: Maintain lightweight identifiers (file paths, queries, links) and dynamically load data at runtime

**Advantages**:
- Avoids context pollution
- Enables progressive disclosure
- Mimics human cognition (we don't memorize everything)
- Leverages metadata (filenames, folder structure, timestamps)
- Agents progressively discover context

**Trade-offs**:
- Slower than pre-computed retrieval
- Requires proper tool guidance to avoid dead ends

### Pre-Reasoning Retrieval (Traditional RAG)

**Approach**: Use embedding-based retrieval to surface context before reasoning

**When to Use**: Static content that won't change during interaction

### Hybrid Strategy (Best of Both Worlds)

**Approach**: Pre-retrieve some data, enable autonomous exploration as needed

**Example**: Claude Code pre-loads CLAUDE.md files, uses glob/grep for just-in-time retrieval

**Rule of Thumb**: "Do the simplest thing that works"

---

## Long-Running Tasks: Three Techniques

### 1. Compression

**What**: Summarize conversations approaching context limits, restart with summary

**Implementation**:
- Pass message history to model for compression
- Retain key details (architectural decisions, errors, implementations)
- Discard redundant output
- Continue with compressed context + recently accessed files

**Tuning Process**:
1. **First**: Maximize recall (capture all relevant information)
2. **Then**: Improve precision (eliminate redundancy)

**Low-Hanging Fruit**: Clear old tool calls and results

**Best For**: Tasks requiring extensive back-and-forth interaction

### 2. Structured Notes (Agent Memory)

**What**: Agents write notes persisted outside the context window, retrieved later

**Examples**:
- To-do lists
- NOTES.md files
- Game state tracking (Pokémon example: tracking 1,234 training steps)
- Project progress logs

**Advantages**:
- Persistent memory with minimal overhead
- Maintains key context between tool calls
- Enables multi-hour coherent strategies

**Best For**: Iterative development with clear milestones

### 3. Sub-Agent Architecture

**What**: Specialized sub-agents handle focused tasks with clean context windows

**How It Works**:
- Main Agent coordinates high-level planning
- Sub-agents execute deep technical work
- Sub-agents explore extensively (tens of thousands of tokens)
- Return compressed summaries (1,000-2,000 tokens)

**Advantages**:
- Clear separation of concerns
- Parallel exploration
- Detailed context stays isolated

**Best For**: Complex research and analysis tasks

<!-- afs:image id="sub-agent-architecture" key="sub-agent-arch" desc="Sub-agent architecture diagram showing main Agent coordinating multiple specialized sub-agents, each with independent context windows, returning compressed summaries" -->

---

## Quick Decision Framework

| Scenario | Recommended Approach |
|----------|---------------------|
| Static content | Pre-reasoning retrieval or hybrid |
| Dynamic exploration needed | Just-in-time context |
| Extended back-and-forth interaction | Compression |
| Iterative development | Structured notes |
| Complex research | Sub-agent architecture |
| Rapid model improvement | "Do the simplest thing that works" |

---

## Key Takeaways

1. **Context is finite**: Treat it as a precious resource with an attention budget
2. **Think holistically**: Consider the entire state available to the LLM
3. **Keep it minimal**: More context isn't always better
4. **Iterate**: Context curation happens with each pass to the model
5. **Design for autonomy**: Let them act intelligently as models improve
6. **Start simple**: Test with minimal setup, add based on failure modes

---

## Anti-Patterns to Avoid

- ❌ Cramming everything into prompts
- ❌ Creating fragile if-else logic
- ❌ Building bloated toolsets
- ❌ Exhaustive edge cases as examples
- ❌ Assuming larger context windows solve everything
- ❌ Ignoring context pollution in long interactions

---

## Remember

> "Even as models continue to improve, the challenge of maintaining coherence across extended interactions will remain central to building more effective agents."

Context engineering will continue to evolve, but the core principle remains: **optimize the signal-to-noise ratio in your token budget**.

---

## Related Topics

- [Progressive Disclosure](/core-concepts/progressive-disclosure) - Claude-Mem's context priming strategy
- [Architecture Overview](/architecture/overview) - Learn how Claude-Mem implements these principles
- [MCP Search Tools](/usage/search-tools) - Just-in-time context retrieval in practice

---

*Based on Anthropic's "Effective Context Engineering for AI Agents" (September 2025)*