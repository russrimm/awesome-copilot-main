---
applyTo: '**'
---
# Dataverse SDK for Node.js - Real-World Use Cases

## 1. Data migration pipeline
```ts
async function migrateAccounts(rows: any[]) {
  const batchSize = 200
  for (let i = 0; i < rows.length; i += batchSize) {
    const batch = rows.slice(i, i + batchSize)
    const ops = batch.map((r) => ({ name: r.company_name, telephone1: r.phone }))
    await client.batch().createMany("accounts", ops).execute()
  }
}
```

## 2. Data quality checks
```ts
const page = await client.query("accounts", { select: ["accountid", "name"], top: 500 })
const missingNames = page.items.filter((a) => !a.name)
```

## 3. Scheduled enrichment
```ts
const accounts = await client.query("accounts", { select: ["accountid", "name"], top: 100 })
for (const acc of accounts.items) {
  await client.update("accounts", acc.accountid, { new_enriched: true })
}
```
