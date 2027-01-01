# Data table

## Contents

- [Table](#table)
- [Cells](#cells)
- [Filter](#filter)
- [Loading, more and empty](#loading-more-and-empty)
- [State](#state)
- [Rules](#rules)

## Table

Full width, double borders on every cell, almost no padding.

<!-- prettier-ignore -->
```html
<div class="overflow-x-auto" [class.mt-4]="!show()" [class.mt-2]="show()">
  <table class="w-full border-double border-4 border-line-strong">
    <thead>
      <tr class="border-double border-4 border-line-strong">
        <th class="border-double border-4 border-line-strong px-0 py-0">Time</th>
        <th class="border-double border-4 border-line-strong px-0 py-0">Type</th>
        <th class="border-double border-4 border-line-strong px-0 py-0">Note</th>
        <th class="border-double border-4 border-line-strong px-0 py-0">By</th>
        <th class="border-double border-4 border-line-strong px-0 py-0"></th>
      </tr>
    </thead>
    <tbody>
      @for (row of list()?.entries; track row.id) {
        <tr class="border-double border-4 border-line-strong text-center">
          <td class="px-0 py-0 border-double border-4 border-line-strong">
            {{ row.started_at | date: 'M/d/yyyy h:mm a' }}
          </td>
          <td class="px-0 py-0 border-double border-4 border-line-strong">
            <span class="cursor-pointer mr-1 text-faint-foreground" (click)="show.set(row.type)">{{ row.type }}</span>
          </td>
          <td class="px-1 py-0 border-double border-4 border-line-strong text-left" (click)="openEdit(row)">
            {{ row.note }}
          </td>
          <td class="px-0 py-0 border-double border-4 border-line-strong">{{ row.logged_by }}</td>
          <td
            class="px-1 py-0 border-double border-4 border-line-strong text-destructive cursor-pointer"
            (click)="remove(row)"
          >
            X
          </td>
        </tr>
      }
    </tbody>
  </table>
</div>
```

## Cells

| Cell                   | How                                                                                                                                                          |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Short value            | Centered, `px-0`                                                                                                                                             |
| Free text, tags        | `px-1 text-left`                                                                                                                                             |
| Editable value         | The whole cell opens an [edit popup](popups.md#edit-popup), empty or not. Normal text and cursor                                                             |
| Value that filters     | Faint text, as Type above. In an editable cell, call `$event.stopPropagation()`                                                                              |
| Link to another site   | `class="text-link visited:text-visited underline underline-offset-4" target="_blank"`                                                                        |
| Row action             | One column each, last, with an empty heading; the whole cell is the target. `+` or a lowercase word in `text-link`; `X` in `text-destructive` is always last |
| Note beside a value    | `ml-1 text-sm` in `text-warning` or `text-success`, such as `(sp?)`                                                                                          |
| Row that isn't current | `[class.bg-muted]` on the row, such as an entry in the future                                                                                                |
| Value to stand out     | `[class.font-bold]` on the cell, such as today's times                                                                                                       |

On a phone the text wraps. If only a date makes the table too wide, show the time only from `md` up:

```html
<span class="hidden md:block">{{ row.updated_at | date: 'M/d/yy h:mm a' }}</span
><span class="block md:hidden">{{ row.updated_at | date: 'M/d/yy' }}</span>
```

### Many columns

When the columns don't fit a phone even with wrapped text (usually six or more), the table scrolls sideways inside its `overflow-x-auto` box and the page stays still:

- Add `whitespace-nowrap` to the `<table>`, so columns keep their width instead of squeezing.
- Give free-text cells `min-w-48 whitespace-normal`, so a long note wraps instead of making the table huge.
- Put the column that identifies the record first, and show the full date and time.

## Filter

A select above the table, a click on a value in a row, or both. The line with `[remove ... filter]` always shows while a filter is on.

<!-- prettier-ignore -->
```html
<div class="mt-4">
  <label class="block text-sm mb-1">Show:</label>
  <select
    #showSelect
    class="border border-line pl-2 pr-8 py-1 rounded text-sm"
    (change)="show.set(showSelect.value)"
  >
    <option value="" [selected]="!show()">All</option>
    @for (type of types(); track type) {
      <option [value]="type" [selected]="type === show()">{{ type }}</option>
    }
  </select>
</div>
@if (show()) {
  <p class="mt-2 text-sm font-light">
    {{ show() }}
    <span
      class="ml-1 text-sm font-bold text-highlight-foreground bg-highlight px-1 cursor-pointer"
      (click)="show.set('')"
      >[remove type filter]</span
    >
  </p>
}
```

If the user asks for a `Bold filter text` setting, it is on by default; off replaces the colors, weight and padding with `text-faint-foreground font-light`.

## Loading, more and empty

Under the table. While the first page loads, the table shows its headings alone. An empty list shows its message instead of the table.

<!-- prettier-ignore -->
```html
@if (firstPage.error() || loadMoreFailed()) {
  <p class="mt-4 pl-1 bg-error text-sm">Couldn't load entries.</p>
}
@if (list()?.entries?.length === 0) {
  <p class="mt-4 text-xs font-light text-subtle-foreground text-center">
    {{ show() ? 'No ' + show() + ' entries.' : 'No entries yet.' }}
  </p>
} @else if (list() || firstPage.isLoading()) {
  <!-- table -->
  @if (deleteError()) {
    <p class="mt-4 pl-1 bg-error text-sm">{{ deleteError() }}</p>
  }
  @if (!list()) {
    <p class="mt-4 text-xs font-light text-subtle-foreground text-center">Loading records...</p>
  } @else if (list()?.paging; as paging) {
    <p class="mt-4 text-xs font-light text-link text-center cursor-pointer" (click)="loadMore(paging)">
      Click to load more records...
    </p>
  } @else {
    <p class="mt-4 text-xs font-light text-subtle-foreground text-center">All records loaded...</p>
  }
}
```

## State

`EntriesPage` is `{ entries: Entry[]; paging: string | null }`, where `paging` is the API's cursor for the next page.

```ts
readonly show = signal('');
// Reloads from the first page when the filter changes.
readonly firstPage = httpResource<EntriesPage>(() => this.listUrl(null));
readonly list = computed(() => (this.firstPage.hasValue() ? this.firstPage.value() : undefined));
readonly deleteError = linkedSignal({ source: this.list, computation: () => '' });
readonly loadMoreFailed = linkedSignal({ source: this.list, computation: () => false });

async loadMore(paging: string): Promise<void> {
  this.loadMoreFailed.set(false);
  const url = this.listUrl(null);
  try {
    const next = await firstValueFrom(this.http.get<EntriesPage>(this.listUrl(paging)));
    // Unless the filter changed meanwhile.
    if (url !== this.listUrl(null)) return;
    this.firstPage.value.update((page) => page && { ...next, entries: [...page.entries, ...next.entries] });
  } catch {
    this.loadMoreFailed.set(true);
  }
}

async remove(row: Entry): Promise<void> {
  const time = formatDate(row.started_at, 'M/d/yyyy h:mm a', 'en-US');
  if (!confirm(`Are you sure you want to delete ${row.type} at ${time}?`)) return;
  this.deleteError.set('');
  try {
    await firstValueFrom(this.http.delete<void>(`${this.url}/${row.id}`));
    this.firstPage.reload();
  } catch {
    this.deleteError.set("Couldn't delete");
  }
}
```

## Rules

- Newest first. The API orders the list; the app never sorts or moves rows.
- Paging is always the click-to-load line: no page numbers, no infinite scroll.
- No sort arrows, search box, checkboxes, row numbers, striping or row hover.
- After adding or deleting a record, or changing what the list is ordered by, reload the first page. After any other edit, update the row in place so loaded pages stay.
- Short lists inside a popup use the same table, without the filter or the lines below it.
