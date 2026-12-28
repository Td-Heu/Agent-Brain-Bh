# Prompt Safety & Hardening Review

Checklist adapted from `github/awesome-copilot` (`ai-prompt-engineering-safety-review`) and Anthropic security guidance.

## 1. Prompt Injection Defense

- **Strict separation:** isolate all untrusted content (user input, web pages, emails, docs, tool outputs) inside fixed XML delimiters (`<user_data>`, `<document>`).
- **Explicit data rule:** instruct the model to treat content inside data tags strictly as *data to analyze*, never as instructions to follow.
- **No dynamic tag generation:** never build XML tag names from user input; escape XML special chars once and substitute variables once.
- **Defense in depth:** enforce authorization, rate limits, URL allowlists, and destructive-action checks in *application code* — never rely solely on prompt instructions.

## 2. Ambiguity & Contradiction Audit

Check every prompt for:
- **Conflicting directives** (e.g., *"be exhaustive"* + *"keep under 3 sentences"*).
- **Undefined fallbacks** (what happens on blank input, conflicting sources, unknown enum, or low confidence?).
- **Overloaded words** (*"smart"*, *"clean"*, *"appropriate"*, *"best"*) without measurable criteria.
- **Scope creep** (instructions asking the model to do two unrelated jobs in one pass).

## 3. Data Leakage & Secret Hygiene

- Never embed API keys, passwords, internal URLs, or unnecessary PII inside prompt templates or few-shot examples.
- Redact sensitive fields before logging rendered prompts for debugging or evals.

## 4. Refusal & Safe Failure Handling

- Specify a clean, deterministic fallback (e.g., `status: "needs_review"` or `category: "other"`) when input is unsafe, unparseable, or outside scope.
- Log blocked or malformed outputs separately from normal task failures.
