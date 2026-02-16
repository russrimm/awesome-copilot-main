---
applyTo: '**'
---
# Dataverse SDK for Node.js - Quickstart

## Prerequisites
- Dataverse environment
- Node 18+
- Azure AD app registration

## Install
```bash
npm i @azure/identity
```

## Connect
```ts
import { DefaultAzureCredential } from "@azure/identity"

const credential = new DefaultAzureCredential()
const baseUrl = "https://<org>.crm.dynamics.com"
const client = new DataverseClient(baseUrl, credential)
```

## CRUD
```ts
const id = await client.create("accounts", { name: "Acme" })
const account = await client.retrieve("accounts", id, { select: ["name"] })
await client.update("accounts", id, { telephone1: "555-0100" })
await client.delete("accounts", id)
```

## Paging
```ts
const page = await client.query("accounts", { top: 100 })
```

## References
- Dataverse Web API: https://learn.microsoft.com/power-apps/developer/data-platform/webapi/overview
