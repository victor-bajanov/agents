---
"@cloudflare/codemode": minor
---

Add `searchDescription` option to `openApiMcpServer`, mirroring the existing `description` option for the execute tool. Lets providers surface per-spec hints (e.g. "prefer leaf schemas over envelopes") to the LLM at search-tool decision time.
