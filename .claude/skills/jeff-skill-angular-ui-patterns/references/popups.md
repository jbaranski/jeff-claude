# Popups

## Contents

- [The box](#the-box)
- [Edit popup](#edit-popup)
- [Rows in an edit popup](#rows-in-an-edit-popup)
- [List popup](#list-popup)
- [Rules](#rules)

## The box

Every popup uses this one component: a white double-bordered box centered over a dimmed page.

```ts
@Component({
  selector: 'app-popup',
  template: `
    <div class="fixed inset-0 z-50 flex items-center justify-center bg-overlay p-4" (click)="closed.emit()">
      <div
        class="max-h-full w-full overflow-y-auto overscroll-contain border-4 border-double border-line-strong bg-card p-4"
        [class.max-w-sm]="!wide()"
        [class.max-w-md]="wide()"
        (click)="$event.stopPropagation()"
      >
        @if (heading()) {
          <div class="flex items-center justify-between mb-3">
            <p class="text-lg text-muted-foreground">{{ heading() }}</p>
            <span class="text-destructive cursor-pointer ml-4" (click)="closed.emit()">X</span>
          </div>
        }
        <ng-content />
      </div>
    </div>
  `
})
export class Popup {
  // Shown with an X to close. Leave out when the popup has its own Cancel.
  readonly heading = input('');
  readonly wide = input(false);
  // The X, or a click outside the box.
  readonly closed = output();
}
```

| Popup                 | Heading                                                     | Closes with                     | Width  |
| --------------------- | ----------------------------------------------------------- | ------------------------------- | ------ |
| Edit a record         | None; first line names the record and field: `name - field` | `Save`, `Cancel`, click outside | Normal |
| Pick from a list      | Gray heading: `Share "word"`                                | `X`, click outside              | Normal |
| [User](user-popup.md) | Gray heading: `User info`                                   | `X`, click outside              | `wide` |

## Edit popup

Opened by clicking the value in the [table](data-table.md).

<!-- prettier-ignore -->
```html
@if (editing(); as row) {
  <app-popup (closed)="dismissEdit()">
    <div class="mb-4">{{ row.type }} at {{ row.started_at | date: 'M/d/yyyy h:mm a' }} - note</div>
    <label class="block text-sm mb-1">Volume (ml):</label>
    <div class="flex items-center gap-2 mb-2">
      <input
        type="text"
        inputmode="numeric"
        autocomplete="off"
        class="flex-1 px-3 py-2 border border-line rounded-md focus:outline-none focus:ring-2 focus:ring-link"
        [formField]="editForm.volume"
      />
    </div>
    <label class="block text-sm mb-1">Note:</label>
    <div class="flex items-center gap-2 mb-2">
      <input
        type="text"
        autocomplete="off"
        class="flex-1 px-3 py-2 border border-line rounded-md focus:outline-none focus:ring-2 focus:ring-link"
        [formField]="editForm.note"
      />
    </div>
    @if (editError()) {
      <p class="mb-2 pl-1 bg-error">{{ editError() }}</p>
    }
    <div class="flex justify-between">
      <span class="text-link cursor-pointer" (click)="saveEdit()">Save</span>
      <span class="text-destructive cursor-pointer" (click)="editing.set(undefined)">Cancel</span>
    </div>
  </app-popup>
}
```

```ts
readonly editing = signal<Entry | undefined>(undefined);
readonly editError = signal('');
readonly editForm = form(
  signal({ volume: '', note: '' }),
  (f) => {
    validate(f.volume, ({ value }) => (/^\d*$/.test(value().trim()) ? undefined : { kind: 'volume' }));
    maxLength(f.note, 200);
  },
  {
    submission: {
      // Name the first field that is wrong.
      onInvalid: () => this.editError.set('Volume (ml) must be a whole number'),
      action: async (f) => {
        const row = this.editing();
        if (!row) return;
        this.editError.set('');
        try {
          const { volume, note } = f().value();
          const body = { volume_ml: Number(volume) || null, note: note.trim() || null };
          const saved = await firstValueFrom(this.http.patch<Entry>(`${this.url}/${row.id}`, body));
          this.firstPage.value.update(
            (page) => page && { ...page, entries: page.entries.map((e) => (e.id === saved.id ? saved : e)) }
          );
          this.editing.set(undefined);
        } catch {
          this.editError.set("Couldn't save");
        }
      }
    }
  }
);

openEdit(row: Entry): void {
  this.editForm().reset(this.editFields(row));
  this.editError.set('');
  this.editing.set(row);
}

saveEdit(): void {
  void submit(this.editForm);
}

// A click outside the box.
dismissEdit(): void {
  const row = this.editing();
  if (!row) return;
  const saved = this.editFields(row);
  const { volume, note } = this.editForm().value();
  const changed = volume !== saved.volume || note !== saved.note;
  if (changed && !confirm('You have unsaved changes. Are you sure you want to close?')) return;
  this.editing.set(undefined);
}

private editFields(row: Entry) {
  return { volume: `${row.volume_ml ?? ''}`, note: row.note ?? '' };
}
```

- `Save` checks every field, sends them in one request, then closes the popup and updates the row. Nothing is saved before that, and Enter doesn't save.
- An emptied optional field is saved as `null`, which removes the value.
- Keep the button text `Save` while the request runs; the spinner covers the page, and `submit()` ignores a second click.
- Other field types look the same: `type="date"` or `type="datetime-local"` takes the same classes, and a select uses the one in [entry-form.md](entry-form.md).
- Group small related fields in one popup. Label each field; a single field needs no label, because the first line names it.
- More than two actions go in the same row between `Save` and `Cancel`, in `text-success` or `text-warning`.
- A field that doesn't apply to this record stays, disabled, with `[class.bg-muted]`.

## Rows in an edit popup

An extra for a record that holds a short list, such as tags. The rows take the place of the labeled fields; the first line, message, `Save` and `Cancel` stay the same.

<!-- prettier-ignore -->
```html
<datalist id="tag-options">
  @for (key of knownTags(); track key) {
    <option [value]="key"></option>
  }
</datalist>
@for (tag of tags(); track tag.key) {
  <div class="flex items-center gap-2 mb-2">
    <span class="flex-1">#{{ tag.key }}</span>
    <span class="w-20 text-center">{{ tag.emoji }}</span>
    <span class="text-destructive cursor-pointer" (click)="removeTag(tag.key)">X</span>
  </div>
}
<div class="flex items-center gap-2 mb-2">
  <input
    type="text"
    autocomplete="off"
    placeholder="key"
    list="tag-options"
    class="flex-1 min-w-0 px-3 py-2 border border-line rounded-md focus:outline-none focus:ring-2 focus:ring-link"
    [formField]="newTag.key"
  />
  <input
    type="text"
    autocomplete="off"
    placeholder="emoji"
    class="w-20 px-3 py-2 border border-line rounded-md focus:outline-none focus:ring-2 focus:ring-link"
    [formField]="newTag.emoji"
  />
</div>
<div class="mb-2"><span class="text-link cursor-pointer" (click)="addTag()">Add another</span></div>
```

```ts
// A copy of the record's tags; the record changes only when Save succeeds.
readonly tags = signal<Tag[]>([]);
readonly newTag = form(signal({ key: '', emoji: '' }));

// False when the new row is wrong, so Save can stop.
addTag(): boolean {
  const key = this.newTag.key().value().trim().toLowerCase();
  const error = !/^[a-z0-9-]{1,20}$/.test(key)
    ? 'Tag must be 1 to 20 letters, numbers and hyphens'
    : this.tags().some((tag) => tag.key === key)
      ? 'That tag is already on the list'
      : '';
  this.editError.set(error);
  if (error) return false;
  this.tags.update((tags) => [...tags, { key, emoji: this.newTag.emoji().value().trim() }]);
  this.newTag().reset({ key: '', emoji: '' });
  return true;
}

removeTag(key: string): void {
  this.tags.update((tags) => tags.filter((tag) => tag.key !== key));
}
```

- `X` removes the row without asking, because nothing is saved until `Save`.
- `Save` first adds a new row the user typed but didn't add: `if (this.newTag.key().value().trim() && !this.addTag()) return;`. A click outside the box counts it as a change.
- Suggest values already used on other records, minus the ones on this record.
- When each change should save by itself, use [a list the user manages](user-popup.md#managed-list) instead.

## List popup

<!-- prettier-ignore -->
```html
<app-popup [heading]="'Share &quot;' + word() + '&quot;'" (closed)="closed.emit()">
  @if (!friends()) {
    <p class="text-base text-subtle-foreground">Loading...</p>
  } @else {
    <ul class="max-h-48 overflow-y-auto">
      @for (friend of friends(); track friend.display_name) {
        <li class="text-base text-subtle-foreground flex justify-between mt-2">
          <span>{{ friend.display_name }}</span>
          @if (sharedWith().has(friend.display_name)) {
            <span class="text-faint-foreground">sent</span>
          } @else {
            <span class="text-link cursor-pointer" (click)="share(friend.display_name)">share</span>
          }
        </li>
      } @empty {
        <li>No friends yet</li>
      }
    </ul>
  }
  @if (shareError()) {
    <p class="bg-error pl-1 mt-2 text-xs">{{ shareError() }}</p>
  }
</app-popup>
```

The popup stays open after an action; the clicked word changes to what happened (`share` to `sent`).

## Rules

- One popup at a time; never open one from another. Anything that leads elsewhere closes it first.
- Keep the popup in an `@if`, so it is created fresh each time and unsaved edits go when it closes.
- `Cancel` and `X` close at once. Only a click outside asks, and only when an edit popup has changes.
- A successful save closes an edit popup; a failed one leaves it open with the message and the typed values.
- Ask yes/no questions with the browser's `confirm()`, not a popup.
