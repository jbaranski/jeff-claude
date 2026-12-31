# Dependabot for Ansible

Follow `jeff-skill-install-dependabot`, with one `uv` entry for each directory that has a `pyproject.toml` managing Ansible tooling (usually `/` or `/ansible`), grouped as `ansible-tooling`.

Dependabot doesn't support Galaxy collections: update the versions in `requirements.yml` by hand, or with Renovate.
