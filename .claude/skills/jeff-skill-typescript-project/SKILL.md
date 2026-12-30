---
name: jeff-skill-typescript-project
description: TypeScript standards for Node.js backends, CLIs and libraries — strict types, ESM, source run directly by Node, Zod-validated env, pino, Vitest with 80% coverage — plus on-demand references for config files, CI and AWS Lambda. Use whenever writing, changing, testing or reviewing Node.js TypeScript, and when creating or configuring a project.
---

# TypeScript

## Code

- No `any`: use `unknown` and narrow. No `@ts-ignore`, and no `as` to get past the checker.
- Explicit return types on every function. JSDoc on exported APIs.
- `interface` for object shapes, `type` for unions and intersections, discriminated unions for state.
- Every promise is awaited or explicitly handled.
- Validate environment variables with Zod at startup, and outside input before it reaches a query, shell or file path.
- Log with pino, not `console.log` (Powertools Logger in Lambda).
- ESM only. Node runs the source directly, so relative imports name the `.ts` file, type-only imports use `import type`, and there is no `enum`, runtime `namespace` or parameter property (use `as const` objects).

## Tests and checks

- Vitest, in `tests/`, with 80% coverage enforced. New behavior has a test.
- `typecheck`, `lint`, `prettier:check` and `test:coverage` pass before work is done.

## Dependencies

Few and deliberate. `npm ci` for installs, `npm install <package>` only to add or update one. Never bare `npm install`, which can rewrite the lockfile.

## References (read on demand)

| Read                                                         | When                                                                                                                  |
| ------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| [references/config-files.md](references/config-files.md)     | Creating a project or library, or changing package.json, tsconfig, ESLint, Vitest, `.nvmrc`, `.npmrc` or `.gitignore` |
| [references/aws-lambda.md](references/aws-lambda.md)         | Writing or reviewing Lambda code                                                                                      |
| [references/github-actions.md](references/github-actions.md) | Creating or changing the CI workflow                                                                                  |
