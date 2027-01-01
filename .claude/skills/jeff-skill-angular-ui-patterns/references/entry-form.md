# Entry form and info lines

## Fields

Text and date inputs are full width with a placeholder and no label. Selects are small, with a label above. Each sits in its own `mt-4` block.

<!-- prettier-ignore -->
```html
<div class="mt-4">
  <label class="block text-sm mb-1">Type:</label>
  <select class="border border-line pl-2 pr-8 py-1 rounded text-sm" [formField]="entryForm.type">
    <option value="">Choose...</option>
    @for (type of types(); track type) {
      <option [value]="type">{{ type }}</option>
    }
  </select>
</div>
<div class="mt-4 flex gap-2">
  <input
    type="text"
    autocomplete="off"
    placeholder="Optional note..."
    class="flex-1 px-3 py-2 border border-line rounded-md focus:outline-none focus:ring-2 focus:ring-link"
    [formField]="entryForm.note"
  />
</div>
<div class="mt-4">
  <button
    type="button"
    class="border border-line-strong bg-line px-4 py-2 text-sm cursor-pointer"
    [disabled]="entryForm().submitting()"
    (click)="save()"
  >
    Save
  </button>
</div>
@if (saveError()) {
  <p class="mt-4 pl-1 bg-error text-sm">{{ saveError() }}</p>
}
```

- The form sits above the list it adds to, on the same page. With more than one field, put it in a [collapsible section](collapsible-section.md).
- A form with one text field has no button: Enter saves, and the placeholder says so (`Enter a word and press enter...`).
- Placeholders end in `...`; an optional field's starts with `Optional`.
- Dates use `type="datetime-local"` or `type="date"`, with `cursor-text`. Numbers use `type="text" inputmode="numeric"`.
- A field that doesn't apply stays, disabled, with `[class.bg-muted]`.
- After a save, clear the fields, keep the chosen select value and reload the list. Show no success message; the new row is the confirmation.
- Show one message at a time, naming the first field that is wrong: `Choose a type`. Changing any field clears it.

### Limit reached

When the user can't add any more, say so under the form and disable its fields. They can still view, edit and delete. For a limit on the whole account, the user's sign-in token says when it is reached: see `references/token-claims.md` in `jeff-skill-angular-aws-cognito`.

```html
<p class="mt-4 pl-1 bg-error text-sm">Word limit reached - contact support&#64;jeffsoftware.com</p>
```

Inside a popup, a gray line takes the place of the add row: `<p class="mt-3 text-xs font-light text-subtle-foreground">List is full (20 types).</p>`

## Info lines

Figures about the list are plain lines, not cards, tiles or charts. The figure is the darkest part, a date is lighter, and `?` stands for a value that hasn't loaded.

<!-- prettier-ignore -->
```html
<p class="mt-3 text-base text-foreground">
  <span class="text-muted-foreground">Next bottle:</span>&ngsp;
  @if (nextBottle(); as time) {
    <span class="text-subtle-foreground">{{ time | date: 'M/d/yyyy' }}</span>
    {{ time | date: 'h:mm a' }}
    @if (pastDue()) {
      <span class="text-destructive">(past due)</span>
    }
  } @else {
    ?
  }
</p>
```

- Separate groups of lines with a half-width rule: `<hr class="my-4 w-1/2 border-line" />`.
- While figures catch up with a change in the background, show `<span class="text-xs text-warning">*</span>` beside the section's heading, and skip the spinner.
