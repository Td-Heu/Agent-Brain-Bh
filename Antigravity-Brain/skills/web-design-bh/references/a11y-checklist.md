# Accessibility (WCAG AA) & Web Interface Guidelines Checklist

Run this checklist before shipping UI changes. Report findings in terse `file:line` format.

## 1. Semantics & Keyboard

- [ ] `<button>` for actions, `<a>`/`<Link>` for navigation (never `<div onClick>` or `<span onClick>`).
- [ ] Every icon-only button has a descriptive `aria-label`.
- [ ] Decorative icons carry `aria-hidden="true"`.
- [ ] All form controls have explicit `<label htmlFor>` (or `aria-label` when visually compact).
- [ ] Visible `focus-visible:ring-*` on all interactive elements (never `outline-none` without replacement).
- [ ] Dialogs/drawers trap focus, close on `Escape`, and restore focus to the trigger.
- [ ] Sticky headers do not obscure focused elements (`scroll-padding-top`).

## 2. Color, Contrast & Dark Mode

- [ ] Body text contrast >= `4.5:1`; large text / UI borders >= `3:1`.
- [ ] `color-scheme: dark` set on `<html>` for dark themes; native `<select>` styled cleanly.
- [ ] Verify `border`, `text-muted`, `focus-ring`, and chart colors in both light and dark modes.
- [ ] Do not convey state using color alone (pair with icon or text label).

## 3. Media, Typography & Motion

- [ ] Images have meaningful `alt` (or `alt=""` if decorative) and explicit `width`/`height`.
- [ ] No `user-scalable=no` or `maximum-scale=1` in viewport meta.
- [ ] Respect `@media (prefers-reduced-motion: reduce)`.
- [ ] Headings use `text-wrap: balance`; prose keeps `<= 65ch` and avoids widows/orphans (`text-wrap: pretty`).
- [ ] Numeric comparisons/tables use `font-variant-numeric: tabular-nums`.

## 4. Layout & States

- [ ] Verified at desktop (`1440x900`) and mobile (`390x844`) with zero horizontal overflow.
- [ ] Loading (`Skeleton` preventing CLS), empty, error (with next step), and permission states handled.
- [ ] Async toasts/errors announce via `aria-live="polite"`.
- [ ] `touch-action: manipulation` on interactive controls; `overscroll-behavior: contain` in overlays.
- [ ] Zero console errors or hydration mismatches.
