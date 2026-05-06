---
"@cloudflare/codemode": patch
---

Fix Worker Loader 32 MiB RPC cap blowup in `openApiMcpServer` for deeply-nested OpenAPI specs (#1466). Stop calling `resolveRefs(spec, spec)` at construction; pass the raw spec to the sandbox and expose `codemode.resolveRef(ref)` for on-demand recursive dereferencing.
