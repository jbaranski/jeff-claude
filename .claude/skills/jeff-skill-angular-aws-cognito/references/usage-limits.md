# Limits on how many records a user can have

## Contents

- [How it works](#how-it-works)
- [Rules](#rules)
- [Count in the stream Lambda (Go)](#count-in-the-stream-lambda-go)
- [Page (Angular)](#page-angular)

A per-user limit built on a [custom claim](token-claims.md): read that first for the CDK, the API helper and `Auth.claim()`. Word limit is the example; replace `word` throughout.

## How it works

1. The users table holds `word_count` and `max_words`. Adding or deleting a word triggers a DynamoDB stream Lambda that changes `word_count`.
2. When the count reaches or drops below the maximum, the Lambda sets `custom:at_word_limit` to `"true"` or `"false"`.
3. The API answers 422 `word limit reached` to an add unless the claim is `"false"`. The page shows the message and disables its form.

**The limit is approximate**, because a stale token lets a user go over. For a limit that must be exact, or a short list (20 entry types, 10 members), skip all this: count in the API when adding and answer 409.

## Rules

- `max_words` is set at sign-up and only the operator changes it. No API returns or accepts it. After changing it by hand, set the attribute by hand too.
- The claim starts as `"false"`.
- Every endpoint that adds a record checks the claim, including imports and accepting a shared one. Viewing, editing and deleting never do.

## Count in the stream Lambda (Go)

The Lambda handles only `INSERT`, with `1`, and `REMOVE`, with `-1`. It needs `dynamodb:UpdateItem` on the users table.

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

## Page (Angular)

In the `Auth` service:

```typescript
// Only an explicit "false" means the user can add more, the same as in the API.
async atWordLimit(): Promise<boolean> {
  const name = 'custom:at_word_limit';
  if ((await this.claim(name)) === 'false') return false;
  // The token may be older than the user's last delete, so check a new one before blocking them.
  return (await this.claim(name, true)) !== 'false';
}
```

In the page, with the message from "Limit reached" in `jeff-skill-angular-ui-patterns`:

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

- After a delete takes the user below the limit, the form comes back on the next page load.
- Test with `fetchAuthSession` mocked: claim `"false"`, `"true"`, missing, and `"true"` that becomes `"false"` after the refresh.
