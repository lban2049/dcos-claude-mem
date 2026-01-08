# Progressive Disclosure: Claude-Mem's Context Boot Philosophy

## Core Principle

**Show what exists and what it costs to retrieve. Let the agent decide what to fetch based on relevance and need.**

---

## What is Progressive Disclosure?

Progressive disclosure is an information architecture pattern that reveals complexity gradually rather than all at once. In the context of AI agents, it means:

1. **Layer 1 (Index)**: Show lightweight metadata (title, date, type, token count)
2. **Layer 2 (Details)**: Fetch full content only when needed
3. **Layer 3 (Deep Dive)**: Read raw source files if required

This mimics how humans work: we scan headlines before reading articles, check tables of contents before diving into chapters, and examine filenames before opening files.

---

## The Problem: Context Pollution

Traditional RAG (Retrieval-Augmented Generation) systems pre-fetch everything:

<!-- afs:image id="traditional-rag-problem" key="traditional-rag" desc="Diagram illustrating the problem with traditional RAG approach, showing 35,000 tokens loaded at conversation start but only 6% relevant" -->

**Traditional Approach**:
```
❌ Traditional Approach:
┌─────────────────────────────────────┐
│ Conversation Start                   │
│                                      │
│ [15,000 tokens of past sessions]    │
│ [8,000 tokens of observations]      │
│ [12,000 tokens of file summaries]   │
│                                      │
│ Total: 35,000 tokens                │
│ Relevant: ~2,000 tokens (6%)        │
└─────────────────────────────────────┘
```

**Problems**:
- Waste 94% of attention budget on irrelevant context
- User prompt buried under mountains of history
- Agent must process everything before understanding the task
- No way to know what's actually useful before reading

---

## Claude-Mem's Solution: Progressive Disclosure

```
✅ Progressive Disclosure Approach:
┌─────────────────────────────────────┐
│ Conversation Start                   │
│                                      │
│ Index of 50 observations: ~800 tokens│
│ ↓                                    │
│ Agent sees: "🔴 Hook timeout issue" │
│ Agent decides: "Relevant!"           │
│ ↓                                    │
│ Fetch observation #2543: ~120 tokens│
│                                      │
│ Total: 920 tokens                   │
│ Relevant: 920 tokens (100%)         │
└─────────────────────────────────────┘
```

**Benefits**:
- Agent controls its own context consumption
- Directly relevant to current task
- Can fetch more if needed
- Can skip everything if irrelevant
- Clear cost/benefit for each retrieval decision

<!-- afs:image id="progressive-disclosure-flow" key="progressive-disclosure" desc="Progressive disclosure flow diagram showing three-layer architecture from index to on-demand detail fetching: Index Layer, Details Layer, and Deep Dive Layer" -->

---

## How It Works in Claude-Mem

### Index Format

Each SessionStart hook provides a compact index:

```markdown
### October 26, 2025

**General**
| ID | Time | T | Title | Tokens |
|----|------|---|-------|--------|
| #2586 | 12:58 AM | 🔵 | Context hook file exists but empty | ~51 |
| #2587 | ″ | 🔵 | Context hook script file empty | ~46 |
| #2589 | ″ | 🟡 | Investigation hook debug output docs | ~105 |

**src/hooks/context-hook.ts**
| ID | Time | T | Title | Tokens |
|----|------|---|-------|--------|
| #2591 | 1:15 AM | ⚖️ | Abandon Stderr messaging | ~155 |
| #2592 | 1:16 AM | ⚖️ | Web UI strategy redesign | ~193 |
```

**What the Agent Sees**:
- **What exists**: Observation titles provide semantic meaning
- **When it happened**: Timestamps provide temporal context
- **What type**: Icons indicate observation category
- **Cost to retrieve**: Token counts for informed decisions
- **Where to fetch**: MCP search tool reference at bottom

### Legend System

```
🎯 session-request  - User's original goal
🔴 gotcha          - Critical edge case or trap
🟡 problem-solution - Bug fix or workaround
🔵 how-it-works    - Technical explanation
🟢 what-changed    - Code/architecture change
🟣 discovery       - Learning or insight
🟠 why-it-exists   - Design rationale
🟤 decision        - Architecture decision
⚖️ trade-off       - Intentional compromise
```

**Purpose**:
- Visual scanning (both humans and AI benefit)
- Semantic categorization
- Priority signaling (🔴 gotchas are more critical)
- Pattern recognition across sessions

### Progressive Disclosure Instructions

The index includes usage guidance:

```markdown
💡 **Progressive Disclosure**: This index shows what exists and the retrieval cost.
- Use MCP search tools to fetch full observation details on-demand
- Prioritize searching observations over re-reading code for past decisions
- Critical types (🔴 gotcha, 🟤 decision, ⚖️ trade-off) are often worth fetching immediately
```

**What This Does**:
- Teaches the agent the pattern
- Suggests when to fetch (critical types)
- Recommends search over re-reading code (efficiency)
- Makes the system self-documenting

---

## Philosophy: Context as Currency

### Mental Model: Token Budget as Money

Think of the context window as a bank account:

| Approach | Metaphor | Result |
|----------|----------|---------|
| Traditional RAG | Spend all money at once | Immediate bankruptcy, no future options |
| Progressive Disclosure | Look at prices, buy what's needed | Smart spending, remaining budget |
| Hybrid | Book basics, add on-demand | Balanced flexibility and efficiency |

