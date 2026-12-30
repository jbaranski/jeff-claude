---
name: jeff-skill-tailwind-design-system
description: Tailwind CSS v4 standards — CSS-first `@theme`, OKLCH semantic tokens, class-based dark mode, component variant structure, no custom CSS — with a starter theme. Use whenever writing or reviewing Tailwind markup, theming, building components, or migrating from v3.
---

# Tailwind Design System (v4)

- **CSS-first:** tokens live in `@theme` in CSS. No `tailwind.config.*`.
- **Semantic tokens only:** `bg-primary`, `text-muted-foreground`, `border-border`. Never palette values (`bg-blue-500`) or arbitrary ones (`bg-[#3b82f6]`); add a token to `@theme` instead.
- **Dark mode** through `@custom-variant dark (&:where(.dark, .dark *));` and token overrides under `.dark`, not conditionals in components.
- **Components** layer base → variants → sizes → states → overrides. Variants and sizes are maps from a prop value to a class string. States use Tailwind variants (`hover:`, `disabled:`, `data-*:`), not extra CSS.
- **No custom CSS.** If a pattern repeats and can't be a component, define it once with `@utility` in the theme CSS.
- **Responsive** through breakpoints (`sm:`, `md:`, `lg:`) on every layout.
- **Animations** are `--animate-*` tokens with `@keyframes` inside `@theme`, and `@starting-style` for entry. No `tailwindcss-animate`.
- **Accessibility** (ARIA, focus, keyboard, contrast) only when the user asks for it. Otherwise don't add it or report it.

New theme: start from [references/theme.md](references/theme.md). From v3: run `npx @tailwindcss/upgrade` and follow the [upgrade guide](https://tailwindcss.com/docs/upgrade-guide).
