# Cognito Setup

## Contents

- Install
- Configuration values
- Configure Amplify before bootstrap
- Auth service
- Guard
- OAuth callback
- Sign-up
- Routes
- Attach the token to API calls

## Install

```bash
npm install aws-amplify
```

Use the latest v6 release.

## Configuration values

| Key                 | Value                                                                       |
| ------------------- | --------------------------------------------------------------------------- |
| User Pool ID        | `<USER_POOL_ID>`                                                            |
| User Pool Client ID | `<USER_POOL_CLIENT_ID>` (no secret)                                         |
| OAuth domain        | `<COGNITO_DOMAIN>` (e.g. `auth.example.com`)                                |
| Scopes              | `email`, `openid`                                                           |
| Redirect sign-in    | dev `http://localhost:4200/callback`, prod `https://<PROD_DOMAIN>/callback` |
| Redirect sign-out   | dev `http://localhost:4200`, prod `https://<PROD_DOMAIN>`                   |

Both redirect URLs for each environment must also be registered on the Cognito app client.

**`src/environments/environment.ts`** (and `environment.prod.ts` with the production URLs):

```typescript
export const environment = {
  api: 'https://<API_ID>.execute-api.<REGION>.amazonaws.com/<STAGE>',
  userPoolId: '<USER_POOL_ID>',
  userPoolClientId: '<USER_POOL_CLIENT_ID>',
  oauthDomain: '<COGNITO_DOMAIN>',
  oauthRedirectSignIn: 'http://localhost:4200/callback',
  oauthRedirectSignOut: 'http://localhost:4200'
};
```

These values are public client configuration, not secrets.

## Configure Amplify before bootstrap

**`src/main.ts`**

```typescript
import { bootstrapApplication } from '@angular/platform-browser';
import { Amplify } from 'aws-amplify';
import 'aws-amplify/auth/enable-oauth-listener'; // completes the code exchange when Cognito redirects back
import { App } from './app/app';
import { appConfig } from './app/app.config';
import { environment } from './environments/environment';

Amplify.configure({
  Auth: {
    Cognito: {
      userPoolId: environment.userPoolId,
      userPoolClientId: environment.userPoolClientId,
      signUpVerificationMethod: 'code',
      userAttributes: { email: { required: true } },
      loginWith: {
        oauth: {
          domain: environment.oauthDomain,
          scopes: ['email', 'openid'],
          redirectSignIn: [environment.oauthRedirectSignIn],
          redirectSignOut: [environment.oauthRedirectSignOut],
          responseType: 'code'
        }
      }
    }
  }
});

bootstrapApplication(App, appConfig).catch((err) => console.error(err));
```

## Auth service

**`src/app/auth/auth.ts`**

```typescript
import { Service, signal } from '@angular/core';
import { fetchAuthSession, signInWithRedirect, signOut } from 'aws-amplify/auth';

@Service()
export class Auth {
  readonly authenticated = signal(false);

  async isAuthenticated(): Promise<boolean> {
    const { tokens } = await fetchAuthSession();
    this.authenticated.set(tokens !== undefined);
    return this.authenticated();
  }

  async idToken(): Promise<string | undefined> {
    const { tokens } = await fetchAuthSession(); // refreshes expired tokens automatically
    return tokens?.idToken?.toString();
  }

  signIn(): Promise<void> {
    return signInWithRedirect();
  }

  // Opens the hosted UI on its sign-up page instead of its sign-in page.
  signUp(): Promise<void> {
    return signInWithRedirect({
      options: {
        authSessionOpener: async (url) => window.location.assign(url.replace('/oauth2/authorize', '/signup'))
      }
    });
  }

  async signOut(): Promise<void> {
    await signOut(); // redirects through the hosted UI to redirectSignOut
    this.authenticated.set(false);
  }
}
```

## Guard

**`src/app/auth/auth-guard.ts`**

