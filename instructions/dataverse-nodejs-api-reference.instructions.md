---
applyTo: '**'
---
# Dataverse SDK for Node.js - API Reference Guide

This guide uses the Dataverse Web API with Node.js. The examples assume a small client wrapper built on `fetch` and `@azure/identity`.

## Client wrapper
```ts
import { DefaultAzureCredential } from "@azure/identity"

export class DataverseClient {
  constructor(private baseUrl: string, private credential = new DefaultAzureCredential()) {}

  private async getToken() {
    const token = await this.credential.getToken(`${this.baseUrl}/.default`)
    if (!token) throw new Error("Token not available")
    return token.token
  }

  private async request(path: string, init: RequestInit = {}) {
    const token = await this.getToken()
    const res = await fetch(`${this.baseUrl}/api/data/v9.2/${path}`, {
      ...init,
      headers: {
        Authorization: `Bearer ${token}`,
        "Content-Type": "application/json",
        "OData-MaxVersion": "4.0",
        "OData-Version": "4.0",
        ...(init.headers || {}),
      },
    })
    return res
  }

  async create(entitySet: string, data: Record<string, unknown>) {
    const res = await this.request(entitySet, { method: "POST", body: JSON.stringify(data) })
    return res.headers.get("OData-EntityId")
  }

  async retrieve(entitySet: string, id: string, options?: { select?: string[]; includeAnnotations?: boolean }) {
    const select = options?.select?.length ? `?$select=${options.select.join(",")}` : ""
    const headers = options?.includeAnnotations
      ? { Prefer: 'odata.include-annotations="*"' }
      : undefined
    const res = await this.request(`${entitySet}(${id})${select}`, { headers })
    return res.json()
  }

  async update(entitySet: string, id: string, data: Record<string, unknown>) {
    await this.request(`${entitySet}(${id})`, { method: "PATCH", body: JSON.stringify(data) })
  }

  async delete(entitySet: string, id: string) {
    await this.request(`${entitySet}(${id})`, { method: "DELETE" })
  }

  async query(entitySet: string, options: { select?: string[]; filter?: string; orderby?: string[]; top?: number; expand?: string[]; nextLink?: string | null }) {
    if (options.nextLink) {
      const res = await fetch(options.nextLink, { headers: { Authorization: `Bearer ${await this.getToken()}` } })
      const data = await res.json()
      return { items: data.value ?? [], nextLink: data["@odata.nextLink"] ?? null }
    }

    const params = new URLSearchParams()
    if (options.select?.length) params.set("$select", options.select.join(","))
    if (options.filter) params.set("$filter", options.filter)
    if (options.orderby?.length) params.set("$orderby", options.orderby.join(","))
    if (options.top) params.set("$top", String(options.top))
    if (options.expand?.length) params.set("$expand", options.expand.join(","))

    const res = await this.request(`${entitySet}?${params.toString()}`)
    const data = await res.json()
    return { items: data.value ?? [], nextLink: data["@odata.nextLink"] ?? null }
  }

  async fetchXml(entitySet: string, xml: string) {
    const params = new URLSearchParams({ fetchXml: xml })
    const res = await this.request(`${entitySet}?${params.toString()}`)
    return res.json()
  }
}
```

## Error handling
```ts
if (!res.ok) {
  const text = await res.text()
  throw new Error(text || `HTTP ${res.status}`)
}
```

## References
- Dataverse Web API: https://learn.microsoft.com/power-apps/developer/data-platform/webapi/overview
- OData query options: https://learn.microsoft.com/odata/concepts/queryoptions-overview
