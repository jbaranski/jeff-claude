# Public pages

## Contents

- [Landing page](#landing-page)
- [Sign-in failed](#sign-in-failed)
- [Rules](#rules)

What a visitor sees before signing in. The landing page is the one place with a brand color, rounded cards and shadows; nothing from it goes on a signed-in screen.

## Landing page

Hero, feature cards, then how it works, each divided by a thin line. The [page shell](page-shell.md) adds only its footer here.

<!-- prettier-ignore -->
```html
<!-- Hero -->
<div class="py-12 text-center">
  <div class="mx-auto max-w-2xl">
    <h1 class="text-5xl leading-tight font-black tracking-tight text-foreground">App Name</h1>
    <p class="mt-4 text-xl font-medium text-subtle-foreground">What it does for you, in one short line.</p>
    <p class="mx-auto mt-4 max-w-xl text-base leading-relaxed text-subtle-foreground">
      Two or three sentences on what goes in it and who it is for.
    </p>
    <div class="mt-8 flex flex-col items-center justify-center gap-4 sm:flex-row">
      <a
        routerLink="/sign-up"
        class="w-full rounded-lg bg-brand px-8 py-3.5 text-center text-base font-semibold text-brand-foreground shadow-sm transition-colors hover:bg-brand-strong sm:w-auto"
        >Start your word bank &rarr;</a
      >
    </div>
    <div class="mt-6 flex flex-col items-center justify-center gap-4 sm:flex-row">
      <a
        routerLink="/dashboard"
        class="text-sm font-semibold text-brand-strong underline underline-offset-2"
        >Already a user? Sign in</a
      >
    </div>
  </div>
</div>

<!-- Features -->
<div class="border-t border-border py-12">
  <div class="mx-auto max-w-4xl">
    <h2 class="mb-8 text-center text-3xl font-bold text-foreground">Built for how you actually learn</h2>
    <div class="grid grid-cols-1 gap-5 sm:grid-cols-2">
      <!-- four of these -->
      <div class="rounded-xl border border-border p-6 shadow-sm">
        <h3 class="mb-2 font-semibold text-foreground">Tag it, find it</h3>
        <p class="text-sm leading-relaxed text-subtle-foreground">One or two sentences on what the user gets.</p>
      </div>
    </div>
  </div>
</div>

<!-- How it works -->
<div class="border-t border-border py-12">
  <div class="mx-auto max-w-3xl text-center">
    <h2 class="mb-10 text-3xl font-bold text-foreground">How it works</h2>
    <div class="grid grid-cols-1 gap-10 sm:grid-cols-3">
      <!-- three of these, numbered -->
      <div>
        <div
          class="mx-auto mb-4 flex h-12 w-12 items-center justify-center rounded-full bg-brand text-xl font-bold text-brand-foreground"
        >
          1
        </div>
        <h3 class="mb-2 font-semibold text-foreground">Save a word</h3>
        <p class="text-sm leading-relaxed text-subtle-foreground">One sentence on the step.</p>
      </div>
    </div>
    <!-- the "Start your ..." button again, in the hero's wrapper with mt-10 instead of mt-8 -->
  </div>
</div>
```

If the app has a demo, link it beside both buttons, `Try the demo - no account needed`, as `text-base font-semibold text-brand underline underline-offset-2`.

## Sign-in failed

The only sign-in screen the app has; Cognito's hosted pages do the rest. The code is in `jeff-skill-angular-aws-cognito`.

<!-- prettier-ignore -->
```html
<div class="mx-auto mt-12 max-w-md px-4">
  <p class="bg-error pl-1">Sign-in failed. Please try again.</p>
  <p class="mt-4"><span class="text-link cursor-pointer" (click)="retry()">Sign in</span></p>
</div>
```

## Rules

- The main button says `Start your <thing>`, not "Sign up" or "Get started".
- A signed-in visitor who clicks either link goes straight to the dashboard.
- Claim only what the app does today. No invented reviews, user counts or logos.
- No pricing, navigation bar, images or animation unless the user asks.
