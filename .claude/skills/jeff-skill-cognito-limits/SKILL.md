---
name: jeff-skill-cognito-limits
description: How to cap how many records a user can have (a quota, plan limit or "limit reached") by carrying an `at_<thing>_limit` flag in the Cognito ID token — user pool attribute, DynamoDB stream counter, API check and page. Use when adding, changing or reviewing a per-user limit in an app with Cognito, in CDK, Go or Angular.
---

# Per-user limits in the Cognito token

The user's ID token says whether they are at their limit, so the API and the page know without a database read. Word limit is the example; replace `word` throughout.

1. The users table holds `word_count` and `max_words`. Adding or deleting a word triggers a DynamoDB stream Lambda that changes `word_count`.
2. When the count reaches or drops below the maximum, the Lambda sets `custom:at_word_limit` on the Cognito user to `"true"` or `"false"`.
3. Cognito puts it in the user's next ID token as a claim.
4. The API refuses to add when the claim isn't `"false"`. The page shows the message and disables its form.

**The limit is approximate.** A token keeps its old claim until it is refreshed, so a user can go over by what they add before then. For a limit that must be exact, or a short list (20 entry types, 10 members), skip all this: count in the API when adding and answer 409.

## Rules

- `max_words` is set at sign-up and only the operator changes it. No API returns or accepts it. After changing it by hand, set the attribute by hand too.
- Set the attribute to `"false"` in the post-confirmation trigger. A missing claim blocks adding, so a broken setup is noticed.
- Every endpoint that adds a record checks the claim, including imports and accepting a shared one. Viewing, editing and deleting never do.
- The attribute is in the app client's `readAttributes`, which puts it in the token, and **never in `writeAttributes`**, which would let users lift their own limit.

## CDK

```typescript
// UserPool
customAttributes: { at_word_limit: new cognito.StringAttribute({ mutable: true }) },

// App client
readAttributes: new cognito.ClientAttributes()
  .withStandardAttributes({ email: true, emailVerified: true })
  .withCustomAttributes('at_word_limit'),
writeAttributes: new cognito.ClientAttributes().withStandardAttributes({ email: true }),
```

- The stream Lambda handles only `INSERT` and `REMOVE`, and needs `dynamodb:UpdateItem` on the users table and `cognito-idp:AdminUpdateUserAttributes` on the user pool.
- The post-confirmation Lambda needs the same Cognito action. Its policy can't use `userPool.userPoolArn`, because the pool already depends on that Lambda; use `` `arn:aws:cognito-idp:${cdk.Aws.REGION}:${cdk.Aws.ACCOUNT_ID}:userpool/*` ``.
- Test that the attribute is in `ReadAttributes` and not in `WriteAttributes`.

## Stream Lambda (Go)

Call with `1` on `INSERT` and `-1` on `REMOVE`.

```go
// updateWordCount changes the user's word count and, when that crosses their maximum,
// the Cognito attribute that becomes a claim in their next ID token.
func (s *Service) updateWordCount(ctx context.Context, email string, change int) error {
	input := &dynamodb.UpdateItemInput{
		TableName:        aws.String(usersTable),
		Key:              map[string]types.AttributeValue{"id": &types.AttributeValueMemberS{Value: email}},
		UpdateExpression: aws.String("ADD word_count :change"),
		ExpressionAttributeValues: map[string]types.AttributeValue{
			":change": &types.AttributeValueMemberN{Value: strconv.Itoa(change)},
		},
		ReturnValues: types.ReturnValueAllNew,
	}
	if change < 0 {
		input.ConditionExpression = aws.String("word_count > :zero")
		input.ExpressionAttributeValues[":zero"] = &types.AttributeValueMemberN{Value: "0"}
	}
	out, err := s.dynamo.UpdateItem(ctx, input)
	var alreadyZero *types.ConditionalCheckFailedException
	if errors.As(err, &alreadyZero) {
		return nil
	}
	if err != nil {
		return fmt.Errorf("updating word count: %w", err)
	}

	var user struct {
		WordCount int `dynamodbav:"word_count"`
		MaxWords  int `dynamodbav:"max_words"`
	}
	if err := attributevalue.UnmarshalMap(out.Attributes, &user); err != nil {
		return fmt.Errorf("reading word count: %w", err)
	}

	var atLimit string
	switch {
	case change > 0 && user.WordCount == user.MaxWords:
		atLimit = "true"
	case change < 0 && user.WordCount == user.MaxWords-1:
		atLimit = "false"
	default:
		return nil
	}
	_, err = s.cognito.AdminUpdateUserAttributes(ctx, &cognitoidentityprovider.AdminUpdateUserAttributesInput{
		UserPoolId:     aws.String(s.cfg.UserPoolID),
		Username:       aws.String(email),
		UserAttributes: []cognitotypes.AttributeType{{Name: aws.String("custom:at_word_limit"), Value: aws.String(atLimit)}},
	})
	if err != nil {
		return fmt.Errorf("setting at_word_limit: %w", err)
	}
	return nil
}
```

Known gap: a retried stream record is counted twice. If that skips past the exact crossing, the attribute is wrong until it is corrected by hand.

## API (Go)

The API Gateway Cognito authorizer has already verified the token.

```go
// atWordLimit reports whether the user can't add more words. Only an explicit "false" lets them.
func atWordLimit(event events.APIGatewayProxyRequest) bool {
	claims, _ := event.RequestContext.Authorizer["claims"].(map[string]any)
	value, _ := claims["custom:at_word_limit"].(string)
	return value != "false"
}
```

Answer 422 with `word limit reached`, and document it in the API spec.

## Page (Angular)

`jeff-skill-angular-aws-cognito` has the code that reads the claim, in its `references/token-claims.md`. `jeff-skill-angular-ui-patterns` has the message, in its `references/entry-form.md`.
