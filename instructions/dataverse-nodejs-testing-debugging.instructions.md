---
applyTo: '**'
---
# Dataverse SDK for Node.js - Testing and Debugging

## 1. Unit testing with Jest
```bash
npm i -D jest ts-jest @types/jest
```

```ts
import { DataverseClient } from "../src/dataverse-client"

test("create account", async () => {
  const client = new DataverseClient("https://org.crm.dynamics.com")
  client.request = jest.fn().mockResolvedValue({ ok: true, headers: new Map() })
  await client.create("accounts", { name: "Acme" })
  expect(client.request).toHaveBeenCalled()
})
```

## 2. Integration tests
Use a dedicated test environment and clean up records after tests.

## 3. Mock HTTP
Use `nock` or `msw` to mock Web API responses.

## 4. Debug logging
Log request IDs and response status. Avoid logging tokens.
