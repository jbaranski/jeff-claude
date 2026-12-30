---
name: jeff-skill-env-vars
description: Naming standard for new environment variables — `APP_` for names the app defines, `APP_<VENDOR>_` for app-defined names about a vendor's resource, and the exact official name for anything a third-party tool reads itself — plus the `.env.example` layout. Existing variables keep their names unless the user asks for a rename. Use when adding, naming or reviewing environment variables in code, `.env` files, CI workflows or hosting config, or when asked to standardize or rename them.
---

# Environment Variables

## New variables only

- **Every new variable follows this standard**, even in a repo whose existing names don't.
- **Never rename an existing variable** unless the user explicitly asks for it. It works, and hosts, CI and other people's `.env` files depend on it. Don't add aliases or fallbacks for it either.
- Using an existing variable in a new place (another function, script or workflow) is not a new variable: keep its name.

## Naming

Ask: does a third-party tool, SDK or platform read this exact name by itself?

| Case                               | Pattern                | Examples                                         |
| ---------------------------------- | ---------------------- | ------------------------------------------------ |
| Yes                                | The tool's exact name  | `AWS_REGION`, `NETLIFY_SITE_ID`, `NODE_ENV`      |
| No, it's about the app             | `APP_<THING>`          | `APP_API_URL`, `APP_LOG_LEVEL`                   |
| No, it's about a vendor's resource | `APP_<VENDOR>_<THING>` | `APP_AWS_ACCOUNT_ID`, `APP_AWS_USERS_TABLE_NAME` |

- Who reads it decides, not what it's about. If unsure, check the tool's docs; never invent a name that looks official.
- Don't copy a tool's variable into an `APP_` one. Add one only when the value can differ (`APP_AWS_SES_REGION`).
- A prefix the framework requires goes first: `VITE_APP_API_URL`. Those values ship to the browser, so never secrets.
- Use the same name everywhere: code, `.env`, CI secrets, hosting config.
- This covers environment variables only, not a script's local variables, Ansible variables or Angular `environment.ts` keys.

## `.env.example`

Add each new variable to the repo's `.env.example`, with a sample value and never a real secret. New files use two sections; leave the layout of an existing file alone.

```bash
# App
APP_API_URL=https://api.example.com
APP_AWS_USERS_TABLE_NAME=users

# Third-party (names set by the tool)
AWS_REGION=us-east-1 # AWS SDK and CLI
```

## References

| Read when...                                          | File                                                 |
| ----------------------------------------------------- | ---------------------------------------------------- |
| The user explicitly asks to rename existing variables | [references/migration.md](./references/migration.md) |
