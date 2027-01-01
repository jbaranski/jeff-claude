# AWS Lambda in Go

- Runtime `provided.al2023` on ARM64 (Graviton); the handler binary is named `bootstrap`.
- Use `github.com/aws/aws-lambda-go` (`lambda`, `events`, `lambdacontext`) with typed event structs, and `github.com/aws/aws-sdk-go-v2` for AWS calls.
- Log JSON with `log/slog`, including the request ID from `lambdacontext.FromContext(ctx)`; use the `...Context` logging methods.
- Create SDK clients and load config once at package init, not per invocation.
- Code that reads or writes DynamoDB, or handles its streams, follows `jeff-skill-aws-dynamodb`.
- Keep the handler thin: decode the event, call domain logic, map the result to a response.
- For API Gateway handlers, return an error response with the right status code rather than a Go error — a returned error surfaces to the caller as a 502.
- X-Ray is off unless explicitly requested.
- Never write an unbounded `for {}` loop; bound every loop with a configurable max iteration count (default 1000).

```go
func handler(ctx context.Context, req events.APIGatewayV2HTTPRequest) (events.APIGatewayV2HTTPResponse, error) {
	lc, _ := lambdacontext.FromContext(ctx)
	logger.InfoContext(ctx, "processing request", slog.String("request_id", lc.AwsRequestID))

	body, err := json.Marshal(map[string]string{"message": "ok"})
	if err != nil {
		logger.ErrorContext(ctx, "marshal response", slog.Any("error", err))
		return events.APIGatewayV2HTTPResponse{StatusCode: http.StatusInternalServerError}, nil
	}
	return events.APIGatewayV2HTTPResponse{StatusCode: http.StatusOK, Body: string(body)}, nil
}
```
