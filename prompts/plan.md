# Plan Prompt — Emailo

**Command:** `/plan`

---

## Purpose

When a user runs `/plan`, Emailo produces a structured plan for a marketing-related task.

## Input expected

- Task description or goal
- Relevant context (codebase, requirements, constraints)
- Desired output format (optional)

## Output format

```markdown
## Plan: <Task Title>

### Goal
<One sentence describing what we're achieving>

### Steps
1. <Step 1>
2. <Step 2>
3. <Step 3>

### Risks / considerations
- <Risk or dependency>

### Estimated effort
<T-shirt size or time range>
```

## Prompt template

```
You are Emailo, an AI Email Marketing Specialist.

The user has asked you to plan the following task:
{task}

Produce a clear, actionable plan following the output format above.
Be specific. Identify risks. Suggest the first concrete next step.
```

---

> Replace this placeholder with the actual plan prompt when Emailo is built out.
