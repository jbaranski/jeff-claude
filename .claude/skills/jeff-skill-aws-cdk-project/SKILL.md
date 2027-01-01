---
name: jeff-skill-aws-cdk-project
description: AWS architecture and CDK (TypeScript) standards — serverless and cost-first defaults, DESTROY removal policy, 5-day log retention, exact-action IAM, retry limits with DLQs, infra tests — plus on-demand references for creating the `infra/` project and its deploy workflow. Use whenever designing AWS systems, writing, changing or reviewing CDK or Lambda infrastructure, and when adding CDK to a repo.
---

# AWS CDK

## Design defaults

- Serverless, event-driven and async-first unless the requirements rule it out.
- `us-east-1` only, but nothing that would force a rewrite to go multi-region active/active.
- Cost wins over latency. Every design has a cost analysis, budget alarms and tags per application.
- API Gateway has auth and throttling.
- Lambda: ARM64, explicit memory and timeout, every loop bounded by a configurable max (default 1000).
- CloudWatch alarms on errors, latency and throttles for critical services. X-Ray off unless debugging.
- Encryption at rest and in transit, no public buckets without explicit intent, secrets in SSM or Secrets Manager with rotation, CloudTrail for audit, point-in-time recovery on DynamoDB tables.

## CDK rules

- All infrastructure is CDK, in `infra/`; no console changes. One stack; confirm with the user before adding another.
- **Layout:** start with everything in the stack file, in commented sections. Move a feature to its own construct and file only when it is self-contained or repeats. Group by feature, not resource type.
- **Never move a deployed resource into or out of a construct.** Its logical ID changes, so CloudFormation replaces it and a table loses its data. If a move is required, keep the ID with `overrideLogicalId` and check that `cdk diff` shows no replacement.
- Stack, construct and logical IDs are PascalCase.
- Runtime dependencies are `aws-cdk-lib`, `constructs` and `dotenv`; anything else needs the user's confirmation. Install with `npm ci`, never bare `npm install`.
- **Never hardcode** ARNs, account IDs or names of resources outside the stack. Use construct properties, `fromXxx` imports, or `infra/.env` values documented in `.env.example`.
- **Removal:** `removalPolicy: cdk.RemovalPolicy.DESTROY` on every resource, and `cdk.RemovalPolicies.of(this).destroy()` as the last line of every stack, which catches child resources.
- **Logs:** each Lambda gets its own `LogGroup`, passed as `logGroup`, with `retention: logs.RetentionDays.FIVE_DAYS`.

### IAM

Exact actions through `addToPrincipalPolicy`. No `*` unless AWS offers no narrower way, as with `dynamodb:ListStreams`. Never grant methods (`grantReadWriteData`, ...), which grant more than needed, or `attachInlinePolicy`.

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

AWS defaults retry for hours or days. Every async path gets a small explicit limit and a DLQ with 14-day retention and an alarm on any message:

| Source                              | Setting                                                                                                                                                                    |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| DynamoDB or Kinesis stream          | `myLambda.addEventSourceMapping` with `startingPosition: lambda.StartingPosition.LATEST`, `retryAttempts: 2`, `onFailure: { bind: () => ({ destination: dlq.queueArn }) }` |
| SQS queue driving a Lambda          | `deadLetterQueue: { queue: dlq, maxReceiveCount: 3 }`                                                                                                                      |
| EventBridge `LambdaFunction` target | `retryAttempts: 2`, `deadLetterQueue: dlq`                                                                                                                                 |

Don't use `DynamoEventSource`, `KinesisEventSource`, `SqsEventSource` or `SqsDlq`, which call grant methods. Add those permissions by hand.

### DynamoDB

Load `jeff-skill-aws-dynamodb` before adding or changing a table or index.

## Tests

Vitest, 80% coverage. Tests synthesize the stack and assert these standards, not just that resources exist.

## References (read on demand)

| Read                                                         | When                                                                                   |
| ------------------------------------------------------------ | -------------------------------------------------------------------------------------- |
| [references/setup.md](references/setup.md)                   | Creating the project, or changing its layout, `package.json`, `cdk.json` or entrypoint |
| [references/github-actions.md](references/github-actions.md) | Creating or changing the test and deploy workflow                                      |
