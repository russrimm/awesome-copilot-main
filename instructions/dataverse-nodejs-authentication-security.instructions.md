---
applyTo: '**'
---
# Dataverse SDK for Node.js - Authentication and Security

## 1. Authentication overview
Use Azure Identity credentials to acquire a token and call Dataverse Web API.

## 2. Credential types

### DefaultAzureCredential
```ts
import { DefaultAzureCredential } from "@azure/identity"

const credential = new DefaultAzureCredential()
```

### ClientSecretCredential
```ts
import { ClientSecretCredential } from "@azure/identity"

const credential = new ClientSecretCredential(
  process.env.AZURE_TENANT_ID,
  process.env.AZURE_CLIENT_ID,
  process.env.AZURE_CLIENT_SECRET
)
```

### Managed identity
```ts
import { ManagedIdentityCredential } from "@azure/identity"

const credential = new ManagedIdentityCredential()
```

## 3. Secure configuration
- Use environment variables or Key Vault.
- Never commit secrets.
- Rotate client secrets.

## 4. Token scope
Dataverse uses resource scope:
```
https://<org>.crm.dynamics.com/.default
```

## 5. Logging
- Do not log access tokens.
- Log request IDs and correlation IDs.

## 6. Troubleshooting
- 401: check client credentials and tenant.
- 403: verify Dataverse app permissions and role assignments.
- 429: implement exponential backoff.
