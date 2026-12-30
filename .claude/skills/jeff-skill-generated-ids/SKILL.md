---
name: jeff-skill-generated-ids
description: Standard for generated record IDs — an 8-character lowercase `a-z0-9` code, not a UUID, written with a uniqueness check. Use when creating records, choosing a primary key, generating, validating or reviewing IDs, or considering a UUID.
---

# Generated IDs

If the record has a natural unique key (email, name), use it. Otherwise generate 8 cryptographically random `a-z0-9` characters, not a UUID.

- **Generate** in one shared helper per codebase: [TypeScript](./references/typescript.md), [Python](./references/python.md), [Go](./references/golang.md).
- **Write** with a uniqueness check in the same operation (`attribute_not_exists`, unique constraint), never a separate read. Only if the code is taken, retry with a new one, at most twice, then fail.
- **Validate** incoming IDs against `^[a-z0-9]{8}$`.
- **Never a secret:** check access separately. Tokens, reset links and API keys need 128+ random bits.

## UUID exceptions

Optional, never required. If you use one, say why in the design doc or a comment; "standard" or "to be safe" is not a reason.

1. Uniqueness can't be checked at creation: offline clients, independent databases, events with no central store.
2. An external system, protocol or existing schema requires it.
3. Over about 100 million records; consider a longer code first.
4. Must be hard to guess: v4.
5. Heavy inserts where key order matters: v7 or auto-increment.
