# Popups

## Contents

- [The box](#the-box)
- [Edit popup](#edit-popup)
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
readonly editForm = form(signal({ volume: '', note: '' }), {
  submission: {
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
});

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

Validate each field in the form's schema and show the message in `editError` from `onInvalid`.

- Group small related fields in one popup. Label each field; a single field needs no label, because the first line names it.
- More than two actions go in the same row between `Save` and `Cancel`, in `text-success` or `text-warning`.
- A field that doesn't apply to this record stays, disabled, with `[class.bg-muted]`.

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
