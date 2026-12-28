# Context Engineering & Long-Context Layout

Patterns adapted from `neolabhq/context-engineering-kit` and Anthropic long-context guidance.

## 1. Ordering for Long Contexts

1. Stable system instructions & output contract (cache-friendly prefix).
2. Reference documents / retrieved chunks (`<documents><document id="1">...</document></documents>`).
3. Examples (if needed, concise and representative).
4. Final task instruction and question **at the very end**.

Placing the question after long source material prevents instruction dilution and improves citation accuracy.

## 2. Variable Contract Table

Document every template variable before shipping:

| Variable | Type | Source | Required | Max Size / Truncation |
| :--- | :--- | :--- | :---: | :--- |
| `${input}` | `string` | User/API | Yes | Trim + cap before rendering |
| `${locale}` | `enum` | App config | No | Fallback to default locale |

## 3. Anti-Dilution Rules

- **Prune irrelevant context:** pass only relevant files/snippets, not entire dumps.
- **One stable meaning per tag:** do not reuse `<context>` for both system policy and raw user text.
- **Keep instructions cacheable:** keep dynamic timestamps, request IDs, and volatile user inputs out of the system prompt prefix when using prompt caching.
- **Avoid double-escaping:** render once using the real template engine and inspect the exact outbound payload.
