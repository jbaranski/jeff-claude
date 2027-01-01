# Custom claims in the ID token

## Contents

- [When to use a claim](#when-to-use-a-claim)
- [Add the attribute (CDK)](#add-the-attribute-cdk)
- [Set the value](#set-the-value)
- [Act on it in the API (Go)](#act-on-it-in-the-api-go)
- [Act on it in the page (Angular)](#act-on-it-in-the-page-angular)
- [Stale tokens](#stale-tokens)

A custom attribute on the Cognito user arrives in their ID token as the claim `custom:<name>`, always a string. The API and the page can then act on it without a database read. The names below come from the word limit; [usage-limits.md](usage-limits.md) has that example in full.

## When to use a claim

For a small fact about the user that many requests need and that changes rarely: at a limit, a plan, a role. Anything that must be right this second stays in the database and is checked there.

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

- `readAttributes` puts it in the token. **Never add it to `writeAttributes`**, which would let users change it themselves. Test both.
- Cognito can't rename or remove a custom attribute later, so choose the name with care.

## Set the value

- Only the backend sets it, with `AdminUpdateUserAttributes`, when the fact changes. The Lambda needs `cognito-idp:AdminUpdateUserAttributes` on the user pool.
- Give every new user a starting value in the post-confirmation trigger. That Lambda's policy can't use `userPool.userPoolArn`, because the pool already depends on it; use `` `arn:aws:cognito-idp:${cdk.Aws.REGION}:${cdk.Aws.ACCOUNT_ID}:userpool/*` ``.
- When adding a claim to an app that has users, set it on the existing ones with a one-off script first.

## Act on it in the API (Go)

The API Gateway Cognito authorizer has already verified the token. The API makes the decision; the page only reflects it.

```go
// claim returns a claim from the caller's ID token, or "" when it is missing.
func claim(event events.APIGatewayProxyRequest, name string) string {
	claims, _ := event.RequestContext.Authorizer["claims"].(map[string]any)
	value, _ := claims[name].(string)
	return value
}
```

A missing claim gets the stricter treatment, so compare with the value that allows the action: `claim(event, "custom:at_word_limit") != "false"` blocks. Otherwise a broken setup goes unnoticed.

## Act on it in the page (Angular)

Add to the `Auth` service, and give each claim its own method there so pages never handle claim names:

```typescript
async claim(name: string, forceRefresh = false): Promise<string | undefined> {
  const { tokens } = await fetchAuthSession({ forceRefresh });
  return tokens?.idToken?.payload[name]?.toString();
}
```

The page loads the value into a signal and uses it to hide, disable or explain. It must also handle the API's refusal, since the API may know first.

## Stale tokens

A token keeps its old claims until it is refreshed: when it expires, or with `forceRefresh`. So decide for each claim what a stale value does:

- **It wrongly blocks the user:** refresh once and check again before blocking them.
- **It wrongly allows something:** the user keeps that until their token expires. Accept it, shorten `idTokenValidity`, or check the database in the API instead.

Don't refresh on every page load, and don't poll.
