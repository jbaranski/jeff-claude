---
name: jeff-skill-aws-dynamodb
description: DynamoDB design and usage standards — queries before keys, one table per kind of record, composite keys, sparse indexes, stream-kept counts that ignore repeated events, when to use transactions and consistent reads, and index changes that deploy safely. Use whenever designing tables or a data model, choosing keys or indexes, or writing or reviewing code that reads or writes DynamoDB or handles its streams.
---

# DynamoDB

## Design

- **Queries first.** List every read and write the app needs, then choose keys. Each query names the table or index that serves it; a query with none means the design isn't finished.
- **One table per kind of record**, not single-table design. On-demand billing.
- **Composite partition keys** (`{user_id}#{tag}`, `{family_id}#{baby_id}`) so each list is one `Query`. Also store the parts as plain attributes; never parse a key apart.
- **Tenant in the key.** Key data under its owner, and take the owner from the authenticated caller, never from the request.
- Two-way relationships are two items, one per direction, written in one transaction.
- **Common attributes:** `id`, `created_at` (ISO 8601, set once), `updated_at` (ISO 8601, every write), `expires_at` (epoch seconds, TTL).
- **Deleting deletes the item.** TTL is only for short-lived records, such as invite codes. TTL deletes late, so reads treat an expired item as absent.
- Table names are constants in code, not environment variables.

## Indexes

Before adding a GSI, trace every write path (create, update, delete, batch) of each key attribute, with one line per attribute in the design.

- Written on every path: plain GSI, no synthetic marker attribute.
- Conditional on a business rule, such as an opt-in flag: sparse GSI. Write the attribute when the condition holds, remove it when it doesn't, and name the condition.
- **Sort by the field the user sees.** A copied timestamp drifts unless every write path updates it.
- Project only what the query returns: `KEYS_ONLY`, then `INCLUDE`, then `ALL`.
- A local secondary index only when the list must show a write at once. It can only be created with the table, and limits each partition key to 10 GB.

**Changing a deployed index:** its keys and projection can't be edited, and CloudFormation allows one index created or deleted per table per deploy. Add `<Name>V2` in one deploy, switch the code, then delete the old one in a later deploy.

**Changing a deployed table's keys** replaces the table and its data. Stop and ask the user first.

## Reads and writes

- No `Scan` in an API or a recurring job.
- A filter expression pays for everything it discards. Use one only when the key condition already keeps the set small, and say so in a comment.
- Lists that can grow are returned a page at a time with a `Limit` and a cursor. Loops over `LastEvaluatedKey` are bounded.
- Eventually consistent reads by default. Consistent for authorization, a read that decides a write, and returning what the request just wrote.
- Update with one conditional `UpdateItem`, never read-then-write. Count with `ADD`.
- `attribute_not_exists` on create and `attribute_exists` on update, so an update can't create a partial item.
- **Transactions** only when several items must change together; they cost double. Otherwise a single write, or a stream.
- `BatchGetItem` for many known keys, retrying `UnprocessedKeys`; never one `GetItem` per row.

## Streams

Keep counts, totals and other derived data from the table's stream in their own Lambda, so the user's save does no extra work.

- **Repeated events must not change the result.** Lambda can deliver an event twice, and re-sends the events after a failed one. Setting a value is naturally safe. Adding to one is not: see [references/stream-counters.md](references/stream-counters.md).
- Process a batch in order, stop at the first failure and return only that record in `BatchItemFailures`.
- Derived data lags by about a second. Say in the design where the user could notice.
- Every derived value can be rebuilt from its source records.

## Tests

- Test stores against DynamoDB Local, not only mocks: mocks accept wrong key names, missing indexes and bad expressions. Create its tables from the synthesized CloudFormation template so they match CDK.
- Every SDK operation the code calls is allowed in that Lambda's IAM policy, with an infra test. `BatchGetItem` and `Query` on an index are the ones usually missed.
- A stream handler has a test that delivers the same event twice.
