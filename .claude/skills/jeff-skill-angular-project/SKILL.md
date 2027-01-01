---
name: jeff-skill-angular-project
description: Angular standards for v22+ — signal-first, zoneless, Signal Forms, httpResource, pipes, lazy-loading isolation, Vitest, Tailwind only — plus on-demand references for creating or updating an app and its CI. Use whenever writing, changing, testing or reviewing Angular code, and when installing, creating or updating Angular.
---

# Angular

Signal-first and zoneless, on v22 or later (check `package.json`). Where the project's `CLAUDE.md` from `ng new` disagrees with these rules, these win.

## Components and services

- Generate with `ng generate` and keep its names: `user-profile.ts` / `UserProfile`, `auth-guard.ts`, no `.component` / `.service` suffixes. In a folder that already uses suffixes, match it.
- Standalone, without writing `standalone: true`. Never set `changeDetection`; `OnPush` is the default.
- `input()` / `output()`, and `model()` instead of an `input()` + `output()` pair. Host bindings go in the `host` object, not `@HostBinding` / `@HostListener`.
- Import only what the template uses, never `CommonModule`. Class and style bindings, not `ngClass` / `ngStyle`.
- Inline templates for small components. `NgOptimizedImage` with width and height for static images (not inline base64).
- `inject()`, not constructor injection. Business logic lives in services. New singletons use `@Service()`, not `@Injectable({ providedIn: 'root' })`.
- Accessibility work (AXE, WCAG, ARIA, focus, contrast) only when the user asks for it. Otherwise don't add it or report it.

## State and data

- Template state lives in `signal()`, `computed()` or `linkedSignal()`; update with `set` / `update`. `effect()` is for side effects only, never to derive state.
- Never use `ChangeDetectorRef`, `markForCheck()`, `provideZoneChangeDetection()` or `zone.js`. If you seem to need one, the state isn't in a signal yet.
- `NgZone.onStable`, `onMicrotaskEmpty`, `onUnstable` and `isStable` never emit. Use `afterNextRender()` for one-off DOM work and `afterRenderEffect()` for DOM work driven by signals. No `NgZone.run()` / `runOutsideAngular()` in new code; leave it in existing library integrations.
- `httpResource()` for reads, `HttpClient` for mutations.
- Never create a `Subject`, `BehaviorSubject` or `Observable`, and never use the `async` pipe. Convert observables from outside (`Router`, SDKs) with `toSignal()` straight away. A subscription you can't avoid gets `takeUntilDestroyed()`.

## Forms

- New forms use Signal Forms (`@angular/forms/signals`): `signal()` model, `form(model)`, `[formField]`. Initial values are never `null` or `undefined`. Don't also bind `value` or `disabled` on a `[formField]` input.
- Existing reactive forms stay reactive; expose their state with `toSignal(form.valueChanges, { initialValue: form.value })`.

## Templates and styling

- `@if`, `@for` with a meaningful `track`, `@switch`. No arrow functions, globals such as `new Date()`, or side effects in expressions.
- Never call a component method just to format a value. Use pipes: `date:'MM/dd/yyyy':'UTC'` (not `toLocaleDateString()`), `number:'1.1-1'` (not `.toFixed()`), or a custom `@Pipe`.
- Tailwind utilities only, per `jeff-skill-tailwind-design-system`: no component styles, responsive by breakpoint.
- Animate with `animate.enter` / `animate.leave`, not `@angular/animations`.
- Page layout, tables, popups, the user profile, forms and collapsible sections follow `jeff-skill-angular-ui-patterns` exactly.

## Lazy loading

Lazy-load feature routes, and use `@defer` for heavy UI below the fold. A static import in `app.routes.ts` pulls a feature into the main bundle even with `loadComponent`, so never import a feature's classes there or list them in the route's `providers`. A service scoped to a feature is a plain `@Injectable()` in the lazy component's own `providers`.

After route changes, check that the feature appears only under "Lazy chunk files"; passing tests don't prove it:

```bash
npx ng build --configuration development 2>&1 | grep -E "Initial total|Lazy chunk|<feature-name>"
```

## Testing

- Vitest, with `vi.mock` for modules. `await fixture.whenStable()`, never `fixture.detectChanges()`. Don't add `provideZonelessChangeDetection()`; it is the default.
- `provideCheckNoChangesConfig({ exhaustive: true, interval: <ms> })` finds bindings that changed without a signal.

## Dependencies

- Prefer Angular-team libraries; add others only for complex, well-solved problems (AWS, dates, charts).
- `npm ci` for installs, `npm install <package>` only to add or update one. Never bare `npm install`, which can rewrite the lockfile.
- Upgrade with `ng update` and https://angular.dev/update-guide; never edit Angular versions by hand.
- Configuration goes in `environment` files, never secrets.
- Before calling work done, `ng build` and the tests pass.

## References (read on demand)

| Read                                                         | When                                               |
| ------------------------------------------------------------ | -------------------------------------------------- |
| [references/setup.md](references/setup.md)                   | Installing or updating the CLI, or creating an app |
| [references/github-actions.md](references/github-actions.md) | Creating or changing the CI workflow               |

Related skills: `jeff-skill-angular-aws-cognito` for sign-in, `jeff-skill-angular-netlify` for deployment. Per-topic API detail: https://github.com/angular/skills.
