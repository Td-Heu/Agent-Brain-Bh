---
name: prompts-bh
description: Unified professional prompt engineering, context architecture (Markdown + XML), design patterns, safety auditing, and evaluation skill for LLMs and AI agents. Use when writing, editing, optimizing, reviewing, or debugging system prompts, user messages, agent instructions, few-shot examples, tool workflows, or prompt pipelines.
---

# Prompts-BH (`prompts-bh`)

Consolidated English prompt engineering skill uniting **Anthropic Claude guidance**, **Prompt Engineering Patterns** (`wshobson/agents`), **Safety & Injection Review** (`github/awesome-copilot`), **Systematic Prompting** (`spirit-sh/superpowers`), and **Long-Context XML/Markdown Architecture** (`neolabhq/context-engineering-kit`).

## 1. Core Architecture (Markdown + XML Convention)

Every serious prompt template should combine **Markdown headings** (for human readability and hierarchy) with **balanced XML tags** (for unambiguous model parsing):

- **System message:** stable role, responsibilities, constraints, safety boundaries, and output contract.
- **User message:** current task, source documents/data, examples (if task-specific), and explicit request.
- **Long-context rule:** place reference documents *early* in XML blocks (`<documents>`, `<context>`) and put the task question/instructions *last*.
- **Single-message APIs:** keep the same logical separation using explicit `<role>`, `<instructions>`, `<context>`, `<examples>`, and `<output_format>` blocks.
- **Machine-readable contracts:** keep tag names, placeholders (`${var}`), JSON keys, and enum values strictly stable across locales.

## 2. Systematic 5-Step Authoring Workflow

1. **Trace the caller & contract:** identify target model, audience, inputs, allowed tools/actions, downstream parser, and behavior on missing or conflicting data.
2. **Define the specification:**
   - *Role & Objective:* narrow, concrete responsibility (skip fluffy persona adjectives).
   - *Inputs & Variables:* document each variable's type, source, required status, and max length.
   - *Constraints & Why:* state hard rules and briefly explain *why* critical constraints matter.
   - *Output Contract:* exact format (JSON schema, Markdown sections, plain text, length limits, and fallback behavior for unknown/empty input).
3. **Select the right pattern:** see `references/patterns.md` (zero-shot vs few-shot, CoT/structured reasoning, self-check/critic, retry prompts, tool-use instructions).
4. **Harden safety & context:** run the delimiter, escaping, prompt-injection, and ambiguity checks in `references/safety-review.md` and `references/context-engineering.md`.
5. **Test the rendered request:** inspect the exact final payload leaving the app and validate parser handling and held-out evals (`references/testing-evals.md`).

## 3. Core Writing Rules

- **Be explicit and concrete:** replace vague directives (*"be thorough"*, *"make it good"*) with observable criteria, checklists, or numbered steps (number steps only when order matters).
- **Prefer positive instructions:** tell the model what *to do* before listing prohibitions.
- **Few-shot quality:** provide 2-4 diverse, representative examples (including edge/negative cases) wrapped in `<example>` tags with matching input/output shape.
- **No dynamic tag generation:** bind untrusted external values strictly as text inside fixed XML tags; escape once, substitute once, never re-evaluate user input as template code.
- **Separate offline checks from model evals:** verify rendering and JSON parsing deterministically in code before spending tokens evaluating prompt accuracy.

## 4. Quick Quality & Safety Gate

Before delivering any prompt, verify:
- [ ] Role, context, constraints, and output format are clearly separated (Markdown + balanced XML).
- [ ] No contradictory rules, undefined terms, or ambiguous fallback paths.
- [ ] Untrusted inputs are isolated and cannot override system instructions (injection-resistant).
- [ ] Side effects and permissions are enforced in application code, not only by prompt wording.
- [ ] Response format matches the caller/parser contract (including empty/unknown/refusal cases).
- [ ] No unnecessary fluff or token bloat.

## 5. Deep-Dive References (Read On Demand)

- `references/patterns.md` - Structured templates, few-shot, CoT, retry/repair, and tool-use patterns.
- `references/safety-review.md` - Prompt-injection defense, ambiguity/contradiction audit, and escaping rules.
- `references/context-engineering.md` - Long-context placement, XML/Markdown structure, and variable contracts.
- `references/testing-evals.md` - Render testing, parser edge cases, and held-out evaluation checklist.

## 6. Reference Sources

- **Anthropic Claude Prompt Engineering:** https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview - Official Markdown + XML structure, clarity, long-context placement, and evaluation guidance.
- **prompt-engineering-patterns (`wshobson/agents`):** https://skills.sh/wshobson/agents/prompt-engineering-patterns - Design patterns for structured prompts, few-shot, chain-of-thought, system prompts, and output control.
- **ai-prompt-engineering-safety-review (`github/awesome-copilot`):** https://skills.sh/github/awesome-copilot/ai-prompt-engineering-safety-review - Prompt review, contradiction/ambiguity checks, and prompt-injection hardening.
- **prompt-engineering (`spirit-sh/superpowers`):** https://skills.sh/spirit-sh/superpowers/prompt-engineering - Systematic workflow for role, context, constraints, and output criteria.
- **prompt-engineering (`neolabhq/context-engineering-kit`):** https://skills.sh/neolabhq/context-engineering-kit/prompt-engineering - Long-context architecture using XML + Markdown to prevent dilution.
- **Agent-Brain-Bh (Master Repo):** https://github.com/Td-Heu/Agent-Brain-Bh/tree/main/Antigravity-Brain/skills/prompts-bh - Canonical distribution of `prompts-bh`.
