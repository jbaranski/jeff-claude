---
name: jeff-skill-install-prettier
description: Install and configure Prettier for JavaScript/TypeScript projects. Use when setting up a dev environment, fixing formatting issues, or asked to "install prettier", "configure prettier", or "set up code formatting".
---

# Prettier

Needs Node.js (`jeff-skill-install-nodejs`). Several packages in one repo: also read [references/monorepo.md](references/monorepo.md).

## Install

`npm install --save-dev prettier@latest`: 3.10.3 or newer, never `next` or a 4.0 alpha.

## Config

These six options, exactly, in every project and package. Don't change or add any without being asked:

```json
{
  "printWidth": 120,
  "singleQuote": true,
  "semi": true,
  "tabWidth": 2,
  "trailingComma": "none",
  "endOfLine": "lf"
}
```

They go in `.prettierrc.json`. Nowhere else: no `prettier` key in `package.json`, no `prettier.config.*`, no extending a parent config. Remove any you find.

An Angular app uses `.prettierrc.yaml` with the same six options plus this override, because Prettier doesn't recognize `*.html` as Angular templates and would mangle `@if` / `@for` blocks:

```yaml
printWidth: 120
singleQuote: true
semi: true
tabWidth: 2
trailingComma: 'none'
endOfLine: 'lf'
overrides:
  - files: '*.html'
    options:
      parser: angular
```

## Scripts

Every `package.json` with Prettier has exactly these two:

```json
{
  "scripts": {
    "prettier:check": "prettier --check .",
    "prettier:fix": "prettier --write ."
  }
}
```

Without a `package.json`, add `prettier-check` and `prettier-fix` Makefile targets that run `npx prettier --check .` and `npx prettier --write .`.

## `.prettierignore`

### Angular app

```
node_modules
/dist/*
build
coverage
src/index.html
*.js
*.gitkeep
*.ico
*.png
public/site.webmanifest
```

Also add `scripts/update-csp-hash.js` if that file exists in the project.

### CDK / infra package

```
node_modules/
dist/
cdk.out/
*.js
```

### Backend

```
node_modules
dist
cdk.out
build
coverage
*.js
*.d.ts
```

## Ignore comments

A `prettier-ignore` comment is the last resort. First reformat the block by hand, then exclude the file in `.prettierignore`. If you still need one, say why next to it.
