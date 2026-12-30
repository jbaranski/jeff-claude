# AWS Lambda in Python

- AWS Lambda Powertools: `Logger` (JSON, with the Lambda context injected), `Metrics`, typed event data classes, and Parameters for SSM and Secrets Manager.
- `Tracer` (X-Ray) only when explicitly requested.
- Create clients at module scope, not per invocation. Keep imports minimal for cold starts.
- Configuration comes from environment variables.
- Never write `while True:`; bound every loop with a configurable max iteration count (default 1000).
