# First-time setup

What a signed-in user sees instead of the page when they have nothing yet, such as no family, team or project. It is a [user popup](user-popup.md) without the popup: gray headings between rules, and small labeled inputs with blue words.

<!-- prettier-ignore -->
```html
<h2 class="text-xl italic mb-4 mt-4 text-foreground">Get started</h2>

<hr class="my-4 border-line" />
<p class="text-lg text-muted-foreground mb-3">Start a family</p>
<div class="mt-3 flex items-center gap-2">
  <span class="text-base text-muted-foreground whitespace-nowrap">Family name:</span>
  <input
    autocomplete="off"
    placeholder="Enter name"
    class="w-32 px-2 py-1 border border-line rounded-md focus:outline-none focus:ring-2 focus:ring-link text-base"
    [formField]="startForm.name"
  />
</div>
<div class="mt-3">
  <span class="text-link cursor-pointer text-base" (click)="start()">Start</span>
</div>
@if (startError()) {
  <p class="bg-error pl-1 mt-2 text-xs">{{ startError() }}</p>
}

<hr class="my-4 border-line" />
<p class="text-lg text-muted-foreground mb-3">Join a family</p>
<div class="mt-3 flex items-center gap-2">
  <span class="text-base text-muted-foreground whitespace-nowrap">Join code:</span>
  <input
    autocomplete="off"
    placeholder="Enter code"
    class="w-32 px-2 py-1 border border-line rounded-md focus:outline-none focus:ring-2 focus:ring-link text-base"
    [formField]="joinForm.code"
  />
  <span class="text-link cursor-pointer text-base" (click)="join()">Join</span>
</div>
@if (joinError()) {
  <p class="bg-error pl-1 mt-2 text-xs">{{ joinError() }}</p>
}
```

- One section per way to begin, each with its own form, action and message.
- Ask only for what the app can't work without. Everything else is set later, in the user popup.
- A section with one field has its action on the same line; with more, the action goes on its own line below.
- Blank fields do nothing. On success the page takes this screen's place: no welcome message, steps or tour.
- The user's name still opens the user popup, without the sections that need the missing data.
