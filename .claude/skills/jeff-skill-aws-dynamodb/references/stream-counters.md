# Counting From a Stream

Write a marker for the event in the same transaction as the count. A repeat finds the marker, the transaction is cancelled, and the count stays right.

- **Table:** the app's ephemeral table (partition key `code`, TTL `expires_at`).
- **Marker key:** `event#{handler}#{eventID}`. `eventID` is the same on every delivery of a stream record.
- **Expiry:** longer than the event source's `maxRecordAge`, e.g. 2 days for 24 hours.

```go
_, err := s.dynamo.TransactWriteItems(ctx, &dynamodb.TransactWriteItemsInput{
	TransactItems: []types.TransactWriteItem{
		{Put: &types.Put{
			TableName:           aws.String(ephemeralTable),
			Item:                marker, // code, expires_at
			ConditionExpression: aws.String("attribute_not_exists(code)"),
		}},
		{Update: countUpdate}, // ADD entry_count :delta
	},
})
var cancelled *types.TransactionCanceledException
if errors.As(err, &cancelled) && len(cancelled.CancellationReasons) > 0 &&
	aws.ToString(cancelled.CancellationReasons[0].Code) == "ConditionalCheckFailed" {
	return nil // already counted
}
```

Check only the marker's reason (index 0). A condition that failed on the count is a different case, handled by its own rule.

If one event changes several counts, put them all in the one transaction.

The marker adds a write and the transaction doubles the cost, so use it only for values that are added to. When the handler can instead recompute and set the value from a small query, do that; it needs no marker.
