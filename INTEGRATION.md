When asked to integrate these plugins into a repository, add this `sync-plugins` target to the project-root `Makefile` (create the Makefile if there isn't one). If the Makefile already has a `sync-plugins` target that differs from this one, replace the whole target with this one and keep its `PLUGINS` list, plus any plugin the user just asked for. Otherwise, replace `<plugins>` with the space-separated plugin names the user asked for (e.g. `jeff-plugin-angular jeff-plugin-aws-solution-architect`). Then run `make sync-plugins`.

```
.PHONY: sync-plugins

PLUGINS := <plugins>

sync-plugins:
	@mkdir -p .claude
	@TMPDIR=$$(mktemp -d) && \
	  trap 'rm -rf "$$TMPDIR"' EXIT && \
	  git clone --quiet --depth=1 https://github.com/jbaranski/jeff-claude.git "$$TMPDIR" && \
	  for plugin in $(PLUGINS); do \
	    if [ ! -d "$$TMPDIR/plugins/$$plugin" ]; then echo "Unknown plugin: $$plugin" >&2; exit 1; fi; \
	  done && \
	  rm -rf .claude/agents/jeff-agent-* .claude/skills/jeff-skill-* .claude/skills/shell-bash .claude/skills/ansible-fundamentals && \
	  for plugin in $(PLUGINS); do \
	    cp -RL "$$TMPDIR/plugins/$$plugin/." .claude/ || exit 1; \
	  done
	@echo "Synced agents to .claude/agents/ and skills to .claude/skills/"
```

Agents land in `.claude/agents/` and skills in `.claude/skills/` — the folders Claude Code loads for every session in the repo, including cloud sessions, under their own names (`jeff-angular-software-developer`, `jeff-skill-angular-project`). Don't sync into `.claude/plugins/`: Claude Code never reads a project's `.claude/plugins/` folder. If an earlier version of this target created one, delete it.

`cp -RL` copies the files the repo's symlinks point to, so the synced agents and skills are real files. Commit them. Re-run the target to pick up updates. Each run deletes every `jeff-agent-*` and `jeff-skill-*`, plus `shell-bash` and `ansible-fundamentals` (the old names of two skills), then copies in the current ones, so removed skills don't linger. Don't hand-edit those files or use those names for a repo's own agents and skills; everything else in `.claude/` is left alone.
