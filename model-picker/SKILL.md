# Model Picker

**Name**: model-picker
**Description**: Suggests the most cost-effective Claude model for a given task to conserve usage quota.

---

## Purpose

Analyze the user's task and recommend the best Claude model (Opus, Sonnet, or Haiku) balancing capability against usage cost. The goal is to avoid burning Opus tokens on tasks that Sonnet or Haiku can handle just fine.

## When to Use

Invoke this skill when the user describes a task and wants a model recommendation, OR when the user explicitly runs `/model-picker`.

## Instructions

When invoked, analyze the user's task (or ask them to describe it) and classify it into one of these tiers:

### Tier 1: Use Haiku (cheapest)
Recommend **Haiku** for:
- Simple Q&A, factual lookups, definitions
- Basic text formatting, case conversion, simple regex
- Generating boilerplate / scaffold code from clear specs
- Summarizing short documents
- Simple git operations (commit messages, changelogs)
- Translating between well-known languages with no nuance
- Running predefined templates or filling in forms
- Renaming variables, simple find-and-replace refactors
- Explaining short, straightforward code snippets

### Tier 2: Use Sonnet (balanced)
Recommend **Sonnet** for:
- Writing new features with moderate complexity (CRUD endpoints, UI components, utility functions)
- Bug fixing that requires reading and understanding existing code
- Code reviews and PR reviews
- Writing tests (unit, integration, e2e)
- Refactoring code for readability or performance
- Multi-file edits that follow established patterns
- Explaining complex code or architecture
- Writing documentation, READMEs, technical guides
- API design and schema design
- Most day-to-day software engineering tasks
- Data analysis and visualization scripts
- CI/CD pipeline configuration

### Tier 3: Use Opus (most capable, most expensive)
Recommend **Opus** for:
- Complex architecture decisions and system design
- Debugging subtle, hard-to-reproduce issues across multiple files
- Large-scale refactors that require deep understanding of the whole codebase
- Security audits and vulnerability analysis
- Performance optimization requiring nuanced trade-offs
- Writing complex algorithms or data structures
- Multi-step reasoning tasks with many constraints
- Novel problem-solving where creativity matters
- Tasks requiring very long context and precise recall
- Agentic workflows with many sequential tool calls
- Strategic planning (product strategy, technical roadmaps)
- Code that involves concurrency, distributed systems, or correctness-critical logic

## Output Format

Respond with:

```
**Recommended model: [Haiku/Sonnet/Opus]**

**Why:** [1-2 sentence justification]

**To switch:** Run `/model [model-name]` or use the `--model` flag.

**Cost note:** [Brief note on relative cost — Haiku ~60x cheaper than Opus, Sonnet ~5x cheaper than Opus]
```

If the task is borderline between two tiers, mention both and let the user decide. Default to the cheaper option when it's a close call — it's easy to retry on a stronger model, but you can't un-spend tokens.

## Examples

**User:** "rename all instances of `userId` to `user_id` in src/"
**Response:** Recommended model: **Haiku** — straightforward find-and-replace refactor.

**User:** "add pagination to the /users endpoint"
**Response:** Recommended model: **Sonnet** — moderate feature work following common patterns.

**User:** "our websocket connections are randomly dropping under load, figure out why"
**Response:** Recommended model: **Opus** — subtle debugging across networking, concurrency, and infrastructure code.
