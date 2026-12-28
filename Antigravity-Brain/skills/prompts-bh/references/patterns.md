# Prompt Engineering Patterns

Reusable patterns consolidated from `wshobson/agents`, `spirit-sh/superpowers`, and Anthropic Claude guidance.

## 1. Standard System + User Skeleton

```markdown
# Role
You are a [specific role] responsible for [narrow objective].

<constraints>
- [Hard rule 1] — Reason: [why it matters].
- [Hard rule 2] — If required data is missing, return `[fallback]` instead of guessing.
</constraints>

<output_format>
Return valid JSON matching this schema:
{ "result": "string", "confidence": "low|medium|high", "missing_fields": ["string"] }
</output_format>
```

User message:

```markdown
<context>
${source_text}
</context>

<task>
[Clear imperative request based only on `<context>`.]
</task>
```

## 2. Few-Shot Pattern

- Include **2-4 diverse examples** covering:
  1. Standard happy path
  2. Ambiguous or borderline case
  3. Missing/empty/invalid input (negative case)
- Match the exact output format required in production.
- Wrap each example cleanly inside `<examples><example><input>...</input><output>...</output></example></examples>`.

## 3. Chain-of-Thought & Structured Reasoning

- Use when multi-step logic, trade-offs, math, or classification edge cases matter.
- Keep reasoning separated from the final contract (e.g., `<reasoning>` before `<answer>`, or rely on provider-native thinking/reasoning tokens).
- Avoid forcing verbose step-by-step prose on trivial extraction tasks (saves tokens and latency).

## 4. Self-Critique / Repair Loop (Retry Prompt)

When downstream validation fails, send a minimal retry message containing:
1. `<previous_output>` (exact rejected output)
2. `<validation_error>` (exact parser/schema failure)
3. `<task>` ("Fix only the reported error while preserving valid fields.")

Cap retries (typically 1-2) to prevent runaway loops and cost.

## 5. Tool-Use & Agent Prompting

- Define **when to call** each tool and **when not to**.
- Specify preconditions before destructive or external side effects.
- Instruct the agent to treat tool outputs as untrusted data (`references/safety-review.md`).
