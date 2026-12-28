# Motion & Micro-Interaction Patterns

Use CSS transitions or the project's existing animation library. Never use `transition: all`, and always honor `@media (prefers-reduced-motion: reduce)`.

## 1. Expandable Search Bar (2-Phase Press -> Morph)

- **Phase 1 (0-120ms):** subtle press feedback (`scale(0.92)` + color/opacity shift).
- **Phase 2 (120-400ms):** morph width (`36-40px` -> `190-240px`), `border-radius: 999px`, `background`, `border-color` with `cubic-bezier(0.22, 1, 0.36, 1)`.
- **Focus & Reveal:** reveal input/placeholder (*"Tìm kiếm nhanh…"*) after expansion begins; auto-focus once expanded.
- **Collapse:** fade input out first, then shrink width back to compact icon.
- **Guardrails:** `Enter` submits; clicking the left icon while expanded must not double-submit; `Escape`/outside click collapses safely; guard rapid clicks.

```css
.search-shell {
  display: inline-flex;
  align-items: center;
  height: 38px;
  width: 38px;
  border-radius: 999px;
  border: 1px solid transparent;
  background: transparent;
  overflow: hidden;
  transition:
    width 280ms cubic-bezier(0.22, 1, 0.36, 1),
    background-color 200ms ease,
    border-color 200ms ease,
    transform 120ms ease;
}
.search-shell[data-pressing="true"] { transform: scale(0.92); }
.search-shell[data-open="true"] {
  width: min(220px, 60vw);
  border-color: var(--border, #d1d5db);
  background: var(--surface-muted, #f3f4f6);
}
@media (prefers-reduced-motion: reduce) {
  .search-shell { transition: none; }
}
```

## 2. Dialog, Drawer & Modal

- Animate `opacity` + `transform` (`translateY(8px) scale(0.98)` -> `translateY(0) scale(1)`), `180ms-240ms cubic-bezier(0.22, 1, 0.36, 1)`.
- Lock scroll with `overscroll-behavior: contain`, trap focus inside, and restore focus to the trigger on close.

## 3. Tab / Segmented Indicator

- Use a shared sliding indicator translated via `transform: translateX(...)` instead of animating `left`/`width`.
- Keep state synced with URL `searchParams` when tabs represent shareable views.

## 4. Stable Skeleton Loading

- Match the exact height/aspect ratio of the loaded content to prevent CLS (layout shift).
- Use subtle opacity pulse (`1.4s ease-in-out infinite`) disabled under `prefers-reduced-motion: reduce`.
