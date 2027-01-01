# Custom claims in the ID token

A custom attribute on the Cognito user arrives in their ID token as the claim `custom:<name>`, always a string. Use one for a small fact that many requests need and that rarely changes: at a limit, a plan, a role. The example is the word limit; [usage-limits.md](usage-limits.md) has the rest of it.

## Add the attribute (CDK)

```typescript
// UserPool
customAttributes: { at_word_limit: new cognito.StringAttribute({ mutable: true }) },

// App client
readAttributes: new cognito.ClientAttributes()
  .withStandardAttributes({ email: true, emailVerified: true })
  .withCustomAttributes('at_word_limit'),
writeAttributes: new cognito.ClientAttributes().withStandardAttributes({ email: true }),
```

- `readAttributes` puts it in the token. **Never add it to `writeAttributes`**, which would let users change it. Test both.
- Cognito can't rename or remove a custom attribute later.

## Set the value

- Only the backend sets it, with `AdminUpdateUserAttributes`, when the fact changes. The Lambda needs `cognito-idp:AdminUpdateUserAttributes` on the user pool.
- Give every new user a starting value in the post-confirmation trigger. That Lambda's policy can't use `userPool.userPoolArn`, because the pool already depends on it; use `` `arn:aws:cognito-idp:${cdk.Aws.REGION}:${cdk.Aws.ACCOUNT_ID}:userpool/*` ``.
- When adding a claim to an app that has users, set it on the existing ones with a one-off script first.

## Act on it in the API (Go)

The authorizer has already verified the token. The API decides; the page only reflects it.

```go
// claim returns a claim from the caller's ID token, or "" when it is missing.
func claim(event events.APIGatewayProxyRequest, name string) string {
	claims, _ := event.RequestContext.Authorizer["claims"].(map[string]any)
	value, _ := claims[name].(string)
	return value
}
```

Treat a missing claim as the stricter value: block when `claim(event, "custom:at_word_limit") != "false"`.

## Act on it in the page (Angular)

Add to the `Auth` service, with one method per claim so pages never handle claim names:

```typescript
async claim(name: string, forceRefresh = false): Promise<string | undefined> {
  const { tokens } = await fetchAuthSession({ forceRefresh });
  return tokens?.idToken?.payload[name]?.toString();
}
```

The page must also handle the API's refusal.

## Stale tokens

A token keeps its old claims until it expires or is refreshed with `forceRefresh`. Decide for each claim what a stale value does:

- **It wrongly blocks the user:** refresh once and check again before blocking them.
- **It wrongly allows something:** accept it until the token expires, shorten `idTokenValidity`, or check the database in the API instead.

Don't refresh on every page load, and don't poll.
