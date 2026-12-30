# TypeScript generator

Uses Web Crypto, so the same code runs in Node.js and the browser.

```typescript
const ALPHABET = 'abcdefghijklmnopqrstuvwxyz0123456789';
const ID_LENGTH = 8;
const ID_PATTERN = /^[a-z0-9]{8}$/;
// Largest multiple of 36 that fits in a byte; higher bytes would favor some characters.
const MAX_BYTE = 252;

export function generateId(): string {
  let id = '';
  while (id.length < ID_LENGTH) {
    for (const byte of crypto.getRandomValues(new Uint8Array(ID_LENGTH - id.length))) {
      if (byte < MAX_BYTE) id += ALPHABET.charAt(byte % ALPHABET.length);
    }
  }
  return id;
}

export function isValidId(value: string): boolean {
  return ID_PATTERN.test(value);
}
```
