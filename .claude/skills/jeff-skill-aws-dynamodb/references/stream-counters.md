# Guarding a Stream Count Against Repeats

**Only when the user has confirmed they want it.**

Save a marker for the event in the same transaction as the count, so a repeated event finds its marker and changes nothing. This is the marker item approach in AWS's [Implement resource counters with Amazon DynamoDB](https://aws.amazon.com/blogs/database/implement-resource-counters-with-amazon-dynamodb/).

**Not needed** when the handler can work out the value from the source records, such as the latest entry: `SET` it, since setting it twice is harmless.

## The guard

The marker goes in the app's ephemeral table (partition key `code`, TTL `expires_at`). `attrS` and `attrN` build string and number attribute values, and `s.now` is `time.Now`.

```go
const (
	handlerName    = "item-event-handler" // unique to this handler: others may process the same events
	ephemeralTable = "AppEphemeral"

	// markerTTL outlives every repeat: stream records last 24 hours.
	markerTTL = 48 * time.Hour

	conditionFailed = "ConditionalCheckFailed"
	writeConflict   = "TransactionConflict"
)

// errNotCounted means the update's own condition failed, so nothing was written.
var errNotCounted = errors.New("condition on the count failed")

// countOnce runs the update and saves a marker for the event in one transaction. A repeated event finds its
// marker, changes nothing and returns nil. Call it once per eventID: a second call would look like a repeat.
func (s *Service) countOnce(ctx context.Context, eventID string, update *types.Update) error {
	marker := &types.Put{
		TableName: aws.String(ephemeralTable),
		Item: map[string]types.AttributeValue{
			"code":       attrS("event#" + handlerName + "#" + eventID),
			"expires_at": attrN(strconv.FormatInt(s.now().Add(markerTTL).Unix(), 10)),
		},
		ConditionExpression: aws.String("attribute_not_exists(code)"),
	}
	_, err := s.dynamo.TransactWriteItems(ctx, &dynamodb.TransactWriteItemsInput{
		TransactItems: []types.TransactWriteItem{{Put: marker}, {Update: update}},
	}, retryConflicts)

	markerCode, updateCode := cancelCodes(err)
	switch {
	case err == nil, markerCode == conditionFailed:
		return nil
	case markerCode == "None" && updateCode == conditionFailed:
		return errNotCounted
	default:
		return fmt.Errorf("counting event %s: %w", eventID, err)
	}
}

// cancelCodes returns why the marker and the update were cancelled, or "" when err isn't a cancelled transaction.
func cancelCodes(err error) (marker, update string) {
	var cancelled *types.TransactionCanceledException
	if !errors.As(err, &cancelled) || len(cancelled.CancellationReasons) != 2 {
		return "", ""
	}
	return aws.ToString(cancelled.CancellationReasons[0].Code), aws.ToString(cancelled.CancellationReasons[1].Code)
}

// conflictRetryer also retries write conflicts, which the SDK doesn't. It keeps the client's attempts and backoff.
type conflictRetryer struct{ aws.RetryerV2 }

func (r conflictRetryer) IsErrorRetryable(err error) bool {
	marker, update := cancelCodes(err)
	return marker == writeConflict || update == writeConflict || r.RetryerV2.IsErrorRetryable(err)
}

func retryConflicts(o *dynamodb.Options) {
	if r, ok := o.Retryer.(aws.RetryerV2); ok { // every retryer in the SDK is one
		o.Retryer = conflictRetryer{r}
	}
}
```

- **One count per call.** A second call with the same ID is dropped as a repeat. For an event that changes two counts, call it once for each, with `eventID + "#old"` and `eventID + "#new"`. Handle `errNotCounted` from each call separately, so a failed condition on the first doesn't skip the second.
- **`errNotCounted`:** the row is gone, or the count is already 0. Log a warning with the event ID and treat that count as handled.
- **Any other error:** the record failed. Never treat every cancelled transaction as a repeat, or conflicts lose events.
- **`ClientRequestToken` can't replace the marker.** It recognizes a repeat for only 10 minutes.
- **Still provide the rebuild program.** Events that end in the DLQ are never counted.

## Acting on the new count

A transaction doesn't return the new count. To set something outside DynamoDB from it, such as a limit flag in Cognito, do a consistent read after every `nil` from `countOnce`, repeats included, and set the flag both ways from `count >= limit`. A retry after a failed Cognito call then still sets it. Events handled at the same time can set the flag out of order, so where the limit must hold, check the count itself.

## Cost

About 4 write units per event instead of 1, for items up to 1 KB. Events for the same counter can conflict, so a very busy one needs another design, such as adding up each batch first.

## Tests

- **DynamoDB Local:** the same event five times in a row, and fifty times at once, counts once. A failed transaction leaves no marker, so the event still counts later.
- **Real SDK client against a fake HTTP server**, because DynamoDB Local doesn't produce conflicts: a conflict is retried, an endless one returns an error, and a failed condition is not retried.
