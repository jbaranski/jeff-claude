---
name: jeff-skill-angular-aws-cognito
description: AWS Cognito in an Angular app, using Amplify v6 and the hosted UI — sign-in, sign-up, route guard, sending the ID token to the API, custom token claims, and per-user limits, including their CDK and Go parts. Use when adding login, sign-out or route protection, or when adding, reading or acting on a token claim, role, plan, quota or limit.
---

# Angular + AWS Cognito (Amplify v6, hosted UI)

Sign-in uses the Cognito **hosted UI** with the OAuth authorization code flow. No embedded login form, no `@aws-amplify/ui-angular`.

The code follows `jeff-skill-angular-project`.

## Contract with the backend

- API calls send the Cognito **ID token** (not the access token) in the `Authorization` header as the raw token string — **no `Bearer` prefix**. The API Gateway Cognito authorizer must be configured for ID tokens.
- The token is attached only to requests for `environment.api`, never to third-party URLs.

## Rules

- Use the latest `aws-amplify` v6. `Amplify.configure()` runs in `main.ts` before bootstrap, and `aws-amplify/auth/enable-oauth-listener` is imported there to complete the code exchange.
- One `Auth` service wraps Amplify; nothing else imports `aws-amplify/auth`.
- Add `canActivate: [authGuard]` to every protected route. There is no sign-in page: the guard, or a button calling `Auth.signIn()`, redirects to the hosted UI.
- The callback page waits for Amplify's `signInWithRedirect` Hub event.
- The interceptor adds the token; no per-call token handling.

## Testing

- Mock `aws-amplify/auth` (`fetchAuthSession`, `signInWithRedirect`, `signOut`) with `vi.mock`; never hit Cognito from unit tests.
- Cover: guard allows with tokens and redirects without; interceptor adds the header only for `environment.api`; callback navigates on `signInWithRedirect` and shows the error state on failure.

## References (read on demand)

| Read                                                     | When                                                                               |
| -------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| [references/setup.md](references/setup.md)               | First-time setup, with all the code                                                |
| [references/token-claims.md](references/token-claims.md) | Adding, setting, reading or acting on a custom claim in the CDK stack, API or page |
| [references/usage-limits.md](references/usage-limits.md) | Limiting how many records a user can have                                          |
