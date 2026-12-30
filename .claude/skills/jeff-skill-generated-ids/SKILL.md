---
name: jeff-skill-generated-ids
description: Standard for new generated record IDs — an 8-character lowercase `a-z0-9` code, not a UUID, written with a uniqueness check. Existing IDs stay unless the user asks for a change. Use when creating records, choosing a primary key, generating, validating or reviewing IDs, or considering a UUID, in code, schemas or design docs.
---

# Generated IDs

**New IDs only.** Every record type that newly needs an ID follows this, even where existing ones use UUIDs. Never convert existing IDs unless the user explicitly asks.

Does the record already have a natural unique key, such as an email or a name?

- **Yes:** use it and generate nothing.
- **No:** 8 random characters from `a-z0-9`, from a cryptographically secure source: `k3x9m2ab`. Copy the generator for [TypeScript](./references/typescript.md), [Python](./references/python.md) or [Go](./references/golang.md) into one shared helper per codebase.

Write it with a uniqueness check in the same operation (DynamoDB `attribute_not_exists`, a SQL unique constraint), never a separate read first. Only if the code is taken, retry with a new one, at most twice, then fail with an error.

Validate incoming IDs against `^[a-z0-9]{8}$`, matching the whole string.

An ID is never a secret: always check access separately. Tokens, reset links and API keys need at least 128 random bits.

## When a UUID may fit better

These are exceptions, not requirements: don't build or plan for them, and matching one allows a UUID but never demands it. If you use one, say which applies in the design doc or a code comment. "UUIDs are standard" or "to be safe" is not a reason.

1. Uniqueness can't be checked when the ID is created: offline clients, several independent databases, events with no central store.
2. An external system, protocol or existing schema requires a UUID.
3. The scope it must be unique in could pass about 100 million records. Consider a longer code first.
4. It must be hard to guess: UUID v4. Still check access, and still not a token.
5. Very heavy inserts where key order matters to a large index: UUID v7 or an auto-incrementing number. v4 has the same problem as the short code.
