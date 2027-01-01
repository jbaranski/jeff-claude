# CDK Workflow

Skeleton and rules: `jeff-skill-github-actions`, in `infra.yml` with `infra` as the project directory. Tests run on every PR; tests, then a deploy, run on every push to `main`. Authenticate with GitHub OIDC and an IAM role (`APP_AWS_DEPLOY_ROLE_ARN` secret), never long-lived access keys.

Add at the top level, so deploys queue instead of overlapping:

```yaml
concurrency:
  group: infra-deploy
  cancel-in-progress: false
```

`test` job, after checkout:

```yaml
- uses: actions/setup-node@<commit-sha> # <tag>
  with:
    node-version-file: .nvmrc # repo root
    cache: npm
    cache-dependency-path: infra/package-lock.json
- run: npm ci
- run: npm run typecheck
- run: npx prettier --check .
- run: npm run test:coverage
```

`deploy` job:

```yaml
deploy:
  needs: test
  if: github.event_name == 'push' && github.actor != 'dependabot[bot]'
  runs-on: ubuntu-latest
  environment: prod
  permissions:
    contents: read
    id-token: write # OIDC
  defaults:
    run:
      working-directory: infra
  steps:
    - uses: actions/checkout@<commit-sha> # <tag>
      with:
        persist-credentials: false
    - uses: actions/setup-node@<commit-sha> # <tag>
      with:
        node-version-file: .nvmrc
        cache: npm
        cache-dependency-path: infra/package-lock.json
    - uses: aws-actions/configure-aws-credentials@<commit-sha> # <tag>
      with:
        role-to-assume: ${{ secrets.APP_AWS_DEPLOY_ROLE_ARN }}
        aws-region: us-east-1
    - run: npm ci
    - run: npx cdk deploy --all --require-approval never
      env:
        APP_AWS_ACCOUNT_ID: ${{ secrets.APP_AWS_ACCOUNT_ID }}
        AWS_REGION: us-east-1
        # plus every other value infra/.env normally provides
```
