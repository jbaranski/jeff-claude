# Guarding a Stream Count Against Repeats

**Only when the user has confirmed they want it.** Not needed for a value worked out from the source records: `SET` that.

Saves a marker for the event in the same transaction as the count, so a repeat changes nothing ([AWS's marker item approach](https://aws.amazon.com/blogs/database/implement-resource-counters-with-amazon-dynamodb/)). The marker goes in the app's ephemeral table (partition key `code`, TTL `expires_at`). `attrS` and `attrN` build attribute values; `s.now` is `time.Now`.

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

- **One count per call.** If an event changes two counts, call it for each, with `eventID + "#old"` and `eventID + "#new"`, and handle each `errNotCounted` separately.
- **`errNotCounted`:** the row is gone or the count is already 0. Log it and treat that count as handled.
- **Still provide the rebuild program.** Events that end in the DLQ are never counted.
- **Setting a flag from the count**, such as a limit in Cognito: do a consistent read after every `nil`, repeats included, and set it from `count >= limit`. Parallel events can set it out of order, so where the limit must hold, check the count itself.
- **Cost:** about 4 write units per event instead of 1. Not for very busy counters, which conflict.
- **Tests:** DynamoDB Local for repeats, in a row and at once. It doesn't produce conflicts, so test those with a fake HTTP server.