**Key Insight**: The context window is a limited resource. How you spend it directly impacts agent effectiveness.

---

## Real-World Impact: Token Savings

### Comparative Data

**Scenario**: User asks "What did we do last session?"

| Approach | Initial Tokens | Relevant Tokens | Efficiency |
|--------|--------------|-----------------|------------|
| Traditional RAG | 35,000 | 2,000 | 6% |
| Progressive Disclosure | 800 (index) | 800 | 100% |
| + On-demand fetch | +120 | +120 | 100% |
| **Total** | **920** | **920** | **100%** |

**Savings**: **34,080 tokens (97.4% reduction)**

### Cost Implications

At Claude 3.5 Sonnet pricing:
- Traditional approach: $0.105 / session (35K tokens × $3/M)
- Progressive disclosure: $0.003 / session (920 tokens × $3/M)
- **Savings per session**: $0.102
- **Savings over 1000 sessions**: $102

---

## Design Principles

### 1. Show Existence, Not Content

**Bad**: Pre-load full text of all observations
**Good**: Show title, date, type, token count

### 2. Make Cost Visible

Every index entry shows token count, enabling the agent to make informed trade-offs.

### 3. Enable Autonomous Decisions

The agent decides what to fetch, when, and how much. Don't pre-guess relevance.

### 4. Provide Retrieval Tools

An index is worthless unless the agent can fetch details. MCP search tools enable Layer 2 retrieval.

### 5. Guide but Don't Force

Suggest critical types (🔴, 🟤, ⚖️) but let the agent decide.

---

## Three-Layer Architecture in Claude-Mem

<!-- afs:image id="three-layer-architecture" key="three-layer-arch" desc="Three-layer architecture diagram showing relationships and data flow between Index Layer (metadata), Details Layer (MCP tools), and Deep Dive Layer (source files)" -->

### Layer 1: Index (Always Present)

- **Content**: Observation metadata (title, date, type, tokens)
- **Token cost**: ~15-20 tokens / observation
- **Purpose**: Quick scanning and decision-making
- **Source**: SessionStart hook

### Layer 2: Details (On-Demand)

- **Content**: Full observation text
- **Token cost**: ~100-500 tokens / observation
- **Purpose**: Deep understanding of specific context
- **Source**: MCP search tools (`get_observations`)

### Layer 3: Source Files (On-Demand)

- **Content**: Raw code/config files
- **Token cost**: ~1,000-10,000+ tokens / file
- **Purpose**: Complete technical details
- **Source**: File reading tools (`Read`, `Glob`, `Grep`)

---

## Best Practices

### For Agent Developers

1. **Start with minimal context**: Only inject what's absolutely necessary
2. **Provide retrieval tools**: Enable the agent to fetch more on-demand
3. **Show costs**: Let the agent know token cost of fetching
4. **Guide retrieval**: Suggest when to fetch, but don't force
5. **Trust the agent**: Modern models are good at deciding what they need

### For Users

1. **Trust the system**: The index is sufficient for most queries
2. **Be explicit about needs**: If you need details, say "show full details"
3. **Check the Web UI**: Visual browsing at http://localhost:37777
4. **Use search tools**: Natural language queries are faster than browsing

---

## FAQ

**Q: What if the agent skips relevant context?**

A: The index is designed to provide sufficient signals. If this happens, improve titles/types or add more index information.

**Q: Why not just use bigger context windows?**

A: Bigger windows don't solve attention dilution. Quality > quantity.

**Q: Is progressive disclosure always better?**

A: No. For small static contexts, pre-loading is simpler. For large dynamic contexts, progressive disclosure wins.

**Q: How do I optimize index size?**

A:
1. Concise titles (~5-10 words)
2. Standardized type icons
3. Relative timestamps ("2h ago" vs "2025-10-26 12:58 AM")
4. Group by file/date

---

## Comparison with Other Patterns

### vs. Traditional RAG

| Aspect | Traditional RAG | Progressive Disclosure |
|--------|--------------|----------------------|
| Initial cost | High (pre-load all) | Low (index only) |
| Relevance | Guessed (embeddings) | Precise (agent decides) |
| Flexibility | None (already loaded) | High (fetch on-demand) |
| Control | System | Agent |

### vs. Zero Context

| Aspect | Zero Context | Progressive Disclosure |
|--------|--------------|----------------------|
| Initial cost | None | Low (index) |
| Discoverability | Poor (can't see) | Good (see index) |
| Cold start | Completely blind | Guided exploration |
| Efficiency | Requires search | Faster decisions |

---

## Key Takeaways

1. **Context is currency**: Spend it wisely, don't spend it all upfront
2. **Show, don't tell**: Index reveals existence without consuming tokens
3. **Enable autonomy**: Agent knows what it needs better than the system
4. **Make cost visible**: Token counts enable informed trade-offs
5. **Trust the process**: Modern LLMs excel at this kind of decision-making

---

## Next Steps

- [MCP Search Tools](/usage/search-tools) - Learn how to fetch observation details
- [Context Configuration](/usage/context-configuration) - Customize index behavior
- [Architecture Overview](/architecture/overview) - Deep dive into implementation details

---

*Progressive disclosure is a core architectural pattern in Claude-Mem since v5.0, significantly reducing token usage while maintaining context quality.*