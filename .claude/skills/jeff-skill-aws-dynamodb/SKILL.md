---
name: jeff-skill-aws-dynamodb
description: DynamoDB design and usage standards — queries before keys, one table per kind of record, composite keys, sparse indexes, stream-kept counts, when to use transactions and consistent reads, and index changes that deploy safely. Use whenever designing tables or a data model, choosing keys or indexes, or writing or reviewing code that reads or writes DynamoDB or handles its streams.
---

# DynamoDB

## Design

- **Queries first.** List every read and write, and name the table or index that serves each.
- One table per kind of record, not single-table design. On-demand billing.
- Composite partition keys (`{family_id}#{baby_id}`) so each list is one `Query`. Also store the parts as attributes, since splitting breaks if a part contains `#`.
- Key data under its owner, taken from the authenticated caller, never the request.
- Two-way relationships are two items written in one transaction.
- Attributes: `created_at` and `updated_at` (ISO 8601, `updated_at` on every write), `expires_at` (epoch seconds, TTL).
- Deleting deletes the item; no soft-delete flag.
- TTL deletes late, so reads treat an expired item as absent.
- Table names are constants in code, not environment variables.

## Indexes

- Every create, update and delete must keep a GSI's key attributes right.
- Conditional lists, such as opted-in users, use a sparse GSI.
- Sort by the field the user sees, not a copied timestamp.
- Use the smallest projection that avoids a second read.
- Use a local secondary index only when a list must show a write at once. It can only be created with the table, and limits each partition key to 10 GB.
- **Changing a deployed index:** add `<Name>V2`, switch the code, then delete the old one in a later deploy. A deploy can create or delete only one index per table.
- **Changing a deployed table's keys** replaces the table and loses its data, or fails if the name is fixed. Ask the user first.

## Reads and writes

- No `Scan` in an API or a recurring job.
- A filter bills for what it discards, so filter only within one owner's items. `Limit` applies before the filter, so an empty page can still have more after it.
- Page lists that can grow. Cap every `LastEvaluatedKey` loop, and return a cursor or an error at the cap.
- Consistent reads only for authorization, a read that decides a write, or returning what was just written.
- Count with `ADD`, never read-then-write.
- `attribute_not_exists` on create, `attribute_exists` on update, except for a deliberate upsert.
- Transactions only when items must change together. Retry `TransactionConflict` with backoff; the SDK doesn't.
- `BatchGetItem`: at most 100 keys. Retry `UnprocessedKeys` with backoff, and return an error if some remain.

## Streams

Keep counts and totals from the table's stream in their own Lambda.

- Stop at the first failed record and return its `SequenceNumber`, not `EventID`. Lambda re-sends everything from there, so later records would count twice.
- Repeats can still make a count drift. Don't guard against that by default; provide a program that rebuilds it. If a wrong count would do real harm, ask the user whether to add [references/stream-counters.md](references/stream-counters.md).
- Batches of 100, `reportBatchItemFailures`, `bisectBatchOnError`, 24-hour maximum age, 2 retries, a DLQ, and a filter for the event names used.

## Tests

- Test stores against DynamoDB Local, not only mocks.
- Infra tests check that IAM allows every operation each Lambda calls, including on indexes.