```typescript
import { inject } from '@angular/core';
import { CanActivateFn } from '@angular/router';
import { Auth } from './auth';

export const authGuard: CanActivateFn = async () => {
  const auth = inject(Auth);
  if (await auth.isAuthenticated()) {
    return true;
  }
  await auth.signIn();
  return false;
};
```

## OAuth callback

Cognito redirects to `/callback?code=...`. Wait for Amplify's `signInWithRedirect` Hub event rather than assuming the exchange has already finished.

**`src/app/auth/callback.ts`**

```typescript
import { Component, DestroyRef, inject, signal } from '@angular/core';
import { Router } from '@angular/router';
import { Hub } from 'aws-amplify/utils';
import { Auth } from './auth';

@Component({
  selector: 'app-callback',
  template: `
    @if (error()) {
      <div class="mx-auto mt-12 max-w-md px-4">
        <p class="bg-error pl-1">Sign-in failed. Please try again.</p>
        <p class="mt-4"><span class="text-link cursor-pointer" (click)="retry()">Sign in</span></p>
      </div>
    } @else {
      <p>Signing you in…</p>
    }
  `
})
export class Callback {
  private readonly auth = inject(Auth);
  readonly error = signal(false);

  constructor() {
    const router = inject(Router);
    const stop = Hub.listen('auth', ({ payload }) => {
      if (payload.event === 'signInWithRedirect') {
        void router.navigateByUrl('/dashboard');
      } else if (payload.event === 'signInWithRedirect_failure') {
        this.error.set(true);
      }
    });
    inject(DestroyRef).onDestroy(stop);
  }

  retry(): void {
    void this.auth.signIn();
  }
}
```

The message's look comes from `jeff-skill-angular-ui-patterns`.

A `/sign-in` route needs no component: protect a route with `authGuard` and link to it, or call `Auth.signIn()` from a button.

## Sign-up

The landing page's main button links to `/sign-up`, which sends the visitor to the hosted sign-up page, or to the dashboard if they are already signed in.

**`src/app/auth/sign-up-guard.ts`**

```typescript
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { Auth } from './auth';

export const signUpGuard: CanActivateFn = async () => {
  const auth = inject(Auth);
  const router = inject(Router);
  if (await auth.isAuthenticated()) {
    return router.parseUrl('/dashboard');
  }
  await auth.signUp();
  return false;
};
```

## Routes

**`src/app/app.routes.ts`** — protected features are lazy-loaded; nothing from them is imported here.

```typescript
import { Routes } from '@angular/router';
import { authGuard } from './auth/auth-guard';
import { signUpGuard } from './auth/sign-up-guard';

export const routes: Routes = [
  { path: '', loadComponent: () => import('./landing/landing').then((m) => m.Landing) },
  // The guard always redirects, so the route has nothing to show.
  { path: 'sign-up', canActivate: [signUpGuard], children: [] },
  { path: 'callback', loadComponent: () => import('./auth/callback').then((m) => m.Callback) },
  {
    path: 'dashboard',
    canActivate: [authGuard],
    loadComponent: () => import('./dashboard/dashboard').then((m) => m.Dashboard)
  },
  { path: '**', redirectTo: '' }
];
```

Add `canActivate: [authGuard]` to every protected route.

## Attach the token to API calls

**`src/app/auth/auth-interceptor.ts`**

```typescript
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { from, switchMap } from 'rxjs';
import { environment } from '../../environments/environment';
import { Auth } from './auth';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  if (!req.url.startsWith(environment.api)) {
    return next(req);
  }
  const auth = inject(Auth);
  return from(auth.idToken()).pipe(
    switchMap((token) => next(token ? req.clone({ setHeaders: { Authorization: token } }) : req))
  );
};
```

**`src/app/app.config.ts`**

```typescript
import { ApplicationConfig } from '@angular/core';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { provideRouter } from '@angular/router';
import { authInterceptor } from './auth/auth-interceptor';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [provideRouter(routes), provideHttpClient(withInterceptors([authInterceptor]))]
};
```
