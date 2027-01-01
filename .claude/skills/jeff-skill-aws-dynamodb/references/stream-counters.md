# Counting From a Stream

Lambda delivers each stream record **at least** once, so `ADD count 1` alone counts a repeated event twice. Write a marker for the event in the same transaction as the count. Both are saved or neither is, so a repeat finds the marker and changes nothing.

This is the "transaction with a marker item" approach in AWS's [Implement resource counters with Amazon DynamoDB](https://aws.amazon.com/blogs/database/implement-resource-counters-with-amazon-dynamodb/).

## First, avoid needing it

When the handler can work out the whole value and `SET` it, do that. Setting the same value twice is harmless and needs no marker. Use the marker only for values that are added to.

## The marker

- **Table:** the app's ephemeral table (partition key `code`, TTL `expires_at`).
- **Key:** `event#{handler}#{eventID}`. A record keeps its `eventID` on every delivery. The handler name lets two handlers process the same event.
- **Expiry:** 48 hours. Stream records last 24, so a repeat can't arrive after its marker is gone.

```go
const (
	markerTTL   = 48 * time.Hour
	maxAttempts = 5
)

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
		if len(cancelled.CancellationReasons) > 0 &&
			aws.ToString(cancelled.CancellationReasons[0].Code) == "ConditionalCheckFailed" {
			return nil // already applied
		}
		if !conflicted(cancelled) || attempt == maxAttempts {
			return fmt.Errorf("applying event %s: %w", eventID, err)
		}
		select {
		case <-ctx.Done():
			return ctx.Err()
		case <-time.After(time.Duration(attempt) * 50 * time.Millisecond):
		}
	}
}

// conflicted reports whether another write to the same items got in the way, which is safe to retry.
func conflicted(c *types.TransactionCanceledException) bool {
	for _, r := range c.CancellationReasons {
		if aws.ToString(r.Code) == "TransactionConflict" {
			return true
		}
	}
	return false
}
```

Put every count the event changes in the one call. A transaction can't touch the same item twice, so combine changes to one item into one update.

## Ways to get this wrong

- **Marker and count as two separate writes.** A crash between them either loses the event or counts it twice.
- **Treating every cancelled transaction as a repeat.** Only the marker's own reason, at index 0, means that. A conflict or a failed condition on the count would silently lose the event.
- **Relying on `ClientRequestToken`.** It only recognizes a repeat for 10 minutes, and Lambda can retry for up to 24 hours.
- **Reporting every failed record in a batch.** Lambda restarts from the earliest one, so stop at the first failure and return only that record.

## Cost and limits

- Each event costs about 4 write units instead of 1: two items, doubled by the transaction.
- Every event for one counter writes the same item, so a very busy counter causes conflicts and throttling. Past roughly a few hundred events a second on one counter, aggregate each batch or split the counter instead.
- The marker stops repeats of an event. It doesn't recover events that ended in the dead-letter queue, so still provide a way to rebuild counts from the source records.

## Tests

Against DynamoDB Local: the same event five times in a row, and fifty times at once, counts once; a transaction that fails leaves no marker, so the retry still counts.

With a fake client, because DynamoDB Local doesn't reproduce write conflicts: a conflict is retried, an endless conflict returns an error, and a failed condition on the count is not treated as a repeat.
