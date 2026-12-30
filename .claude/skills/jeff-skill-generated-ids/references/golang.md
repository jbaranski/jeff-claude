# Go generator

```go
package id

import (
	"crypto/rand"
	"fmt"
	"math/big"
	"regexp"
)

const (
	alphabet = "abcdefghijklmnopqrstuvwxyz0123456789"
	length   = 8
)

var pattern = regexp.MustCompile(`^[a-z0-9]{8}$`)

// Generate returns a random 8-character ID.
func Generate() (string, error) {
	id := make([]byte, length)
	for i := range id {
		n, err := rand.Int(rand.Reader, big.NewInt(int64(len(alphabet))))
		if err != nil {
			return "", fmt.Errorf("generate id: %w", err)
		}
		id[i] = alphabet[n.Int64()]
	}
	return string(id), nil
}

// IsValid reports whether value is a well-formed ID.
func IsValid(value string) bool {
	return pattern.MatchString(value)
}
```
