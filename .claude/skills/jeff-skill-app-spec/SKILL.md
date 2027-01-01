---
name: jeff-skill-app-spec
description: Turn a short app or feature brief into files that can be built and tested against — acceptance scenarios, data model, OpenAPI contract and task list — with one approval stop. Writes no app code. Use when asked to spec, plan or define a new app or a large feature, to write or review a brief, or before running the app factory.
---

# App Spec

The user writes the brief and approves the scenarios. Everything else is derived from them.

| File                    | Written by                          | Holds                                                              |
| ----------------------- | ----------------------------------- | ------------------------------------------------------------------ |
| `docs/brief.md`         | The user, or you from what they say | Users, features, rules, out of scope, load, look                   |
| `docs/scenarios.md`     | You; **the user approves**          | Numbered pass/fail checks                                          |
| `docs/data-model.md`    | You                                 | Queries, tables, fields, event shapes. Skip if nothing is stored   |
| `apps/api/openapi.yaml` | You                                 | The API contract. Skip if there is no API                          |
| `docs/tasks.md`         | You                                 | Ordered checklist; it carries the work from one session to another |

Formats are in [references/templates.md](references/templates.md). Read it before writing any of them.

## Steps

1. **Brief.** If there isn't one, write it from what the user said, in one or two pages. No endpoints, tables or technology choices; the stack skills settle those.
2. **Gaps.** Where the brief doesn't settle something, choose the simplest behavior and list it under `Assumptions`. Ask only when the answer changes what gets built and is expensive to reverse, all in one message.
3. **Scenarios.** Cover every feature and rule in the brief, each way it can be refused, and what one user must not see of another's. Each must be checkable by a machine from outside the app: a screen, an API response, an email. "Is fast" is not one; "the list loads in under 2 seconds with 1,000 entries" is.
4. **Stop.** Show the user the scenarios and assumptions and wait for approval. Then set `Status: approved` in `docs/scenarios.md` and commit. Never set it without the user's yes.
5. **Data model.** List the queries the scenarios need, then the tables, following `jeff-skill-aws-dynamodb` if it is installed.
6. **API.** Write the smallest `openapi.yaml` that serves the scenarios: every path, parameter, schema, status and error code. Each endpoint is needed by a scenario.
7. **Tasks.** Order them so each ends with something that runs. The first is a thin slice through every layer: sign in, save one thing, see it.

Steps 5-7 need no approval. Tell the user in a few lines what you chose.

## Changing it later

Change the scenario first, get it approved, then update whatever depends on it. Code that matches no scenario is deleted or gets one. Don't write separate design documents. A decision the code can't explain gets three lines in `docs/decisions.md`: what, why, what was rejected.
