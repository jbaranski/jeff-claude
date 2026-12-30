# TypeScript CI Steps

Skeleton and rules: `jeff-skill-github-actions`. Add these steps after checkout:

```yaml
- uses: actions/setup-node@<commit-sha> # <tag>
  with:
    node-version-file: .nvmrc # repo root
    cache: npm
    cache-dependency-path: <project-dir>/package-lock.json
- run: npm ci
- run: npm run typecheck
- run: npm run lint
- run: npm run prettier:check
- run: npm run test:coverage
- run: npm run build
```
