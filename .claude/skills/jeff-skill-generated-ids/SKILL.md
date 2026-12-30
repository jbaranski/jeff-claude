---
name: jeff-skill-generated-ids
description: How to generate record IDs in any stack — an 8-character lowercase a-z0-9 code instead of a UUID, a uniqueness check on write, ID validation, the exceptions where a UUID may fit better, and reference generators for TypeScript, Python and Go. Use when writing, designing or reviewing code or a schema that creates records, picks a primary key, generates or validates an ID, or uses or considers a UUID, nanoid or ULID.
---

# Generated IDs

Use a short code, not a UUID.

If the record already has a natural unique key, such as an email or a name, use that and generate nothing.

## Generate

- Make the ID 8 random characters from `a-z` and `0-9`, all lowercase, using a cryptographically secure random source.
- Put this in one shared helper per codebase.
- Validate incoming IDs against `^[a-z0-9]{8}$`, matching the whole string.

Copy the reference generator for the language:

| Language                                       | Reference                                            |
| ---------------------------------------------- | ---------------------------------------------------- |
| TypeScript (Node.js, Angular, Phaser, AWS CDK) | [references/typescript.md](references/typescript.md) |
| Python                                         | [references/python.md](references/python.md)         |
| Go                                             | [references/golang.md](references/golang.md)         |

## Write

- Never assume the code is free. Write it with a uniqueness check in the same operation: a conditional put such as DynamoDB's `attribute_not_exists`, or a unique constraint in SQL. Never do a separate read first.
- If the code is taken, retry with a new one at most two more times, then fail with an error.
- Retry only when the code is taken, not on other errors.

## An ID is not a secret

Treat the ID as an identifier, never a secret. Access is always checked separately. Tokens, reset links and API keys need at least 128 random bits.

## Exceptions: when a UUID may fit better

**These are exceptions, not requirements.** Nothing here has to be built, supported or planned for, and matching one allows a UUID without making it mandatory. The short code stays the default. If you do use a UUID, state which exception applies in the design doc or a code comment.

1. **Uniqueness can't be checked when the ID is created**, such as offline clients, several independent databases, or events with no central store.
2. **Something else requires a UUID**: an external system, a protocol or an existing schema.
3. **The table, or other scope the ID must be unique in, could pass about 100 million records.** Consider a longer code first.
4. **The ID must be hard to guess.** Use a random UUID (v4). It does not replace the access check, and it is not a token.
5. **Very heavy inserts where key order matters** to a large database index. Use a time-ordered UUID (v7), or a plain auto-incrementing number. A v4 UUID has the same problem as the short code.

"UUIDs are standard" or "to be safe" is not a reason.
