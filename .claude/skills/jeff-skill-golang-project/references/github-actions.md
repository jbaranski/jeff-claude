# Go CI Steps

Skeleton and rules: `jeff-skill-github-actions`. Add these steps after checkout:

```yaml
- name: Set up Go
  uses: actions/setup-go@<commit-sha> # <tag>
  with:
    go-version-file: <project-dir>/go.mod # 'go.mod' if the module is at repo root
    cache: true
    # A module with no dependencies has no go.sum; setup-go then warns and skips caching.
    # Key on <project-dir>/go.mod instead for such modules.
    cache-dependency-path: <project-dir>/go.sum # 'go.sum' if the module is at repo root

- name: Download dependencies
  run: go mod download

- name: Verify dependencies
  run: go mod verify

# Same pinned version as the Makefile's GOVULNCHECK_VERSION.
- name: Check for known vulnerabilities
  run: go run golang.org/x/vuln/cmd/govulncheck@v1.11.0 ./...

# golangci-lint-action v6 and below only support golangci-lint v1 and cannot
# read the v2 config. Use v7 or later.
# install-only lets the same binary drive both the format check and the lint run.
- name: Install golangci-lint
  uses: golangci/golangci-lint-action@<commit-sha> # <tag>
  with:
    version: v2.16.0
    install-only: true

- name: Format check
  run: golangci-lint fmt --diff

- name: Verify lint config
  run: golangci-lint config verify

- name: Run golangci-lint
  run: golangci-lint run ./...

- name: Run tests with coverage
  run: go test -v -race -coverprofile=coverage.out -covermode=atomic ./...

- name: Check coverage threshold
  run: |
    COVERAGE=$(go tool cover -func=coverage.out | grep total | awk '{print $3}' | sed 's/%//')
    echo "Total coverage: $COVERAGE%"
    if (( $(echo "$COVERAGE < 80" | bc -l) )); then
      echo "Coverage $COVERAGE% is below minimum 80%"
      exit 1
    fi
```
