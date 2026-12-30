# Prettier in a Monorepo

## Root Makefile

In a monorepo where sub-packages own their own prettier config, the root `Makefile` must have `prettier` and `prettier-check` targets that:

1. Delegate to each sub-package that owns its own prettier (via its `npm run prettier:fix` / `npm run prettier:check` script)
2. Run the root prettier last (covering everything the sub-packages exclude)

Each sub-package that has a buildable output (e.g. an Angular app) must also have a dedicated `build-<name>` target using `$(MAKE) -C <dir> build` — **never** `cd <dir> && make build`. This keeps the pattern consistent with other subproject targets and allows root-level build checks without entering subdirectories.

```makefile
prettier:
	cd apps/web && npm run prettier:fix
	cd infra && npm run prettier:fix
	npx prettier --write .

prettier-check:
	cd apps/web && npm run prettier:check
	cd infra && npm run prettier:check
	npx prettier --check .

build-web:
	$(MAKE) -C apps/web build
```

Add `prettier`, `prettier-check`, and `build-web` (and any other build targets) to the `.PHONY` declaration.

**Always run `make prettier` (not `npx prettier --write .` directly) when formatting the whole monorepo.** Running prettier from the root without the Makefile target skips sub-package formatting.

**Always run `make build-web` (not `cd apps/web && make build`) for pre-commit build checks.** All subproject operations must go through root Makefile targets.

## Root `.prettierignore`

The root `.prettierignore` must **exclude the entire directory** of every sub-package that owns its own prettier config. This prevents the root prettier from touching files those sub-packages manage themselves:

```
node_modules
dist
build
coverage
client/src/index.html
apps/web/
infra/
```

Replace `apps/web/` and `infra/` with the actual sub-package directories (e.g. `client/`, `client/src/`). Do **not** list individual file exclusions from sub-packages here — exclude the whole directory instead.
