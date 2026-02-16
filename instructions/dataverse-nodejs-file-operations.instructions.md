# Dataverse SDK for Node.js - File Operations

## Overview
Dataverse file columns use Initialize/Upload/Commit operations. Use chunking for large files.

## Small file upload (< 128 MB)
```ts
import { readFile } from "fs/promises"

const file = await readFile("document.pdf")
await client.request(`accounts(${id})/new_documentfile`, {
  method: "PATCH",
  headers: { "Content-Type": "application/octet-stream" },
  body: file,
})
```

## Chunked upload (large files)
```ts
import { createReadStream } from "fs"

const init = await client.request("InitializeFileBlocksUpload", {
  method: "POST",
  body: JSON.stringify({
    Target: { entityType: "account", id },
    FileAttributeName: "new_documentfile",
    FileName: "large.pdf",
  }),
}).then((r) => r.json())

const blockIds: string[] = []
// Split file into chunks and upload blocks
// For each block:
// 1) compute base64 blockId
// 2) POST to UploadBlock with BlockId and BlockData

await client.request("CommitFileBlocksUpload", {
  method: "POST",
  body: JSON.stringify({
    FileId: init.FileId,
    BlockList: blockIds,
    FileName: "large.pdf",
  }),
})
```

## Retry
Retry block uploads on 429 or transient errors.
