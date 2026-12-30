# Generated IDs

Use a short code, not a UUID.

If the record already has a natural unique key, such as an email or a name, use that and generate nothing.

## Generate

- When code creates a record that needs a generated ID, make the ID 8 random characters from `A-Z`, `a-z` and `0-9`, using a cryptographically secure random source.
- Put generation, the write and its retries in one shared helper per codebase.
- Validate incoming IDs against `^[A-Za-z0-9]{8}$`.

## Write

- Never assume the code is free. Write it with a uniqueness check in the same operation: a conditional put such as DynamoDB's `attribute_not_exists`, or a unique constraint in SQL. Never do a separate read first.
- If the code is taken, retry with a new one at most two more times, then fail with an error.
- Retry only when the code is taken, not on other errors.

## An ID is not a secret

Treat the ID as an identifier, never a secret. Access is always checked separately. Tokens, reset links and API keys need at least 128 random bits.

## When a UUID is allowed

Only when one of these is true. State which one in the design doc or a code comment.

1. The ID is created where uniqueness can't be checked at write time, such as offline clients, several independent databases, or events with no central store.
2. An external system, protocol or existing schema requires a UUID.
3. The table or other scope the ID must be unique in could pass about 100 million records. Consider a longer code first.

"UUIDs are standard" or "to be safe" is not a reason.
