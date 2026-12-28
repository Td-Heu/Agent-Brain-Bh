# shadcn/ui & Tailwind CSS Patterns

## 1. Layout & Styling Discipline

- Use `flex` / `gap-*` (never `space-x-*` / `space-y-*`).
- Use `size-*` for equal width/height icons and avatars.
- Merge conditional classes with `cn(...)`.
- Always use semantic tokens (`bg-background`, `bg-card`, `text-foreground`, `text-muted-foreground`, `border-border`) so light and dark modes stay consistent.

## 2. Form Pattern (`react-hook-form` + `zod`)

- Explicit `<label htmlFor="...">` for every input.
- Set appropriate `type`, `inputMode`, `autoComplete`, and `spellCheck={false}` on emails/usernames/codes.
- Never block paste (`onPaste` + `preventDefault`).
- Render inline validation errors with `aria-live="polite"`.

```tsx
const schema = z.object({
  email: z.string().email("Email không hợp lệ"),
  name: z.string().min(2, "Tối thiểu 2 ký tự"),
});
```

## 3. Composed Card & Empty/Error States

- Prefer composition (`<Card><CardHeader><CardTitle>...</CardTitle></CardHeader><CardContent>...</CardContent></Card>`) over giant config props.
- Always pair data views with explicit loading (`Skeleton`), empty (`Empty` with clear next action), and error (`Alert` with retry) states.

## 4. Responsive Data Table Shell

- Wrap tables in `<div className="overflow-x-auto">` so narrow viewports (`390x844`) never overflow horizontally.
- Use `tabular-nums` on numeric columns and right-align numbers.
- Virtualize lists/tables > 50 rows with `content-visibility: auto` or `virtua`.

## 5. Dialog / Confirmation Pattern

- Destructive actions require confirmation dialog or undo toast.
- Always include `<DialogTitle>` (use `sr-only` only when visually hidden).
