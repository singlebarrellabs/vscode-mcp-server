# Client configuration and programmatic clients

## Client configuration with TLS and authentication

Enable TLS and optionally authentication through VS Code settings
(`vscode-mcp-server.tlsCertPath`, `tlsKeyPath`, `authToken`) or environment
variables (`MCP_TLS_CERT_PATH`, `MCP_TLS_KEY_PATH`, `MCP_AUTH_TOKEN`), then
update the client URL and headers.

### opencode (TLS)

```jsonc
{
  "mcp": {
    "vscode-mcp": {
      "type": "remote",
      "url": "https://127.0.0.1:9876/mcp",
      "headers": {
        "Authorization": "Bearer <your-token>"
      }
    }
  }
}
```

### Claude Desktop and Claude Code (TLS)

```json
{
  "mcpServers": {
    "vscode-mcp": {
      "type": "remote",
      "url": "https://127.0.0.1:9876/mcp",
      "headers": {
        "Authorization": "Bearer <your-token>"
      }
    }
  }
}
```

### Cursor (TLS)

In Cursor Settings, Features, MCP Servers:

```text
Name: vscode-mcp
Type: remote
URL: https://127.0.0.1:9876/mcp
Headers: { "Authorization": "Bearer <your-token>" }
```

### Python with TLS and auth

```python
from mcp import ClientSession
from mcp.client.sse import sse_client

async with sse_client(
    "https://127.0.0.1:9876/mcp",
    headers={"Authorization": "Bearer <your-token>"},
) as transport:
    async with ClientSession(transport) as session:
        result = await session.list_tools()
```

### TypeScript basic client

```typescript
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { SSEClientTransport } from "@modelcontextprotocol/sdk/client/sse.js";

const transport = new SSEClientTransport(new URL("http://127.0.0.1:9876/mcp"));
const client = new Client({ name: "my-agent", version: "1.0.0" });
await client.connect(transport);
const tools = await client.listTools();
```

### TypeScript with TLS and auth

```typescript
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { SSEClientTransport } from "@modelcontextprotocol/sdk/client/sse.js";

const transport = new SSEClientTransport(
  new URL("https://127.0.0.1:9876/mcp"),
  { headers: { Authorization: "Bearer <your-token>" } }
);
const client = new Client({ name: "my-agent", version: "1.0.0" });
await client.connect(transport);
```

### curl checks

Plain HTTP:

```bash
curl -s -X POST http://127.0.0.1:9876/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

HTTPS, with optional auth:

```bash
curl -sk https://127.0.0.1:9876/mcp \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <your-token>' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Bearer tokens over plain HTTP can be intercepted on the local network. Use TLS
for any non-loopback access; a non-loopback bind refuses to start without an
auth token.

## Clients that only support stdio

The server exposes HTTP and SSE endpoints only. For a stdio-only client, use an
SSE-to-stdio bridge such as `mcp-remote` or a thin wrapper pointed at
`http://127.0.0.1:9876/mcp`.
