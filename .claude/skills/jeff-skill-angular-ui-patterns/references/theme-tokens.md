# Theme tokens

Install the forms plugin; the selects, checkboxes and inputs depend on it:

```bash
npm install --save-dev @tailwindcss/forms
```

Add this to the main stylesheet. Start from the theme in `jeff-skill-tailwind-design-system`, and where it already has one of these tokens, use the value here.

```css
@plugin '@tailwindcss/forms';

@theme {
  /* Text, from strongest to lightest: foreground, muted, subtle, faint */
  --color-subtle-foreground: oklch(55.1% 0.027 264.364); /* values, hint text */
  --color-faint-foreground: oklch(70.7% 0.022 261.325); /* user name, tags, unavailable actions */

  --color-line: oklch(87.2% 0.01 258.338); /* rules, input borders, the Save button */
  --color-line-strong: oklch(70.7% 0.022 261.325); /* double borders */
  --color-overlay: oklch(0% 0 0 / 0.5); /* behind a popup */

  --color-link: oklch(62.3% 0.214 259.815);
  --color-visited: oklch(62.7% 0.265 303.9);
  --color-destructive: oklch(57.7% 0.245 27.325);
  --color-warning: oklch(70.5% 0.213 47.604);
  --color-success: oklch(72.3% 0.219 149.579);

  --color-error: oklch(88.5% 0.062 18.334); /* behind an error message */
  --color-highlight: oklch(90.5% 0.182 98.111); /* behind [remove ... filter] */
  --color-highlight-foreground: oklch(50.5% 0.213 27.518);

  /* Landing page only */
  --color-brand: oklch(52.7% 0.154 150.069);
  --color-brand-strong: oklch(44.8% 0.119 151.328);
  --color-brand-foreground: oklch(100% 0 0);
}
```

The patterns also use `foreground`, `muted-foreground`, `muted`, `card` and `border` from the starting theme. They were designed for light mode only; don't add dark mode unless the user asks.
