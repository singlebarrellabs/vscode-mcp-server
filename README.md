# VS Code MCP Server

[![CI](https://github.com/singlebarrellabs/vscode-mcp-server/actions/workflows/ci.yml/badge.svg)](https://github.com/singlebarrellabs/vscode-mcp-server/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

VS Code MCP server for AI agents: debug, edit, and control VS Code with 54 tools.

VS Code extension `nabheet.vscode-ide-mcp` · VS Code 1.150+ <!-- pii-allow -->

This MCP (Model Context Protocol) server exposes a VS Code window over HTTP to
AI agents: debugger, terminal, language server, file, workspace, and command
tools. The first VS Code window becomes the cluster leader on
`http://127.0.0.1:9876`; other windows join as workers and share that endpoint.

## Contents

- [Prerequisites](#prerequisites)
- [Install](#install)
- [Quick start](#quick-start)
- [What it does](#what-it-does)
- [Configuration](#configuration)
- [Troubleshooting and help](#troubleshooting-and-help)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)

## Prerequisites

- VS Code 1.150 or newer.
- An MCP client that connects over Streamable HTTP or SSE (Server-Sent Events),
  such as opencode, Claude Code, Cursor, or another MCP-compatible client.

## Install

Install the extension from the VS Code Marketplace:
<https://marketplace.visualstudio.com/items?itemName=nabheet.vscode-ide-mcp> <!-- pii-allow -->

```bash
code --install-extension nabheet.vscode-ide-mcp  # pii-allow
```

Or install the extension package (`.vsix`) from the [latest release](https://github.com/singlebarrellabs/vscode-mcp-server/releases).
Reload VS Code. The extension activates on startup (`onStartupFinished`) and
starts the server on port `9876`. The leader endpoint exposes 54 tools; each
worker window exposes the other 53 because `list_workspaces` is leader-only.

## Quick start

1. Install and reload the extension.

2. Add the server to your MCP client. For opencode in `opencode.json`:

   ```json
   {
     "mcp": {
       "vscode-mcp": {
         "type": "remote",
         "url": "http://127.0.0.1:9876/mcp"
       }
     }
   }
   ```

   For Claude Desktop, Claude Code, Cursor, or another client using
   `mcpServers`:

   ```json
   {
     "mcpServers": {
       "vscode-mcp": {
         "type": "remote",
         "url": "http://127.0.0.1:9876/mcp"
       }
     }
   }
   ```

3. Verify the server is running and lists its tools:

   ```bash
   curl -s -X POST http://127.0.0.1:9876/mcp \
     -H 'Content-Type: application/json' \
     -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
   ```

   Success is a JSON-RPC response with `result.tools` holding 54 entries,
   including `read_file`, `execute_in_terminal`, and `list_workspaces`.

## What it does

The 54 tools cover debugger control, file and multi-file editing, terminal
commands, workspace files and folders, language-server queries, VS Code
commands, settings, logs, and multi-window targeting. Full per-tool reference:
[docs/TOOLS.md](docs/TOOLS.md).

All tools run against the VS Code window selected by the request. File tools
resolve relative paths against the selected workspace folder and reject paths
outside it; the debug breakpoint tools also accept absolute paths outside the
workspace, and the debug adapter decides whether the file is debuggable.
Multi-root workspaces target the first folder by default:
pass `workspaceFolder` to `read_file`, `read_files`, `write_file`,
`apply_workspace_edit`, `create_file`, `delete_file`, `list_files`, `open_file`,
`open_file_at_line`, `open_file_at_position`, `reveal_in_explorer`,
`add_breakpoint`, or `remove_breakpoint`.

Side effects: `write_file`, `create_file`, and `apply_workspace_edit` change
files. `apply_workspace_edit` applies one batch with no rollback guarantee, and
`delete_file` moves files to the OS trash by default (`useTrash: false` deletes
permanently; `recursive: true` is needed for directories).
`execute_in_terminal` runs shell commands in the integrated terminal.
`execute_command` runs any VS Code command by ID. `get_configuration` reads
effective settings without a workspace boundary and redacts secret-looking
keys and URL userinfo; redaction is name-based, so a secret under an innocuous
key is not detected. Debug tools need a launch configuration in a folder's
`.vscode/launch.json` or the workspace file's `launch` section.

### Example: debug a test

```text
open_file("src/main.py")
add_breakpoint("src/main.py", 42)
start_debugging("Run Tests")
step_over()
get_stack_trace()
get_debug_variables()
evaluate_in_debug_console("pre")
continue()
stop_debugging()
```

`evaluate_in_debug_console` is frame-scoped: it resolves the top stack frame's
`frameId` and evaluates in that paused frame, falling back to global scope when
no session is paused. More examples and tool notes are in
[docs/TOOLS.md](docs/TOOLS.md).

### Example: read, search, and edit

```text
search_files(query="TODO", include="src/**")
read_file(path="src/main.ts")
write_file(path="src/main.ts", content="...")
```

### Example: terminal and language server

```text
execute_in_terminal(command="npm test")
get_terminal_output()
get_diagnostics(uri="file:///abs/path/src/main.ts")
```

`get_diagnostics` takes `uri` as a `file:///` URI or an absolute path; with no
argument it reports the active file, or every file when nothing is open.
Terminal output capture stops reading after 30 seconds and keeps the last
100 KB per terminal. `get_diagnostics` caps output at 200 lines with a
`... and N more` suffix. Tool calls time out after 30 seconds by default; some
tools, such as the debug launch, set a longer limit. At most 10 calls run
concurrently by default.

## Configuration

All settings live under `vscode-mcp-server.*`. VS Code settings take priority
over environment variables. `tlsCertPath` and `tlsKeyPath` take
Privacy-Enhanced Mail (PEM) files.

| Setting | Environment variable | Default | Purpose |
| --- | --- | --- | --- |
| `port` | `MCP_PORT` | `9876` | HTTP server port; scans consecutive ports if busy |
| `authToken` | `MCP_AUTH_TOKEN` | empty | Bearer token; required for non-loopback binds |
| `tlsCertPath` | `MCP_TLS_CERT_PATH` | empty | TLS certificate file in PEM format; enables HTTPS |
| `tlsKeyPath` | `MCP_TLS_KEY_PATH` | empty | TLS private key file in PEM format; enables HTTPS |
| `leaderHost` | `MCP_LEADER_HOST` | empty | Host a dev container probes for the leader |
| `bindHost` | `MCP_BIND_HOST` | `127.0.0.1` | Bind address; non-loopback needs `authToken` |

`MCP_SERVER_MAX_RETRIES` sets how many consecutive ports the leader scans
(default 5, ports 9876–9880). See [docs/CLUSTERS.md](docs/CLUSTERS.md) for
dev containers and cross-host clusters, and
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for port election and transport
details.

### Authentication and TLS clients

When `authToken` is set, send `Authorization: Bearer <token>` on every request.
With `tlsCertPath` and `tlsKeyPath` set, use `https://127.0.0.1:9876/mcp`.
Client configs for TLS and authentication, plus TypeScript and curl examples,
are in [docs/CLIENTS.md](docs/CLIENTS.md).

Minimal Python client (MCP Python SDK):

```python
from mcp import ClientSession
from mcp.client.sse import sse_client

async with sse_client("http://127.0.0.1:9876/mcp") as transport:
    async with ClientSession(transport) as session:
        result = await session.list_tools()
        for tool in result.tools:
            print(f"{tool.name}: {tool.description}")
```

### Security and network access

- The server listens on `127.0.0.1` by default. Cluster workers reach their
  leader over HTTP, on the same host or across hosts when configured.
- Direct `POST /mcp` and cluster routes reject non-loopback `Origin` headers
  with `403 Forbidden`; requests with no `Origin` header are accepted. Allowed
  origins are `http://127.0.0.1:<port>`, `http://localhost:<port>`,
  `http://0.0.0.0:<port>`, and the configured host. The SSE `GET /mcp` response
  sets `Access-Control-Allow-Origin: *`.
- Bearer tokens use timing-safe comparison. Request bodies are capped at 10 MB.
  Transport Layer Security (TLS) is optional; use it for any non-loopback
  access.
- Non-loopback binds (including Linux Docker bridge addresses) refuse to start
  without an auth token. When an auth token is set, `/metrics` and
  `/diagnostics` also require it; `/health` stays unauthenticated for cluster
  probes.
- The cluster member channel carries the same bearer token when configured.
  There is no separate cluster handshake in v1: a loopback-only bind without a
  token lets anyone on the host register as a member. Enable cross-host
  clusters only on a trusted network. See [docs/CLUSTERS.md](docs/CLUSTERS.md).

## Troubleshooting and help

- **Port already in use:** the leader scans ports 9876–9880 (change
  `MCP_SERVER_MAX_RETRIES` or `port`), then workers join the elected leader.
- **Origin rejected (403):** some clients send an `Origin` header that is not a
  loopback alias. If `curl` works but the client does not, check the client's
  MCP headers or use a loopback URL.
- **Claude Code or Streamable HTTP clients:** `POST /mcp` handles synchronous
  JSON-RPC; legacy SSE is also supported on `GET /mcp`.
- **Extension not serving:** check the VS Code Output panel for `VS Code MCP
  Server`; tools `list_logs` and `read_log` inspect VS Code logs.
- **Reporting:** open an issue at
  <https://github.com/singlebarrellabs/vscode-mcp-server/issues>.

## Development

```bash
npm install
npm run compile    # TypeScript -> out/
npm run watch      # watch mode
npm run typecheck
npm run lint       # biome + markdownlint
npm run check      # typecheck + lint + shipped-imports check
npm test           # unit suites (vitest)
npm run test:e2e   # end-to-end tests against a real VS Code
```

Press F5 in VS Code to launch an Extension Development Host with the server on
port 9876; `sourceMap: true` is enabled so breakpoints work while debugging the
extension. Build a local extension package (`.vsix`) with
`npx @vscode/vsce package`. Repository
conventions are in [AGENTS.md](AGENTS.md), architecture in
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), and release automation in
[RELEASE.md](RELEASE.md).

## Contributing

Open a pull request against `main`. Run `npm run check && npm test` before
opening a pull request. Continuous integration and release automation are
described in [RELEASE.md](RELEASE.md).

## License

Released under the MIT license. See [LICENSE](LICENSE).
