# Dataverse SDK for Node.js - Best Practices Guide

## 1. Installation
```bash
npm i @azure/identity
```

## 2. Singleton client
Create one client instance and reuse it.

```ts
export const client = new DataverseClient(process.env.DATAVERSE_URL)
```

## 3. Use select and filter
```ts
await client.query("accounts", {
  select: ["accountid", "name"],
  filter: "statecode eq 0",
  top: 100,
})
```

## 4. Pagination
Use `@odata.nextLink` to page results and process incrementally.

## 5. Batch
Use `$batch` for bulk operations to reduce HTTP overhead.

## 6. Error handling
Retry on 429/5xx with exponential backoff. Do not retry on 401/403/400.

## 7. Idempotency
Use deterministic keys or alternate keys for create operations.

## 8. Security
Store secrets in Key Vault. Use managed identity in Azure.
