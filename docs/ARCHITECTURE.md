# Architecture and MCP protocol

## Source layout

```text
src/
  extension.ts              Lifecycle: activation, cluster election, re-election,
                             tool registration, window-state publishing, deactivation
  mcp/
    executor.ts             Shared tool executor: registration, dispatch, concurrency cap, timeouts
    server.ts               HTTP server: CORS, auth, TLS, SSE transport, JSON-RPC dispatch
    transport.ts            JSON-RPC 2.0 handler and MCP protocol lifecycle
    cluster/
      election.ts           Port probing (/health) -> valid | free | foreign | timeout
      constants.ts          Port, heartbeat, and timeout constants; message types
      leader.ts             LeaderCoordinator: owns the HTTP port, routes tools/call
                             to workers, serves list_workspaces
      worker.ts             WorkerCoordinator: joins leader over HTTP member channel,
                             heartbeat failover and re-election
      bootstrap.ts          Bounded retry loop: promote (leader) or join (worker), with backoff
      memberTransport.ts    HTTP member channel (SSE stream + POST) for all workers
      gateway.ts            Cross-boundary host discovery and bind-address detection
      protocol.ts           Cluster frame and window-state types
    tools/
      commands.ts           Execute and catalog VS Code commands, get code actions
      navigation.ts         Open files, jump to line/column, select, reveal, close editors
      workspace.ts          Read/write/delete files, glob search, workspace folder CRUD
      debug.ts              Debug lifecycle, breakpoints, stepping, stack/vars/evaluate
      terminal.ts           Run commands in integrated terminal, capture output (30 s)
      search.ts             Full-text content search across workspace folders (grep)
      lsp.ts                Diagnostics, hover, references, definitions, symbols,
                             completions, code actions, call hierarchy, rename
      editors.ts            Open-editor snapshots
      configuration.ts      Effective VS Code settings with secret-name redaction
      logs.ts               VS Code log session listing and reading
      index.ts              Tool registration entry point and defineTool helper
  utils/
    types.ts                MCP method constants and type definitions
    path.ts                 Workspace-root-aware path resolution and boundary checks
    openEditors.ts          Open editor and window-state snapshots
    timeout.ts, metrics.ts, jsonc.ts, serverLog.ts
test/                       Unit suites; test/e2e/ holds real-VS-Code suites
```

`package.json` has no `"type": "module"` and no `files` array on purpose: VS
Code loads the extension as CommonJS, and packaging is governed by
`.vscodeignore` (which ships `out/**` and drops `src/**`, `node_modules/**`).

## MCP protocol

### Transport

The server supports three transport modes:

1. **Streamable HTTP (recommended, MCP 2025-03-26):** `POST /mcp` with a
   JSON-RPC body. Synchronous request and response, with no session setup or
   SSE handshake needed.
2. **SSE (legacy):** `GET /mcp` opens an SSE stream and sends an `endpoint`
   event with a session-specific POST URL (`/mcp/session/:id/message`).
   Responses arrive through SSE `message` events. Deprecated in favor of
   Streamable HTTP but still supported.
3. **Direct POST (backward compatibility):** `POST /mcp` with a JSON-RPC
   body; identical to Streamable HTTP at the wire level.

### Lifecycle

1. **Client sends `initialize`:** the server echoes a supported legacy
   protocol version (`2025-11-25`, `2025-06-18`, `2025-03-26`, or `2024-11-05`)
   or falls back to `2025-11-25`, with the `tools` capability and server info.
   The server info carries the package name and version plus per-window
   `instanceId` and `instanceName`.
2. **Client sends `notifications/initialized`:** acknowledges readiness (no
   response expected).
3. **`tools/list`:** returns tool definitions with JSON schemas.
4. **`tools/call`:** invokes a tool by name with arguments.

The MCP revision `2026-07-28` changes negotiation to per-request metadata and
requires `server/discover`; it needs a separate implementation and is not
supported.

### Port retry and election

If the default port (9876) is busy, the leader scans up to 5 consecutive ports
(9876–9880, controlled by `MCP_SERVER_MAX_RETRIES`). If a port is occupied by
a non-MCP process, the next port is tried. The election loop retries the whole
scan up to 8 times with exponential backoff; workers re-join the elected
leader over HTTP rather than taking their own port.

### HTTP endpoints

- `GET /health`: unauthenticated leader signature (`service` and `status`).
- `GET /metrics`: Prometheus text metrics; requires the bearer token when one
  is configured.
- `GET /diagnostics`: JSON diagnostics snapshot; same auth gate as `/metrics`.
- `GET /mcp`, `POST /mcp`, `POST /mcp/session/:id/message`: MCP transports.
- `GET /cluster/stream`, `POST /cluster/message`: cluster member channel,
  mounted only when cluster membership is enabled.

## Tools and execution

Tool calls run through a shared `ToolExecutor` per process. The default
per-call timeout is 30 seconds and the default concurrency cap is 10; overflow
returns an immediate busy error. Tool results use
`{ content: [{ type: "text", text }], isError }`, and handlers catch errors to
return `isError: true` with an actionable message.

Path resolution goes through `utils/path.ts` `resolvePath`: absolute paths are
used as-is, relative paths resolve against the selected workspace folder,
symlinks are resolved segment by segment, and paths outside the workspace are
rejected. Cluster routing is described in [CLUSTERS.md](CLUSTERS.md).
