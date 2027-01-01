# Page shell

The app component: a narrow centered column with the app's name, the user's name on the right, the page and a small footer.

<!-- prettier-ignore -->
```html
<ngx-spinner bdColor="rgba(51,51,51,0.8)" size="large" color="#fff" type="ball-grid-beat" [fullScreen]="true" />
<main class="container mx-auto p-4" [class.max-w-2xl]="!isLandingRoute()">
  @if (!isLandingRoute()) {
    <h1 class="text-3xl font-bold mb-4 text-center">App Name</h1>
  }
  @if (isOnAuthRoute() && userLabel()) {
    <div class="mb-2 flex items-center justify-end gap-2">
      <p
        class="text-sm font-light text-faint-foreground cursor-pointer text-right wrap-anywhere"
        (click)="openUserPopup()"
      >
        {{ userLabel() }}
      </p>
    </div>
  }
  <router-outlet />
  <hr class="mt-4 border-line" />
  <footer class="mt-2 mb-2 text-center text-xs font-light text-muted-foreground">
    @if (isOnAuthRoute() && serverVersion()) {
      <p class="mb-1 text-faint-foreground">ui: {{ uiVersion }} | api: {{ serverVersion() }}</p>
    }
    <p>
      Copyright {{ year }}
      <a class="text-link" href="https://www.jeffsoftware.com" target="_blank" rel="noopener noreferrer"
        >Jeff Software</a
      >
      | <a class="text-link" routerLink="/privacy-policy">Privacy Policy</a> | support&#64;jeffsoftware.com
    </p>
  </footer>
</main>
@if (isOnAuthRoute() && userPopupOpen()) {
  <app-user-popup (closed)="userPopupOpen.set(false)" />
}
```

```ts
readonly userPopupOpen = signal(false);

openUserPopup(): void {
  this.settings.settings.reload();
  this.userPopupOpen.set(true);
}
```

## Rules

- **The user's name is the only way into the profile.** It is their email, or `email (group)` when they belong to a family, team or similar. No avatar, menu, settings link or profile page. It opens [the user popup](user-popup.md).
- Opening the popup reloads what it shows, so changes made elsewhere appear.
- Something waiting for the user is a `*` just before their name, and clicking it opens it: `<span class="text-sm font-light text-success cursor-pointer" (click)="openInbox()">*</span>`.
- Each signed-in page starts with `<hr class="border-line" />`, directly under the name.
- When the user has more than one of something the whole page is about, such as babies, the first thing on the page is a select to switch (styled as in [entry-form.md](entry-form.md)). Hide it when there is only one, and remember the choice in `localStorage`.
- The name, version and popup show only on signed-in routes. The landing page has no title or width limit.

## Spinner

ngx-spinner, with `node_modules/ngx-spinner/animations/ball-grid-beat.css` in the `styles` of `angular.json`. An HTTP interceptor shows it for every request unless the request opts out:

```ts
export const SKIP_SPINNER = new HttpContextToken<boolean>(() => false);

export const spinnerInterceptor: HttpInterceptorFn = (req, next) => {
  if (req.context.get(SKIP_SPINNER)) return next(req);
  const spinner = inject(NgxSpinnerService);
  spinner.show();
  // finalize also covers a request cancelled because its component went away.
  return next(req).pipe(finalize(() => spinner.hide()));
};
```

Decide for every new request: the user is waiting for it, so show the spinner; or it runs in the background (version, refreshed totals), so set `context: new HttpContext().set(SKIP_SPINNER, true)`.
