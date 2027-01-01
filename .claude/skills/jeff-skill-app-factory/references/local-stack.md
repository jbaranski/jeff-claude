# Local Stack for Acceptance Tests

`make acceptance` starts everything, runs the tests, and stops it again. No AWS account or network is needed, and it never points at a deployed API.

| Part          | Locally                                                                                                                     |
| ------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Database      | DynamoDB Local, with tables created from the synthesized CloudFormation template so keys and indexes match CDK              |
| API           | `cmd/local` in the API module: an HTTP server that turns each request into the API Gateway event and calls the real handler |
| Sign-in       | The local server puts the test user's email from a request header into the event's claims, as the Cognito authorizer would  |
| Stream events | The local server reads DynamoDB Local's streams and calls the real event handler                                            |
| Email, SMS    | A fake sender that records messages for the test to read                                                                    |
| Web           | The built app served locally, in an `acceptance` build configuration that uses the local API and a test sign-in             |
| Browser       | Playwright                                                                                                                  |

- Only `cmd/local` and the web app's `acceptance` configuration may contain test sign-in. The Lambda build doesn't compile `cmd/local`, and a check fails if the production web bundle contains the test sign-in.
- Routes come from `openapi.yaml`. An infra test fails if a path and method there is missing from the CDK stack, or the other way round, or differs in auth.
- Each test creates its own users and data, so tests run in any order and in parallel.
- Wait for a condition, never for a fixed time.

## What this can't prove

IAM permissions, Cognito itself, CORS and throttling at API Gateway, custom domains, real email. Cover IAM with the infra test from `jeff-skill-aws-dynamodb`, if installed: each SDK operation a Lambda calls is allowed by its policy. List the rest as not checked in the final report.
