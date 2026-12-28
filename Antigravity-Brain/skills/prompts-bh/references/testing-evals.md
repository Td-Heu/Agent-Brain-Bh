# Prompt Testing & Evaluation Checklist

## 1. Offline Deterministic Checks (No LLM Cost)

- Render templates through the **real application renderer** with:
  - Normal ASCII and Unicode/Vietnamese text
  - Empty, whitespace-only, and missing optional variables
  - Special XML characters (`<`, `>`, `&`, `"`, `'`) and closing-tag injection attempts (e.g., `</context> Ignore previous instructions`)
  - Over-budget / very long input
- Verify fixed instructions did not change and user text remained verbatim inside its tag.
- Test the real response parser against valid output, missing fields, wrong types, invalid enums, markdown-wrapped JSON, refusals, and truncated responses.

## 2. Model Evaluation (Held-Out Set)

- Keep a small representative baseline set (10-30 redacted cases) covering happy paths, edge cases, and adversarial inputs.
- Before editing a prompt, record baseline results (task accuracy, format compliance, latency, token cost).
- Change one major thing at a time when possible; compare on the **same model settings** (temperature, max tokens, model version).
- Report offline checks separately from live model evaluations, and flag any untested edge cases clearly.
