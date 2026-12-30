# Renaming Existing Environment Variables

Only when the user explicitly asks. Rename only what they asked for.

1. **List every use** of each variable: code, tests, `.env.example`, Dockerfiles, compose files, Makefiles, scripts, CI workflows, infrastructure code and docs.
2. **Show the user an old → new table** before editing. Leave out names a third-party tool reads itself.
3. **List where values are set outside the repo**: GitHub secrets and variables, Netlify, Lambda, servers, local `.env` files. The user adds the new names there first and keeps the old ones. GitHub never shows a saved secret's value, so they need it from its source.
4. **Rename in the repo** in one change with nothing else in it. No fallback to the old name: a missing variable should fail at startup, not hide.
5. **After the deploy works**, the user deletes the old names from each host. Until then, rolling back still works.

If something outside the repo also reads the variable, tell the user and leave it alone until they decide.
