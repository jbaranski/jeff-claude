# User popup

## Contents

- [Popup](#popup)
- [Editable line](#editable-line)
- [Settings](#settings)
- [Codes](#codes)
- [Members](#members)
- [Managed list](#managed-list)
- [Rules](#rules)

The user's whole profile, opened by clicking [their name](page-shell.md). It is a wide [popup](popups.md) of `label: value` lines: a darker label, a lighter value and a blue word to change it. Sections have a gray heading and a rule between them.

## Popup

```ts
@Component({
  selector: 'app-user-popup',
  imports: [DatePipe, EditableLine, Popup],
  template: `
    <app-popup heading="User info" [wide]="true" (closed)="closed.emit()">
      <p class="mt-3 wrap-anywhere text-base text-subtle-foreground">
        <span class="text-muted-foreground">Email:</span> {{ email.hasValue() ? email.value() : '' }}
      </p>
      @if (settings.current(); as mine) {
        <app-editable-line label="Display name" [value]="mine.display_name" [save]="saveDisplayName" />
        <p class="mt-3 text-base text-subtle-foreground">
          <span class="text-muted-foreground">Member since:</span>
          {{ mine.created_at | date: 'MM/dd/yyyy' : 'UTC' }}
        </p>

        <hr class="my-4 border-line" />
        <p class="text-lg text-muted-foreground mb-3">Settings</p>
        <label class="mt-3 block">
          <span class="text-base text-muted-foreground">Weekly summary email:</span>
          <input
            #weeklyInput
            type="checkbox"
            class="ml-2"
            [checked]="weeklySummary()"
            (change)="weeklySummary.set(weeklyInput.checked)"
          />
        </label>
        <div class="mt-3">
          <span class="text-link cursor-pointer text-base" (click)="saveSettings()">Save</span>
        </div>
        @if (saveError()) {
          <p class="bg-error pl-1 mt-2 text-xs">{{ saveError() }}</p>
        }
      } @else if (settings.settings.error()) {
        <p class="bg-error pl-1 mt-3 text-xs">Failed to load settings.</p>
      }
      <!-- the app's own sections: codes, members, lists -->
    </app-popup>
  `
})
export class UserPopup {
  private readonly auth = inject(Auth);
  protected readonly settings = inject(SettingsStore);
  readonly closed = output();
  protected readonly email = resource({ loader: () => this.auth.email() });
  // Not saved until Save.
  protected readonly weeklySummary = linkedSignal(() => !!this.settings.current()?.contact_weekly_summary);
  protected readonly saveError = signal('');

  protected readonly saveDisplayName = (display_name: string) =>
    this.settings.save({ display_name, contact_weekly_summary: this.weeklySummary() });

  protected async saveSettings(): Promise<void> {
    this.saveError.set('');
    try {
      await this.saveDisplayName(this.settings.current()!.display_name);
    } catch {
      this.saveError.set("Couldn't save");
    }
  }
}
```

Keep this order: email, display name and member since; then `Settings`; then the app's own sections.

## Editable line

`label: value edit`, where `edit` turns the value into a small field with `save`. Use it for every single value a user can change in the popup.

```ts
@Component({
  selector: 'app-editable-line',
  imports: [FormField],
  template: `
    @if (editing()) {
      <div class="mt-3 flex items-center gap-2">
        <span class="whitespace-nowrap text-muted-foreground">{{ label() }}:</span>
        @if (options(); as names) {
          <select class="border border-line pl-2 pr-8 py-1 rounded text-sm" [formField]="editForm.text">
            @for (name of names; track name) {
              <option [value]="name">{{ name }}</option>
            }
          </select>
        } @else {
          <input
            class="w-32 px-2 py-1 border border-line rounded-md focus:outline-none focus:ring-2 focus:ring-link text-base"
            autocomplete="off"
            [formField]="editForm.text"
          />
        }
        <span class="text-link cursor-pointer text-base" (click)="submit()">save</span>
      </div>
      @if (error()) {
        <p class="bg-error pl-1 mt-2 text-xs">{{ error() }}</p>
      }
    } @else {
      <p class="mt-3 wrap-anywhere text-base text-subtle-foreground">
        <span class="text-muted-foreground">{{ label() }}:</span>
        <span class="ml-1">{{ value() }}</span>
        @if (editable()) {
          <span class="text-link cursor-pointer text-base ml-1" (click)="edit()">edit</span>
        }
      </p>
    }
  `
})
export class EditableLine {
  readonly label = input.required<string>();
  readonly value = input.required<string>();
  readonly save = input.required<(value: string) => Promise<void>>();
  // False for users who may see the value but not change it.
  readonly editable = input(true);
  // With options, the field is a select of them.
  readonly options = input<string[]>();
  protected readonly editing = signal(false);
  protected readonly error = signal('');

  protected readonly editForm = form(signal({ text: '' }), {
    submission: {
      action: async (f) => {
        const text = f.text().value().trim();
        if (!text) return;
        this.error.set('');
        try {
          await this.save()(text);
          this.editing.set(false);
        } catch {
          this.error.set("Couldn't save");
        }
      }
    }
  });

  protected edit(): void {
    this.error.set('');
    this.editForm().reset({ text: this.value() });
    this.editing.set(true);
  }

  protected submit(): void {
    void submit(this.editForm);
  }
}
```

Adding something uses the same row, with `add` in place of `save`. It either always shows, under its [list](#managed-list), or opens from a blue `New baby` line.

## Settings

Checkboxes, each on its own line after its label, saved together by one `Save`. One store is shared by the popup and every screen that reads a setting:

```ts
@Service()
export class SettingsStore {
  private readonly http = inject(HttpClient);
  private readonly url = `${environment.api}/settings`;

  readonly settings = httpResource<Settings>(() => this.url);
  readonly current = computed(() => (this.settings.hasValue() ? this.settings.value() : undefined));

  async save(changes: Omit<Settings, 'created_at'>): Promise<void> {
    await firstValueFrom(this.http.put<void>(this.url, changes));
    this.settings.update((s) => s && { ...s, ...changes });
  }
}
```

A saved setting applies at once. Saving the display name also saves the checkboxes as they stand, because the API takes all settings together.

## Codes

An invite or join code is bold, with `copy`. `Generate` is unavailable while a code exists.

<!-- prettier-ignore -->
```html
@if (code()) {
  <p class="mt-3 text-base text-subtle-foreground">
    <span class="text-muted-foreground">Invite code: </span><strong>{{ code() }}</strong>
    <span class="text-link cursor-pointer text-base ml-1" (click)="copy()">{{ copied() ? 'copied!' : 'copy' }}</span>
  </p>
}
<div class="mt-3">
  <span
    class="text-base"
    [class]="code() ? 'text-faint-foreground' : 'text-link cursor-pointer'"
    (click)="generate()"
    >Generate invite code</span
  >
</div>
```

`copied!` shows for two seconds.

## Members

<!-- prettier-ignore -->
```html
<hr class="my-4 border-line" />
<p class="text-lg text-muted-foreground mb-3">Members</p>
<ul class="max-h-48 overflow-y-auto">
  @for (member of members(); track $index) {
    <li class="text-base text-subtle-foreground flex items-center gap-1 mt-2">
      <span>{{ member.display_name }}</span>
      @if (member.role === 'admin') {
        <span>(admin)</span>
      } @else if (isAdmin()) {
        <span class="text-destructive cursor-pointer" (click)="remove(member)">X</span>
      }
    </li>
  }
</ul>
@if (removeError()) {
  <p class="bg-error pl-1 mt-2 text-xs">{{ removeError() }}</p>
}
```

The `X` sits right after the name. Other actions go at the far right as blue lowercase words: add `justify-between` to the `<li>`, group the name and `X` in one `flex items-center gap-1` span, and the words in a `flex items-center gap-3` span.

## Managed list

A list of names the user adds to and deletes from, such as entry types: a small [table](data-table.md) with an add row that is always there. Each add and delete saves at once.

<!-- prettier-ignore -->
```html
<hr class="my-4 border-line" />
<p class="text-lg text-muted-foreground mb-3">Entry types</p>
<table class="w-full border-double border-4 border-line-strong">
  <thead>
    <tr class="border-double border-4 border-line-strong">
      <th class="border-double border-4 border-line-strong px-0 py-0">Type</th>
      <th class="border-double border-4 border-line-strong px-0 py-0"></th>
    </tr>
  </thead>
  <tbody>
    @for (type of types(); track type) {
      <tr class="border-double border-4 border-line-strong text-center">
        <td class="px-0 py-0 border-double border-4 border-line-strong">{{ type }}</td>
        <td
          class="px-1 py-0 border-double border-4 border-line-strong text-destructive cursor-pointer"
          (click)="removeType(type)"
        >
          X
        </td>
      </tr>
    }
  </tbody>
</table>
@if (deleteTypeError()) {
  <p class="bg-error pl-1 mt-2 text-xs">{{ deleteTypeError() }}</p>
}
@if (types().length >= 20) {
  <p class="mt-3 text-xs font-light text-subtle-foreground">List is full (20 types).</p>
} @else {
  <div class="mt-3 flex items-center gap-2">
    <span class="whitespace-nowrap text-muted-foreground">New type:</span>
    <input
      class="w-32 px-2 py-1 border border-line rounded-md focus:outline-none focus:ring-2 focus:ring-link text-base"
      autocomplete="off"
      placeholder="Enter name"
      [formField]="typeForm.name"
    />
    <span class="text-link cursor-pointer text-base" (click)="addType()">add</span>
  </div>
  @if (addTypeError()) {
    <p class="bg-error pl-1 mt-2 text-xs">{{ addTypeError() }}</p>
  }
}
```

After an add, clear the field and show the new row. When a name can't be deleted because records use it, say so: `Entries use this type, so it can't be deleted.`

## Rules

- Actions beside a value are lowercase (`edit`, `save`, `add`, `copy`); an action on its own line is capitalized (`Save`, `Generate invite code`).
- Don't show an action the user isn't allowed to use. Show it faint only when it is unavailable for now.
