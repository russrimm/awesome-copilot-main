---
applyTo: '**'
---
# Dataverse SDK for Node.js - Performance and Optimization

## 1. Minimize payload
Use `$select` and avoid returning all columns.

## 2. Filter server-side
Use `$filter` and `$orderby` for paging consistency.

## 3. Paging
Follow `@odata.nextLink` to retrieve large datasets incrementally.

## 4. Batch
Use `$batch` for write-heavy workloads.

## 5. Concurrency control
Limit parallel requests to avoid 429s.

```ts
import pLimit from "p-limit"
const limit = pLimit(5)
await Promise.all(items.map((item) => limit(() => client.update("accounts", item.id, item.data))))
```

## 6. Retry
Retry 429/5xx with exponential backoff and honor `Retry-After`.
