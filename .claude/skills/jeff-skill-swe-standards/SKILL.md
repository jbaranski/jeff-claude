---
name: jeff-skill-swe-standards
description: Jeff's software engineering standards — team-wide design decisions that apply in every language and stack. Covers generated IDs (short codes instead of UUIDs, collision handling, ID validation). Use when writing, designing, or reviewing code or a schema that creates records, generates or validates IDs, or reaches for a UUID, and when asked what our engineering standards are.
---

# SWE Standards

These are decisions already made. Follow them without reopening the choice, and treat a violation as a finding in review. Depart from one only through an exception the standard itself lists.

Read the reference for each standard the task touches:

| Standard      | Read when                                                                               | Reference                                                  |
| ------------- | --------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| Generated IDs | Creating records, choosing a key, generating or validating an ID, or considering a UUID | [references/generated-ids.md](references/generated-ids.md) |
