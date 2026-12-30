# Angular CI Steps

Skeleton and rules: `jeff-skill-github-actions`. Add these steps after checkout:

```yaml
- uses: actions/setup-node@<commit-sha> # <tag>
  with:
    node-version-file: .nvmrc # repo root
    cache: npm
    cache-dependency-path: <project-dir>/package-lock.json
- run: npm ci
- run: npm run prettier:check
- run: npx ng test --watch=false
- run: npx ng build --configuration production
```
