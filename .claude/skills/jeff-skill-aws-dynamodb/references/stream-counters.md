# Guarding a Stream Count Against Repeats

**Only when the user has confirmed they want it.** The default is a plain `ADD` and a program that rebuilds the count.

Lambda delivers each stream record **at least** once, so `ADD count 1` alone counts a repeated event twice. Write a marker for the event in the same transaction as the count. Both are saved or neither is, so a repeat finds the marker and changes nothing.

This is the "transaction with a marker item" approach in AWS's [Implement resource counters with Amazon DynamoDB](https://aws.amazon.com/blogs/database/implement-resource-counters-with-amazon-dynamodb/).

## First, avoid needing it

When the handler can work out the value from the source records, such as the latest entry, `SET` that. Setting it twice is harmless and needs no marker. Use the marker when the new value depends on the stored one: `ADD`, or reading a total and setting total + change.

## The marker

- **Table:** the app's ephemeral table (partition key `code`, TTL `expires_at`).
- **Key:** `event#{handler}#{eventID}`. A record keeps its `eventID` on every delivery. The handler name lets two handlers process the same event.
- **Expiry:** 48 hours. Stream records last 24, so a repeat can't arrive after its marker is gone.

```go
const (
	markerTTL   = 48 * time.Hour
	maxAttempts = 5
)

// errNotApplied means an update's own condition failed, so nothing was written.
var errNotApplied = errors.New("update condition failed")

// applyOnce runs updates unless this event has already been applied.
func (s *Service) applyOnce(ctx context.Context, eventID string, updates ...*types.Update) error {
	items := []types.TransactWriteItem{{Put: &types.Put{
		TableName: aws.String(ephemeralTable),
		Item: map[string]types.AttributeValue{
			"code":       &types.AttributeValueMemberS{Value: "event#entry-event-handler#" + eventID},
			"expires_at": &types.AttributeValueMemberN{Value: strconv.FormatInt(s.now().Add(markerTTL).Unix(), 10)},
		},
		ConditionExpression: aws.String("attribute_not_exists(code)"),
	}}}
	for _, u := range updates {
		items = append(items, types.TransactWriteItem{Update: u})
	}

	for attempt := 1; ; attempt++ {
		_, err := s.dynamo.TransactWriteItems(ctx, &dynamodb.TransactWriteItemsInput{TransactItems: items})
		if err == nil {
			return nil
		}
		var cancelled *types.TransactionCanceledException
		if !errors.As(err, &cancelled) {
			return fmt.Errorf("applying event %s: %w", eventID, err)
		}
		switch {
		case hasReason(cancelled.CancellationReasons[:min(1, len(cancelled.CancellationReasons))], "ConditionalCheckFailed"):
			return nil // the marker exists: already applied
		case hasReason(cancelled.CancellationReasons, "ConditionalCheckFailed"):
			return errNotApplied
		case !hasReason(cancelled.CancellationReasons, "TransactionConflict") || attempt == maxAttempts:
			return fmt.Errorf("applying event %s: %w", eventID, err)
		}
		select {
		case <-ctx.Done():
			return ctx.Err()
		case <-time.After(time.Duration(attempt) * 50 * time.Millisecond):
		}
	}
}

func hasReason(reasons []types.CancellationReason, code string) bool {
	return slices.ContainsFunc(reasons, func(r types.CancellationReason) bool { return aws.ToString(r.Code) == code })
}
```

Put every count the event changes in the one call. A transaction can't touch the same item twice, so combine changes to one item into one update.

`errNotApplied` means the count's own condition failed: the row is gone, or the count is already 0. Log it and carry on, since a retry would fail the same way.

## Acting on the new count

A transaction can't return the new value, and a repeat returns without changing anything. When something outside DynamoDB depends on the count, such as a limit flag in Cognito, read the count with a consistent read after `applyOnce` returns and set the flag from it every time. Compare with `>=`, not `==`, so a repeat after a failed Cognito call still sets it.

## Ways to get this wrong

- **Marker and count as two separate writes.** A crash between them either loses the event or counts it twice.
- **Treating every cancelled transaction as a repeat.** Only the marker's own reason, at index 0, means that. Treating a conflict the same way would silently lose the event.
- **Relying on `ClientRequestToken`.** It only recognizes a repeat for 10 minutes, and Lambda can retry for up to 24 hours.

## Cost and limits

- Each event costs about 4 write units instead of 1: two items, doubled by the transaction.
- Every event for one counter writes the same item, so a very busy counter causes conflicts and throttling. Past roughly a few hundred events a second on one counter, aggregate each batch or split the counter instead.
- The marker stops repeats of an event. It doesn't recover events that ended in the dead-letter queue, so still provide a way to rebuild counts from the source records.

## Tests

Against DynamoDB Local: the same event five times in a row, and fifty times at once, counts once; a transaction that fails leaves no marker, so the retry still counts.

With a fake client, because DynamoDB Local doesn't reproduce write conflicts: a conflict is retried, an endless conflict returns an error, and a failed condition on the count is not treated as a repeat.
