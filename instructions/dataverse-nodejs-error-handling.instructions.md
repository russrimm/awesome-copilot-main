---
applyTo: '**'
---
# Dataverse SDK for Node.js - Error Handling and Troubleshooting

## Common HTTP status codes
- 400: validation or payload error
- 401: authentication failure
- 403: authorization failure
- 404: record not found
- 409: conflict
- 429: rate limited
- 5xx: service errors

## Basic pattern
```ts
const res = await client.request(...)
if (!res.ok) {
  const text = await res.text()
  throw new Error(text || `HTTP ${res.status}`)
}
```

## Retry with exponential backoff
```ts
async function withRetry<T>(fn: () => Promise<T>, max = 3) {
  let lastError: unknown
  for (let attempt = 0; attempt < max; attempt += 1) {
    try {
      return await fn()
    } catch (err) {
      lastError = err
      const delay = 2 ** attempt * 1000
      await new Promise((r) => setTimeout(r, delay))
    }
  }
  throw lastError
}
```

## Structured error logging
- Log request ID and correlation ID if available in headers.
- Do not log tokens.
