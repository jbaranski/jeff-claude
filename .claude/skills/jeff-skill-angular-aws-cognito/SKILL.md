---
name: jeff-skill-angular-aws-cognito
description: Integrate AWS Cognito authentication into a zoneless, signal-based Angular app using AWS Amplify v6 and the Cognito hosted UI — Amplify setup, auth service, functional guard, OAuth callback and an interceptor that attaches the ID token to API calls — plus custom token claims and per-user limits across CDK, the Go API and the page. Use when adding login, sign-out or route protection to an Angular app with AWS Cognito, or when adding, reading or acting on a token claim, role, plan, quota or limit in any part of that app.
---

# Angular + AWS Cognito (Amplify v6, hosted UI)

Authentication uses Cognito User Pools through the **hosted UI** with the OAuth 2.0 authorization code flow (Amplify adds PKCE automatically). There is no embedded login form and no `@aws-amplify/ui-angular`.

The code follows the Angular conventions in `jeff-skill-angular-project`: standalone, zoneless, `inject()`, signals, lazy-loaded routes, current CLI file naming (`auth.ts` / `Auth`, `auth-guard.ts`, `auth-interceptor.ts`), `@Service()` singletons and default `OnPush` change detection.

## Contract with the backend

- API calls send the Cognito **ID token** (not the access token) in the `Authorization` header as the raw token string — **no `Bearer` prefix**. The API Gateway Cognito authorizer must be configured for ID tokens.
- The token is attached only to requests for `environment.api`, never to third-party URLs.

If the backend expects something else, change the interceptor, not every call site.

## Rules

- Use the latest `aws-amplify` v6. `Amplify.configure()` runs in `main.ts` before bootstrap, and `aws-amplify/auth/enable-oauth-listener` is imported there to complete the code exchange.
- One `Auth` service wraps Amplify; nothing else imports `aws-amplify/auth`.
- Add `canActivate: [authGuard]` to every protected route. There is no sign-in page: the guard, or a button calling `Auth.signIn()`, redirects to the hosted UI.
- The callback page waits for Amplify's `signInWithRedirect` Hub event; it never assumes the exchange has finished.
- Reads then use `httpResource()` and mutations use `HttpClient`; both go through the interceptor, so there is no per-call token handling.

## Testing

- Mock `aws-amplify/auth` (`fetchAuthSession`, `signInWithRedirect`, `signOut`) with `vi.mock`; never hit Cognito from unit tests.
- Cover: guard allows with tokens and redirects without; interceptor adds the header only for `environment.api`; callback navigates on `signInWithRedirect` and shows the error state on failure.

## References (read on demand)

| Read                                                     | When                                                                               |
| -------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| [references/setup.md](references/setup.md)               | First-time setup, with all the code                                                |
| [references/token-claims.md](references/token-claims.md) | Adding, setting, reading or acting on a custom claim in the CDK stack, API or page |
| [references/usage-limits.md](references/usage-limits.md) | Limiting how many records a user can have                                          |
