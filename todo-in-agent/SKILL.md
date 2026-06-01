---
name: todo-in-agent
description: Turn resolved or deferred agent discussions into actionable prompt-backed todo items. Use when a user decides a topic is real but lower priority, wants to capture follow-up work for later, asks to "make this a todo", "write a prompt todo", "backlog this", "save this for later", or needs a self-contained prompt that another agent can resume without the full conversation.
---

# Todo In Agent

## Overview

Convert a useful but deferred discussion into a concise backlog item that includes enough context, constraints, and a ready-to-run prompt for a future agent.

Use this skill to preserve decisions without continuing the deferred work now.

## Workflow

1. Identify the deferred topic.
   - Capture the concrete problem, not the whole conversation.
   - State why it is deferred or lower priority.
   - Separate confirmed facts from hypotheses.

2. Preserve the decision context.
   - Include product semantics, business rules, compatibility constraints, and non-goals that shaped the decision.
   - Include source paths, APIs, data models, issue links, or examples only when they help a future agent resume accurately.
   - Avoid long transcripts; summarize the reasoning.

3. Turn the topic into future work.
   - Write a title that names the work.
   - Assign a practical priority such as P1, P2, P3, or "Backlog" when the user has implied urgency.
   - Describe expected output, not just investigation.
   - Add acceptance criteria if implementation or review will be needed later.

4. Embed a reusable prompt.
   - Make the prompt self-contained enough for a new agent with no conversation history.
   - Include the current decision, known risks, compatibility constraints, and what not to change.
   - Ask for analysis first when the future task is risky or schema-affecting.

5. Keep current scope safe.
   - Do not continue implementing the deferred work unless the user explicitly asks.
   - Do not mutate project files, trackers, or git state unless the user asks to save the todo somewhere.
   - If saving to a file or issue tracker, keep the artifact focused and easy to move.

## Output Template

Use this structure by default. Trim sections that are not useful.

````markdown
## <Todo Title>

Priority: <P1/P2/P3/Backlog>
Status: Deferred

### Context
<What was discussed and why it matters.>

### Current Decision
<What was decided for now, including why this is not being done immediately.>

### Product/Technical Semantics
<Rules, data model assumptions, compatibility requirements, user-facing behavior, or architecture constraints.>

### Risks If Ignored
<Accuracy, performance, reliability, UX, migration, or maintenance risks.>

### Follow-Up Prompt
```text
<Self-contained prompt for a future agent. Include goals, constraints, files or systems to inspect, and expected output.>
```

### Acceptance Criteria
- <What a satisfactory future answer or implementation must cover.>
- <Compatibility or safety requirement.>
````

## Prompt Quality Bar

A good prompt-backed todo should:

- Stand alone without requiring the original thread.
- Preserve the user's priority decision.
- Explain why the work was deferred.
- Name concrete systems, files, schemas, or user flows when known.
- Include compatibility and migration constraints for data, APIs, releases, or older clients.
- Avoid locking the future agent into one solution unless the discussion established it as a requirement.

## Short Form

For lightweight requests, output:

```markdown
Todo: <title>
Priority: <priority>
Why deferred: <one sentence>
Prompt:
<future-agent prompt>
```
