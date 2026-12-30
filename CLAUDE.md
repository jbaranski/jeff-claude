# CLAUDE.md — jeff-claude Repo Guide

This repo contains Claude Code plugins, agents, and skills for personal use. Read this entire file before making any changes.

---

## Naming Conventions

| Thing            | Pattern                       | Example                                   |
| ---------------- | ----------------------------- | ----------------------------------------- |
| Agent file       | `jeff-agent-{tech}-{role}.md` | `jeff-agent-phaser-software-developer.md` |
| Agent `name`     | `jeff-{tech}-{role}`          | `jeff-phaser-software-developer`          |
| Skill directory  | `jeff-skill-{tech}-{what}`    | `jeff-skill-phaser-gamedev`               |
| Skill entry file | `SKILL.md` inside skill dir   | `jeff-skill-phaser-gamedev/SKILL.md`      |
| Plugin directory | `jeff-plugin-{tech}`          | `jeff-plugin-phaser`                      |

Before writing a single file, look at existing agents and skills in `.claude/agents/` and `.claude/skills/` and match the pattern exactly.

---

## Adding a New Plugin — Exact Checklist

A plugin here is a folder of symlinks under `plugins/` that groups one stack's agents and skills. There is no plugin manifest or marketplace: other repos pull a plugin with the `make sync-plugins` target in `INTEGRATION.md`, which copies its agents into their `.claude/agents/` and its skills into their `.claude/skills/`.

Work through every item before committing. Missing any one of these caused multiple rounds of rework.

### 1. Create canonical agent files in `.claude/agents/`

- Filename: `jeff-agent-{tech}-software-developer.md` and `jeff-agent-{tech}-code-reviewer.md`
- Each file has YAML frontmatter with `name`, `description`, and `skills` list
- `name` in frontmatter is `jeff-{tech}-{role}` — the filename without the `agent-` segment. This is the name users invoke, so don't change existing ones
- List only skills that actually exist in `.claude/skills/`, and symlink every listed skill into the plugin (step 3)
- Write only what the model wouldn't do by default: your opinions, thresholds, tool choices, and gotchas. Don't restate language tutorials or generic best practices
- Every skill in an agent's `skills:` list is loaded **in full** into the agent's context each time it starts. Keep the list short — usually one core skill — and keep that SKILL.md small
- Agents don't set `model:`; they inherit the session's model
- Every software-developer agent also lists `jeff-skill-lean-code`, and every reviewer lists `jeff-skill-lean-review`. If the stack reads environment variables, the developer agent also lists `jeff-skill-env-vars` and the reviewer loads it on demand. Reviewers keep their stack-specific checks but end with a short `## Output` section that defers to `jeff-skill-lean-review` and maps Critical → Must fix, Suggestions → Should fix / Nice to have

### 2. Create canonical skill directory in `.claude/skills/`

- Directory name: `jeff-skill-{tech}-{what}` (`shell-bash` and `ansible-fundamentals` predate this convention; leave them as they are)
- Must contain `SKILL.md` with frontmatter `name: jeff-skill-{tech}-{what}`
- Keep `SKILL.md` to the rules that apply to every task; put detailed patterns in `references/*.md` and link each from a "read when..." table in SKILL.md so they load only when needed (see `ansible-fundamentals`)
- Write the `description` as what the skill covers plus when to use it — it's the only part always in context, and it decides when the skill loads
- `name` in SKILL.md frontmatter must match the directory name exactly

### 3. Create the plugin directory under `plugins/`

```
plugins/jeff-plugin-{tech}/
  agents/
    jeff-agent-{tech}-software-developer.md  ← symlink
    jeff-agent-{tech}-code-reviewer.md       ← symlink
  skills/
    jeff-skill-{tech}-{what}                 ← symlink
    jeff-skill-lean-code                     ← symlink (always)
    jeff-skill-lean-review                   ← symlink (always)
    jeff-skill-env-vars                      ← symlink (if the stack reads env vars)
    jeff-skill-install-nodejs                ← symlink (if agents need it)
    jeff-skill-install-prettier              ← symlink (if agents need it)
    jeff-skill-typescript-project            ← symlink (if agents need it)
    jeff-skill-install-dependabot            ← symlink (if agents need it)
```

**Every entry in `agents/` and `skills/` MUST be a relative symlink.** Never create real files or directories there.

Symlink targets use relative paths:

- Agents: `../../../.claude/agents/{filename}.md`
- Skills: `../../../.claude/skills/{skill-dir-name}`

Create symlinks with:

```bash
ln -s ../../../.claude/agents/jeff-agent-{tech}-software-developer.md plugins/jeff-plugin-{tech}/agents/jeff-agent-{tech}-software-developer.md
ln -s ../../../.claude/skills/jeff-skill-{tech}-{what} plugins/jeff-plugin-{tech}/skills/jeff-skill-{tech}-{what}
```

### 4. Update `README`

- Add an inspiration link under the `Inspired by` section if the skill content came from an external source
- Add `jeff-plugin-{tech}` with a one-line description to the `Available plugins` list

### 5. Run Prettier on all new files

```bash
npx prettier --write .claude/agents/jeff-agent-{tech}-*.md .claude/skills/jeff-skill-{tech}-{what}/
npx prettier --check .claude/agents/jeff-agent-{tech}-*.md .claude/skills/jeff-skill-{tech}-{what}/
```

---

## Adding a House Standard

Rules that apply in every stack go in `jeff-skill-lean-code`, which every developer agent loads. Don't create a new skill for them.

- Put the full rule in `.claude/skills/jeff-skill-lean-code/references/{topic}.md`
- Add a one-line summary and "read when" link under `## House standards` in its `SKILL.md`
- Add a line to `jeff-skill-lean-review` so reviewers check it

---

## Pre-Commit Checklist

Before committing any new plugin work:

- [ ] Agent files are in `.claude/agents/` with correct frontmatter and naming
- [ ] Skill directory is in `.claude/skills/` with `SKILL.md` and correct frontmatter
- [ ] Plugin directory exists under `plugins/jeff-plugin-{tech}/`
- [ ] All entries in `plugins/.../agents/` are symlinks (`ls -la` to verify)
- [ ] All entries in `plugins/.../skills/` are symlinks (`ls -la` to verify)
- [ ] Every skill in each agent's `skills:` list is symlinked into that plugin's `skills/`
- [ ] `README` has the inspiration link (if applicable) and the plugin in `Available plugins`
- [ ] `npx prettier --check` passes on all new/modified files
