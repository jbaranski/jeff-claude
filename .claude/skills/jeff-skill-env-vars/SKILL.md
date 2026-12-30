---
name: jeff-skill-env-vars
description: Naming standard for new environment variables — `APP_` for the app's own, the exact official name for ones a third-party tool reads. Existing names stay unless the user asks for a rename. Use when adding, naming, reviewing or renaming environment variables in code, `.env` files, CI or hosting config.
---

# Environment Variables

**New variables only.** Every new one follows this, even where existing names don't. Never rename or alias an existing one, or change its name when using it somewhere new, unless the user explicitly asks; then follow [references/migration.md](./references/migration.md).

Does a third-party tool read this exact name by itself?

- **Yes:** use the tool's name: `AWS_REGION`, `NETLIFY_SITE_ID`. Don't copy it into an `APP_` variable unless the value can differ.
- **No:** `APP_<THING>`, or `APP_<VENDOR>_<THING>` for a vendor's resource: `APP_API_URL`, `APP_AWS_USERS_TABLE_NAME`.

Framework-required prefixes go first (`VITE_APP_API_URL`); those values are public, so never secrets.

Use the same name in code, `.env`, CI and hosting. Add it to `.env.example` with a sample value; a new file groups variables under `# App` and `# Third-party`.

Script locals, Ansible variables and Angular `environment.ts` keys are not environment variables.
