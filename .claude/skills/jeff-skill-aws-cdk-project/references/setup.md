# CDK Project Setup

Install Node with `jeff-skill-install-nodejs` and Prettier with `jeff-skill-install-prettier`. The version you remember is usually older than the newest, so fill in every `<latest>` below from `npm view <package> version`, and `<NODE_LTS>` from `nvm version-remote --lts`.

## Contents

- Layout
- package.json
- App code
- Example stack test

## Layout

```
infra/
├── bin/app.ts           # the only app entrypoint
├── lib/
│   ├── stack.ts         # the only stack; small apps keep everything here
│   └── <feature>.ts     # a self-contained feature's construct, e.g. notifications.ts (optional)
├── test/
│   └── stack.test.ts    # assertions on the synthesized stack
├── cdk.json
├── package.json
├── tsconfig.json
├── vitest.config.ts
├── .env                 # gitignored
├── .env.example         # committed, sample values
└── .npmrc               # engine-strict=true
```

## package.json

```json
"dependencies": {
  "aws-cdk-lib": "<latest>",
  "constructs": "<latest>",
  "dotenv": "<latest>"
},
"devDependencies": {
  "aws-cdk": "<latest>",
  "typescript": "<latest>",
  "tsx": "<latest>",
  "vitest": "<latest>",
  "@vitest/coverage-v8": "<latest>",
  "@types/node": "^<NODE_LTS>.0.0"
},
"engines": {
  "node": ">= <NODE_LTS>.0.0"
},
"scripts": {
  "typecheck": "tsc --noEmit",
  "synth": "cdk synth",
  "diff": "cdk diff",
  "deploy": "npm run typecheck && cdk deploy",
  "deploy:clean": "npm run clean && npm ci && npm run typecheck && npm run test:run && cdk deploy",
  "destroy": "cdk destroy",
  "clean": "rm -rf cdk.out",
  "test": "vitest",
  "test:run": "vitest run",
  "test:coverage": "vitest run --coverage"
}
```

- Use the local CLI (`npx cdk` / npm scripts), never a global install.
- Keep `infra/` CommonJS (no `"type": "module"`) so `__dirname` works in `bin/app.ts`.
- For readable stack traces, run with Node's built-in source maps (`NODE_OPTIONS=--enable-source-maps`) rather than adding `source-map-support`.
- `.nvmrc` at the repo root holds the Node LTS major; `infra/.npmrc` holds `engine-strict=true`.

**`cdk.json`**

```json
{
  "app": "npx tsx bin/app.ts"
}
```

## App code

**`bin/app.ts`**

```typescript
import * as cdk from 'aws-cdk-lib';
import * as dotenv from 'dotenv';
import * as path from 'path';
import { MyAppStack } from '../lib/stack';

// Works whether cdk runs from the repo root or infra/.
dotenv.config({ path: path.resolve(__dirname, '..', '.env') });

const app = new cdk.App();

new MyAppStack(app, 'MyAppStack', {
  env: {
    account: process.env.APP_AWS_ACCOUNT_ID,
    region: process.env.AWS_REGION
  }
});
```

**`lib/stack.ts`** holds the resources. When a feature earns its own file (see the layout rule in SKILL.md), its construct owns everything only that feature uses and takes shared resources through typed props:

```typescript
import { Construct } from 'constructs';
import * as dynamodb from 'aws-cdk-lib/aws-dynamodb';

interface NotificationsProps {
  usersTable: dynamodb.ITable;
}

export class Notifications extends Construct {
  constructor(scope: Construct, id: string, props: NotificationsProps) {
    super(scope, id);
    // queues and DLQs, functions, log groups, alarms, permissions on props.usersTable
  }
}
```

## Example stack test

Vitest is configured in `vitest.config.ts` with an 80% coverage threshold over `lib/` and `bin/`.

```typescript
import { describe, expect, it } from 'vitest';
import { App } from 'aws-cdk-lib';
import { Match, Template } from 'aws-cdk-lib/assertions';
import { MyAppStack } from '../lib/stack';

describe('MyAppStack', () => {
  const template = Template.fromStack(new MyAppStack(new App(), 'TestStack'));

  it('throttles API Gateway', () => {
    template.hasResourceProperties('AWS::ApiGateway::Stage', {
      MethodSettings: Match.arrayWith([
        Match.objectLike({ ThrottlingRateLimit: Match.anyValue(), ThrottlingBurstLimit: Match.anyValue() })
      ])
    });
  });

  it('retains logs for 5 days', () => {
    for (const logGroup of Object.values(template.findResources('AWS::Logs::LogGroup'))) {
      expect(logGroup.Properties.RetentionInDays).toBe(5);
    }
  });
});
```
