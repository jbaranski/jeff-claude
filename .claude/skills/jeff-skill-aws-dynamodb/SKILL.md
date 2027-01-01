---
name: jeff-skill-aws-dynamodb
description: DynamoDB design and usage standards — queries before keys, one table per kind of record, composite keys, sparse indexes, stream-kept counts, when to use transactions and consistent reads, and index changes that deploy safely. Use whenever designing tables or a data model, choosing keys or indexes, or writing or reviewing code that reads or writes DynamoDB or handles its streams.
---

# DynamoDB

## Design

- **Queries first.** List every read and write, then choose keys. Name the table or index that serves each query.
- **One table per kind of record**, not single-table design. On-demand billing.
- **Composite partition keys** (`{family_id}#{baby_id}`) so each list is one `Query`. Also store the parts as attributes: splitting the key breaks if a part can contain `#`.
- **Key data under its owner**, taken from the authenticated caller, never from the request.
- Two-way relationships, such as friends, are two items written in one transaction.
- **Common attributes:** `created_at` (ISO 8601), `updated_at` (ISO 8601, set on every write), `expires_at` (epoch seconds, TTL).
- **Deleting deletes the item**; no soft-delete flag. TTL is for short-lived records and deletes late, so reads treat an expired item as absent.
- Table names are constants in code, not environment variables.

## Indexes

- Before adding a GSI, check that every create, update and delete keeps its key attributes right.
- Conditional list, such as users who opted in: sparse GSI. Write the key attribute when the condition holds, remove it when it doesn't.
- **Sort by the field the user sees**, not a copied timestamp.
- Smallest projection that avoids a second read: `KEYS_ONLY`, then `INCLUDE`, then `ALL`.
- Local secondary index only when a list must show a write at once. It can only be created with the table, and limits each partition key to 10 GB.
- **Changing a deployed index:** keys and projection can't be edited, and a deploy can create or delete only one index per table. Add `<Name>V2`, switch the code, then delete the old index in a later deploy.
- **Changing a deployed table's keys** replaces the table and its data. Ask the user first.

## Reads and writes

- No `Scan` in an API or a recurring job.
- A filter bills for what it discards, so use one only within one owner's items. `Limit` applies before the filter, so an empty page can still have more after it.
- Page lists that can grow, with a cursor. Cap every `LastEvaluatedKey` loop, and return a cursor or an error at the cap, never a silently short list.
- Consistent reads only for authorization, for a read that decides a write, and to return what was just written.
- Count with `ADD`, never by reading a number and writing it back.
- `attribute_not_exists` on create and `attribute_exists` on update, except for a deliberate upsert.
- **Transactions** only when several items must change together; they cost double. Retry a `TransactionConflict` a few times with backoff, because the SDK doesn't.
- `BatchGetItem` for many known keys, at most 100 per call. Retry `UnprocessedKeys` with backoff, and return an error if some remain.

## Streams

Keep counts and totals from the table's stream in their own Lambda. They lag by about a second; say in the design where the user could notice.

- **Stop at the first failed record** and return its `SequenceNumber` (not `EventID`) in `BatchItemFailures`. Lambda re-sends everything from that record on, so handling later ones first would count them twice.
- **Don't guard against other repeats by default.** Lambda occasionally delivers an event twice, so a count can drift; provide a program that rebuilds it. If a wrong count would do real harm, such as in billing, ask the user whether to add the guard in [references/stream-counters.md](references/stream-counters.md).
- Event source: batches of 100, `reportBatchItemFailures`, `bisectBatchOnError`, 24-hour maximum age, 2 retries, a DLQ, and a filter for the event names the handler uses.

## Tests

- Test stores against DynamoDB Local as well as mocks, which accept wrong key names, missing indexes and bad expressions.
- Infra tests check that each Lambda's IAM policy allows every operation it calls, including `BatchGetItem` and `Query` on an index.
