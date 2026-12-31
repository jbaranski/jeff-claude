# Playbooks and Roles

## Playbooks

- **One playbook creates and removes.** A `<thing>_state: present` variable feeds every module's `state:`, so `-e "admin_state=absent"` undoes it.
- Section order: `vars`, `vars_files`, `pre_tasks`, `roles`, `tasks`, `post_tasks`, `handlers`.
- Start with an `ansible.builtin.assert` on required variables (defined, format, allowed values), with a `fail_msg` that says how to fix it.
- Split tasks into an included file past about 50 lines, or when a whole group is optional.
- Handlers run at the end of each section, in the order they are defined. Use `ansible.builtin.meta: flush_handlers` when a later task needs the restart to have happened.

## Roles

- Create only the directories the role uses. `tasks/main.yml` routes to feature files (`install.yml`, `configure.yml`, `users.yml`) once a role passes about 30 lines; past 100, always split.
- User settings go in `defaults/main.yml`, internal constants in `vars/main.yml`. Every variable starts with the role name: `docker_users`, `security_ssh_port`.
- Handlers belong to the role that notifies them; don't notify another role's handler.
- Restart cluster members one at a time with `throttle: 1`.
- `lineinfile` for a single line in a system file, a template for anything conditional or longer. Expose the template path as a default so users can override it.
- Validate risky files before they land: `validate: 'sshd -T -f %s'`, `validate: 'visudo -cf %s'`.
- `meta/main.yml` targets Debian bookworm and trixie. The README covers purpose, requirements, variables with defaults, dependencies and an example playbook.

## Failures

- Use `block` / `rescue` / `always` where a failure needs a rollback: back up, deploy, check health, restore in `rescue` and then fail with what happened and where the logs are.
- Retry network steps and health checks with `until`, `retries` and `delay`.
- `failed_when` names the one failure you expect. `ignore_errors` only for a best-effort step whose result is checked right after, with a comment saying why.

## Commands that have no module

```yaml
- name: Enable Apache module
  ansible.builtin.command: a2enmod {{ module_name }}
  register: mod_result
  changed_when: "'already enabled' not in mod_result.stdout"
```

Where the output doesn't show a change, check first (`changed_when: false`), then run the command only `when` the check says it's needed.
