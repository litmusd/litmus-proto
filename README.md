# Litmus protocol history

This repository preserves the former shared schemas for older releases. Do not use these files to implement a new client or update them here. Older commits and submodule pins remain valid.

| Contract | Authoritative repository and path | Consumer |
| --- | --- | --- |
| Server v1 | `litmus-server` · `proto/litmus/server/v1/server.proto` | `litmus-engine` |
| Engine v1 | `litmus-engine` · `proto/litmus/engine/v1/engine.proto` | `litmus-controller` |
| HTTP v1 | `litmus-controller` · `docs/openapi.yaml` | HTTP and SSE clients |

Each consumer checks in a reviewed version of the upstream contract. Follow its `proto/README.md` to upgrade explicitly. New builds need neither this repository nor Git submodules. Consult the owning project's protocol guide for framing, handshake and lifecycle semantics.
