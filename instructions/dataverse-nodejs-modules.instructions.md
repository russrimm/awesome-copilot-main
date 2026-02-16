---
applyTo: '**'
---
# Dataverse SDK for Node.js - Module Reference

## Suggested packages
- `@azure/identity` for Azure AD auth
- Native `fetch` (Node 18+) or `undici`
- Optional: `p-limit` for concurrency control
- Optional: `dotenv` for local env

## Example imports
```ts
import { DefaultAzureCredential } from "@azure/identity"
```

## Structure
- client wrapper (request, create, retrieve, update, delete, query)
- batching helper ($batch)
- retry helper (exponential backoff)
