---
name: jeff-skill-aws-cdk-project
description: AWS architecture and CDK (TypeScript) standards — serverless and cost-first defaults, DESTROY removal policy, 5-day log retention, exact-action IAM, retry limits with DLQs, DynamoDB index design, infra tests — plus on-demand references for creating the `cdk/` project and its deploy workflow. Use whenever designing AWS systems, writing, changing or reviewing CDK or Lambda infrastructure, and when adding CDK to a repo.
---

# AWS CDK

## Design defaults

- Serverless unless the requirements rule it out: API Gateway, Lambda, DynamoDB, Step Functions, EventBridge, SQS, SNS, SES, Cognito. Event-driven, async-first, API-first.
- `us-east-1` only, unless asked otherwise, but nothing that would force a rewrite to go multi-region active/active.
- Cost wins over latency. Every design includes a cost analysis, budget alarms and tags that group resources per application.
- API Gateway has auth and throttling. Rate limits and retries are explicit and cost-safe.
- Lambda: ARM64 unless impossible, explicit memory and timeout, optimized for cold starts, every loop bounded by a configurable max (default 1000).
- CloudWatch alarms on errors, latency and throttles for critical services. X-Ray off unless needed for debugging.
- Encryption at rest and in transit, no public buckets without explicit intent, secrets in SSM / Secrets Manager with rotation, CloudTrail for audit. DynamoDB tables have point-in-time recovery.

## CDK rules

- All infrastructure is CDK, in `cdk/`; no console changes. One stack is the norm; if asked for more, confirm it's really needed first.
- One construct per file, taking what it needs through typed props. Closely related resources of one kind may share a construct; don't mix kinds (Lambda + DynamoDB).
- Stack, construct and logical IDs are PascalCase (`'UsersTable'`).
- Runtime dependencies are `aws-cdk-lib`, `constructs` and `dotenv`; anything else needs the user's confirmation. `npm ci` for installs, `npm install <package>` only to add or update one, never bare `npm install`.
- **Never hardcode** ARNs, account IDs or names of resources outside the stack. Use construct properties (`.tableArn`), `fromXxx` imports, or `cdk/.env` values documented in `.env.example`. Names of resources created in the stack may be constants.
- **Removal:** `removalPolicy: cdk.RemovalPolicy.DESTROY` on every resource you create, and `cdk.RemovalPolicies.of(this).destroy()` as the last line of every stack. Keep both: the second catches child resources that constructs create and default to `Retain`.
- **Logs:** each Lambda gets its own `LogGroup`, passed as `logGroup`, with `retention: logs.RetentionDays.FIVE_DAYS`.

### IAM

Exact actions through `addToPrincipalPolicy`, no `*` actions or resources unless a service documents it as the only way. Never L2 grant methods (`grantReadWriteData`, `grantSendMessages`, ...), which grant more than needed, and never `role.attachInlinePolicy(...)`, which adds an extra policy resource and bypasses dependency tracking.

```typescript
myLambda.role!.addToPrincipalPolicy(
  new iam.PolicyStatement({
    sid: 'OrdersTableQuery',
    effect: iam.Effect.ALLOW,
    actions: ['dynamodb:Query'],
    resources: [ordersTable.tableArn] // construct property, not a hand-built ARN
  })
);
```

### Retries

AWS defaults retry for hours or days and cause runaway cost. Every async path gets a small explicit limit and a DLQ:

| Source                                    | Setting                                               |
| ----------------------------------------- | ----------------------------------------------------- |
| `DynamoEventSource`, `KinesisEventSource` | `retryAttempts: 2`, `onFailure: new SqsDlq(dlq)`      |
| SQS queue driving a Lambda                | `deadLetterQueue: { queue: dlq, maxReceiveCount: 3 }` |
| EventBridge `LambdaFunction` target       | `retryAttempts: 2`, `deadLetterQueue: dlq`            |

### DynamoDB indexes

Before proposing a GSI, trace every write path (create, update, delete-marking, batch) of each key attribute, and include one line per attribute in the design.

- Written on every path: plain GSI, no synthetic marker attribute.
- Conditional on a business rule: sparse GSI, naming the condition (e.g. `GSI1PK` set only when `status = 'PENDING'`).

## Tests

Vitest, 80% coverage. Every construct and the stack have tests that assert these standards, not just that resources exist: alarms, throttling, `RetentionInDays: 5`, Lambda memory and timeout, point-in-time recovery, `DeletionPolicy: Delete`, no `*` in IAM, and every retry limit.

## References (read on demand)

| Read                                                         | When                                                                                   |
| ------------------------------------------------------------ | -------------------------------------------------------------------------------------- |
| [references/setup.md](references/setup.md)                   | Creating the project, or changing its layout, `package.json`, `cdk.json` or entrypoint |
| [references/github-actions.md](references/github-actions.md) | Creating or changing the test and deploy workflow                                      |
