# Reading a claim from the ID token

Custom attributes on the Cognito user arrive in the ID token as `custom:<name>`, always as strings. Read one when the page needs a fact about the user that the token already carries, such as being at a limit. It only decides what the page shows; the API makes its own check.

The example is a word limit. `jeff-skill-cognito-limits` covers how the claim gets there and how the API enforces it.

Add to the `Auth` service:

```typescript
// Only an explicit "false" means the user can add more, the same as in the API.
async atWordLimit(): Promise<boolean> {
  const atLimit = ({ tokens }: AuthSession) => tokens?.idToken?.payload['custom:at_word_limit'] !== 'false';
  if (!atLimit(await fetchAuthSession())) return false;
  // The token may be older than the user's last delete, so check a new one before blocking them.
  return atLimit(await fetchAuthSession({ forceRefresh: true }));
}
```

`AuthSession` is a type from `aws-amplify/auth`. In the page:

```typescript
private readonly auth = inject(Auth);
readonly atWordLimit = signal(false);
readonly addError = signal('');
readonly wordForm = form(
  signal({ word: '' }),
  (f) => disabled(f.word, () => this.atWordLimit()),
  {
    submission: {
      action: async (f) => {
        this.addError.set('');
        try {
          await firstValueFrom(this.http.post(`${environment.api}/word`, { word: f.word().value().trim() }));
          f().reset({ word: '' });
        } catch (error) {
          // 422: the limit was reached after the page loaded.
          if (error instanceof HttpErrorResponse && error.status === 422) {
            this.atWordLimit.set(true);
            f().reset({ word: '' });
          } else {
            this.addError.set("Couldn't save");
          }
        }
      }
    }
  }
);

constructor() {
  // If this fails the form stays on, and the API still refuses.
  this.auth.atWordLimit().then(
    (atLimit) => this.atWordLimit.set(atLimit),
    () => undefined
  );
}
```

- A token keeps its old claims until it is refreshed: when it expires, or with `forceRefresh`. Refresh only where a stale claim would block the user, never on every page load.
- After a delete takes the user below the limit, the form comes back on the next page load. Don't poll for it.
- Test with `fetchAuthSession` mocked: claim `"false"`, `"true"`, missing, and `"true"` that becomes `"false"` after the refresh.
