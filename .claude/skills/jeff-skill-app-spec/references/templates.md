# Templates

## Contents

- Brief
- Scenarios
- Data model
- Tasks

## Brief

```markdown
# <App>

<What it is and the problem it solves, in a few sentences.>

## Users

<Who, on what device, in what situation.>

## Features

- <What a user can do, in their words.>

## Rules

- <Anything that would be annoying to see done wrong: "A day starts at midnight in the family's time zone.">

## Out of scope

- <What not to build.>

## Load

<Users, requests and data size expected in the first year; anything that must be real time, and how fast.>

## Look

<An existing app to match, screenshots, or the words that describe it.>

## Assumptions

- <Filled in by the agent.>
```

## Scenarios

IDs are never reused or renumbered. Each acceptance test's name starts with its scenario's ID.

```markdown
# Scenarios

Status: draft

## Logging

- **LOG-01** Given two caregivers in one family, when one saves a bottle, then the other sees it after reloading.
- **LOG-02** Given a caregiver in another family, when they request that entry by its ID, then the API answers 404.
- **LOG-03** When a caregiver saves a bottle of 0 ml, then nothing is saved and the error says what is allowed.
```

## Data model

CDK holds only keys and indexes, so this file is the one place that lists every attribute.

```markdown
# Data Model

## Queries

| Query                         | Scenarios | Served by                 | Order        |
| ----------------------------- | --------- | ------------------------- | ------------ |
| A baby's entries, a page      | LOG-01    | `Entries`, index `ByTime` | Newest first |
| One entry by ID, for its baby | LOG-02    | `Entries`                 | -            |

## Entries

Partition key `family_baby_id` (`{family_id}#{baby_id}`), sort key `id`.
Index `ByTime`: partition key `family_baby_id`, sort key `started_at`, written on every create and edit.

| Attribute    | Type   | Required | Notes                      |
| ------------ | ------ | -------- | -------------------------- |
| `started_at` | string | yes      | ISO 8601, UTC              |
| `volume_ml`  | number | no       | 1-500, bottle or pump only |

## Events

| Event         | Source           | Handled by            | Effect             | If it repeats      |
| ------------- | ---------------- | --------------------- | ------------------ | ------------------ |
| Entry created | `Entries` stream | `entry-event-handler` | Adds 1 to its type | Ignored, by marker |
```

## Tasks

```markdown
# Tasks

- [x] 1. Sign in, save one entry, see it in the list (LOG-01)
- [ ] 2. Refuse other families' entries (LOG-02)
- [ ] 3. Volume limits (LOG-03)
- [ ] 4. Weekly email (MAIL-01) - blocked: needs the Resend API key
```
