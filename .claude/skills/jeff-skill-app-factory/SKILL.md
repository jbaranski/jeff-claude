---
name: jeff-skill-app-factory
description: Build a whole app or large feature from approved scenarios without steering — scaffold, acceptance tests first, then a build, verify, review and fix loop until one command passes, with fixed reasons to stop. Use only when the user asks to run the factory, build an app end to end, or continue an unfinished factory build.
---

# App Factory

Build from `docs/` until `make verify` passes, asking the user nothing that `docs/` or a skill already settles.

**Start only if** `docs/scenarios.md` says `Status: approved`. If not, run `jeff-skill-app-spec` first. If `docs/tasks.md` already has checked tasks, continue from the first open one.

## 1. Scaffold

Work on a branch. Follow the stack skills for layout and tooling. Before any feature, have these working:

- **`make verify`** at the repo root: the one command that decides whether work is done. It runs formatting, lint, unit tests with coverage, infra tests, the production build and the acceptance tests, and fails if any fails.
- **CI on every pull request** running `make verify`.
- **A local copy of the app** for the acceptance tests to run against: [references/local-stack.md](references/local-stack.md). Static sites need only the built site served locally.

## 2. Acceptance tests

Have a separate subagent write them in `acceptance/`, giving it only `docs/` and `openapi.yaml`, not your plans. One test per scenario, named by its ID, through the browser or the API. They must fail before the feature exists.

**From then on the tests and scenarios are locked.** You and the developer agents never edit, skip or loosen them, or special-case the code to satisfy them. If a test seems to contradict its scenario, a new subagent that sees only the scenario and the test decides and fixes it. If the scenario itself seems wrong, that is a reason to stop.

## 3. The loop

For each open task in `docs/tasks.md`, in order:

1. The stack's developer agent writes unit tests and code for it.
2. Run `make verify`. Acceptance tests of later tasks may still fail; everything else passes.
3. The stack's reviewer agent reviews the change. Fix every **Must fix** and **Should fix**, then verify again.
4. For a screen, take a screenshot and compare it with the brief's `Look`.
5. Commit, check the task off, and push.

Add tasks you discover to the list. Don't add features no scenario asks for.

**If a check keeps failing:** after three different fixes for the same failure, mark the task `blocked:` with what you tried, and go on to one that doesn't depend on it.

## 4. Done

All of these, on a clean checkout of the last commit:

- `make verify` passes.
- Every scenario has a passing test, and `git diff` shows no change to `docs/scenarios.md` since approval.
- No task is open, and no test is skipped.

A passing run from before the last change doesn't count. Then report: what was built, blocked tasks, choices you made, and **what was not checked** (local runs can't prove IAM, Cognito, DNS or real email).

## When to stop for the user

Only these:

- A scenario is wrong, contradictory or impossible.
- A secret, account or manual setup step is needed. Collect them, finish everything else, and ask once.
- Keys of a table holding real data would change, or data would be deleted.
- Something would cost noticeably more than the brief's load suggests.
- Merging to `main`, because that deploys to production. Open or merge a pull request only when the user asks.
- Every remaining task is blocked.

## Learning

When the user corrects something, fix it, then propose where it belongs so it never needs correcting again: a scenario if it is about this app, a skill rule if it would apply to the next one.
