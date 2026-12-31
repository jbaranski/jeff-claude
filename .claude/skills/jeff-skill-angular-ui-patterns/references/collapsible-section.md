# Collapsible section

A heading with a chevron that opens and closes the content below it.

<!-- prettier-ignore -->
```html
<button
  type="button"
  class="flex items-center gap-1 text-foreground text-lg font-bold cursor-pointer"
  (click)="showDetails.set(!showDetails())"
>
  <svg
    class="w-5 h-5 text-muted-foreground transition-transform"
    [class.rotate-90]="showDetails()"
    viewBox="0 0 20 20"
    fill="currentColor"
  >
    <path
      fill-rule="evenodd"
      d="M7.21 14.77a.75.75 0 0 1 .02-1.06L11.168 10 7.23 6.29a.75.75 0 1 1 1.04-1.08l4.5 4.25a.75.75 0 0 1 0 1.08l-4.5 4.25a.75.75 0 0 1-1.06-.02Z"
      clip-rule="evenodd"
    />
  </svg>
  Details
</button>
@if (showDetails()) {
  <!-- section content -->
}
```

```ts
readonly showDetails = signal(true);
```

## Rules

- **Ask the user first**, for each section, unless they already said: does it start open or closed, and does it need a user setting for that? Don't save the state unless asked.
- The label is a fixed noun ("New entry"), never "Show ..." / "Hide ...". Only the chevron shows the state: right when closed, down when open.
- The whole heading is the click target.
- One boolean signal per section; sections open and close independently.
- Content goes in `@if`, not hidden with CSS. The section's save button and error message go inside it too.
- Controls that also affect content outside the section stay outside the `@if`.
- Form state lives in the parent component, outside the `@if`, so typed values survive a close and reopen.
- Minor toggle inside a section: on the button, replace `text-foreground text-lg font-bold` with `text-link text-sm font-medium`; drop `text-muted-foreground` from the chevron.
- If the app's `@theme` lacks a color used here (`foreground`, `muted-foreground`, `link`), add it. `--color-link` is `oklch(62.3% 0.214 259.815)`.
- Inline SVG only, no icon library or text character.
- No ARIA or keyboard code unless the user asks for accessibility.
- Where the screen spaces blocks with `mt-4`, wrap the button in `<div class="mt-4">` and put top margins on the blocks inside the `@if`, so closing leaves no gap.

## With a user setting

The setting holds the starting state, not the last open or close.

```ts
// Until the settings load, use the setting's default.
private readonly detailsCollapsed = computed(() => this.settings.current()?.details_collapsed ?? false);
readonly showDetails = linkedSignal(() => !this.detailsCollapsed());
```

- Keep the separate `computed()`: without it, reloading or saving any other setting resets the section.
- Changing the setting opens or closes the section at once.
- The section may flip once when the settings load. Accept it; write no code for it.

## Values that build on their own last result

Angular doesn't update a value nothing on screen reads. A `linkedSignal` that uses `previous` (such as a running total) therefore misses changes while its section is closed. Read it above the `@if`; other values catch up on reopening and don't need this.

<!-- prettier-ignore -->
```html
@let total = runningTotal();
@if (showDetails()) {
  <p>{{ total }}</p>
}
```

## Tests

- Content is present when open and gone when closed; the label and everything outside stay the same.
- `rotate-90` follows the state.
- Typed values survive a close and reopen.
- User setting: the state before and after the settings load; changing it applies at once; reloading or saving another setting leaves the section alone.
- Value read above the `@if`: a change made while closed shows after reopening.
