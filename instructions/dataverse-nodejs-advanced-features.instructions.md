# Dataverse SDK for Node.js - Advanced Features Guide

## Overview
Advanced Dataverse Web API patterns for Node.js/TypeScript including option sets, complex filters, FetchXML, metadata operations, and production-ready workflows.

## 1. Option Sets and Picklists

### Use enums for type safety
```ts
// enums.ts
export enum Priority {
  Low = 1,
  Medium = 2,
  High = 3,
}
```

```ts
// create with enum
const record = {
  new_title: "Important Task",
  new_priority: Priority.High,
}
await client.create("new_tasktable", record)
```

### Read formatted values
```ts
const record = await client.retrieve("new_tasktable", recordId, {
  select: ["new_priority"],
  includeAnnotations: true,
})

const raw = record.new_priority
const formatted = record["new_priority@OData.Community.Display.V1.FormattedValue"]
```

## 2. Advanced Filtering and Querying

### OData filters
```ts
// Basic
const filter = "name eq 'Contoso'"

// Comparisons
const filter2 = "creditlimit gt 50000"

// String functions
const filter3 = "contains(name, 'Ltd')"

// Complex
const filter4 = "(creditlimit gt 50000) and (statecode eq 0)"

const rows = await client.query("accounts", {
  select: ["name", "creditlimit"],
  filter: filter4,
  orderby: ["createdon desc"],
  top: 100,
})
```

### Expand related records
```ts
const accounts = await client.query("accounts", {
  select: ["accountid", "name", "parentaccountid"],
  expand: ["parentaccountid($select=name,creditlimit)"] ,
  filter: "creditlimit gt 100000",
})
```

### FetchXML for complex queries
```ts
const fetchXml = `
<fetch top="50">
  <entity name="account">
    <attribute name="accountid" />
    <attribute name="name" />
    <filter>
      <condition attribute="creditlimit" operator="gt" value="50000" />
    </filter>
  </entity>
</fetch>`

const results = await client.fetchXml("accounts", fetchXml)
```

### Paging
```ts
let nextLink: string | null = null
const all: any[] = []

for (;;) {
  const page = await client.query("accounts", {
    select: ["accountid", "name"],
    top: 500,
    nextLink,
  })
  all.push(...page.items)
  nextLink = page.nextLink
  if (!nextLink) break
}
```

## 3. Metadata Operations

### Create a custom table
```ts
const table = {
  SchemaName: "new_WorkItem",
  DisplayName: { LocalizedLabels: [{ Label: "Work Item", LanguageCode: 1033 }] },
  DisplayCollectionName: { LocalizedLabels: [{ Label: "Work Items", LanguageCode: 1033 }] },
  OwnershipType: "UserOwned",
  Description: { LocalizedLabels: [{ Label: "Work item table", LanguageCode: 1033 }] },
}

await client.create("EntityDefinitions", table)
```

### Add a column
```ts
const column = {
  AttributeType: "String",
  AttributeTypeName: { Value: "StringType" },
  SchemaName: "new_Subject",
  MaxLength: 200,
  DisplayName: { LocalizedLabels: [{ Label: "Subject", LanguageCode: 1033 }] },
}

await client.create("EntityDefinitions(LogicalName='new_workitem')/Attributes", column)
```

## 4. Single vs Multiple Operations

```ts
// Create single
await client.create("accounts", { name: "Contoso" })

// Update single
await client.update("accounts", id, { creditlimit: 100000 })

// Delete single
await client.delete("accounts", id)
```

### Batch operations ($batch)
```ts
const batch = client.batch()

batch.create("accounts", { name: "A" })
batch.create("accounts", { name: "B" })
batch.update("accounts", id1, { creditlimit: 50000 })

const result = await batch.execute()
```

## 5. Data manipulation patterns

```ts
const account = await client.retrieve("accounts", id, { select: ["creditlimit"] })
const newAmount = (account.creditlimit ?? 0) + 10000
await client.update("accounts", id, { creditlimit: newAmount })
```

## 6. Formatted Values and Display

```ts
const record = await client.retrieve("accounts", id, {
  select: ["creditlimit", "industrycode"],
  includeAnnotations: true,
})

const limitFormatted = record["creditlimit@OData.Community.Display.V1.FormattedValue"]
```

## 7. Performance tips

- Use `select` to reduce payload size.
- Use server-side filtering, not client-side filtering.
- Page results using `@odata.nextLink`.
- Use `$batch` for bulk operations.
- Cache metadata requests.
