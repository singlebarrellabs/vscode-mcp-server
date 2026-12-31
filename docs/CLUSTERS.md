# Cluster mode and cross-host windows

Every VS Code window runs one cluster member. Exactly one window (the
**leader**) owns the HTTP port; every other window (a **worker**) connects to
it over the **HTTP member channel**, the same mechanism on one machine and
across hosts. Clients connect to the single leader port and target a specific
window through the `workspace` argument on `tools/call` or `tools/list`, or
through a `workspaceFolder` tool argument.

## Cross-host clusters

A VS Code **dev container** window and a window on the **host machine** join
the same cluster automatically over the same HTTP member channel:

- The leader publishes two extra routes on its HTTP port (only when cluster
  membership is enabled):
  - `GET /cluster/stream?id=<sessionId>`: server-sent events carrying
    leader-to-worker messages (one JSON `IpcMessage` per `event: message`).
  - `POST /cluster/message?id=<sessionId>`: worker-to-leader messages; the
    leader responds `202 {"accepted": true}`.
- The worker keeps the SSE stream open and sends heartbeats (`PING`) every
  `HEARTBEAT_INTERVAL_MS` (5 s). Two missed `PONG`s mark the leader as lost
  and trigger re-election.
- Registration is bounded by `REGISTER_TIMEOUT_MS` (5 s); a worker that cannot
  reach a candidate leader within that window moves on.

### Host to container discovery

A **Docker dev container** window probes the host leader through an ordered
candidate chain, taking the first host that answers (or the first that is
free, in which case the container window promotes and the host window later
joins it through the loopback `valid` probe and HTTP join):

1. `vscode-mcp-server.leaderHost` / `MCP_LEADER_HOST`: explicit override
   (always wins when set);
2. `host.docker.internal`: Docker Desktop and OrbStack resolve this to the
   host loopback;
3. the container's **default gateway**: Linux native Docker routes the
   container's default traffic to the host's bridge interface, so no
   `extra_hosts` or `devcontainer.json` networking config is needed.

The reverse direction (host window joining a container leader) works out of
the box: a container leader binds `127.0.0.1` inside the container, and VS
Code's port forwarding reaches it. `forwardPorts` tunnels to `localhost`
inside the container, and the leader also calls
`vscode.env.asExternalUri` for the port it actually bound (election may
advance past `port` when the base port is taken, and the tunnel follows it),
so VS Code establishes the host-to-container tunnel automatically. The host
side of that tunnel binds `127.0.0.1` unless you set `remote.localPortHost` to
`allInterfaces`.

Port forwarding is the supported path. If you bypass it (devcontainer
`appPort` or compose `ports:`), Docker publishes the port on `0.0.0.0` and a
loopback bind inside the container is unreachable. Set
`vscode-mcp-server.bindHost` to `0.0.0.0` **and** an `authToken` (a
non-loopback bind requires the token).

- `bindHost` takes an IP address or a hostname. A **specific** address (rather
  than `0.0.0.0`) is bound *alongside* `127.0.0.1`, so windows in the same
  namespace still find the leader by probing loopback instead of promoting a
  second one. A value that is neither an IP address nor a hostname is refused
  at startup: a permanent configuration error, never retried.
- On **Linux** hosts, a host leader binds `127.0.0.1` **plus** its detected
  Docker bridge addresses (`docker0`, `br-*`, `cni-podman0`, ...), so
  containers reach it at `<bridge-ip>:<port>`. Because those bridge addresses
  are non-loopback, the leader refuses to start unless an auth token is set
  (`vscode-mcp-server.authToken` or `MCP_AUTH_TOKEN`); see the security
  section in [README](../README.md).
- `host.docker.internal` is only a valid default inside a Docker dev
  container. Other remote environments (attached container, SSH, WSL, ...) do
  **not** probe for a host leader unless you set
  `vscode-mcp-server.leaderHost` (or `MCP_LEADER_HOST`) explicitly.
- If your container networking still cannot reach the host (WSL2 without
  Docker Desktop, rootless Podman with a custom bridge name, ...), point the
  container window at the right address with the
  `vscode-mcp-server.leaderHost` setting or the `MCP_LEADER_HOST` env var, or
  add `"extra_hosts": ["host.docker.internal:host-gateway"]` to
  `devcontainer.json`.

## list_workspaces

`list_workspaces` returns one row per window. Each row carries stable identity
plus live editor state:

```json
[
  {
    "id": "/path/to/folder:12345",
    "instanceId": "9f7b...uuid...",
    "instanceName": "My Project",
    "displayName": "My Project",
    "folders": ["/path/to/folder"],
    "role": "leader",
    "state": {
      "activeFile": "/path/to/folder/src/main.ts",
      "openEditors": ["/path/to/folder/src/main.ts", "/path/to/folder/src/util.ts"]
    }
  }
]
```

- `role`: `"leader"` (owns the port) or `"worker"` (joined over HTTP).
- `state.activeFile`: absolute path of the active editor, when one is open
  (omitted otherwise).
- `state.openEditors`: absolute paths of all open editor tabs; always present.

State is refreshed automatically as editors open, close, or change focus
(debounced, pushed over the member channel for workers), so two windows on the
same folder are distinguishable by which files they have open.

`list_workspaces` is registered on the leader only; a worker window exposes the
other 53 tools.

## Targeting a window

Pass `workspace` on `tools/call` or `tools/list` to route to a specific window.
Accepted values:

- a row `id` from `list_workspaces`
- an `instanceId` (stable per-window UUID)
- a folder path contained in that window's `folders`
- a folder **basename** from that window's `folders` (for example
  `"my-project"` for `/path/to/my-project`); the shortest matching prefix wins,
  with the leader keeping ties
- a window's `displayName` or `instanceName`

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "open_file",
    "arguments": { "path": "src/main.ts" },
    "workspace": "/path/to/folder"
  }
}
```

Most MCP clients (opencode, Claude Code, ...) do not support non-standard
top-level `params` fields, so the leader also resolves routing references from
**tool arguments**. On every `tools/call` it checks `arguments.workspace` and
`arguments.workspaceFolder` using the same accepted values as above (id,
instanceId, display name, folder path, or folder basename):

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "search_files",
    "arguments": {
      "query": "TODO",
      "workspaceFolder": "my-project"
    }
  }
}
```

Routing order per call:

1. Top-level `params.workspace`: explicit window id, path, or displayName.
2. Tool argument `workspace` or `workspaceFolder`: same resolution, useful
   when the client cannot send top-level params. Tools that already interpret
   `workspaceFolder` as a multi-root folder name work unchanged: the leader
   resolves it first, then the target window's tool resolves it against that
   window's own folders (by name or full path).
3. Path inference: any string argument that looks like an absolute path or a
   workspace-relative path is matched against each window's `folders` by
   prefix or basename.

An unresolved `workspaceFolder` reference falls through to path inference and
finally the leader. The tool itself then reports "folder not found" against
the leader's folders, so local multi-root behavior is preserved.

Without `workspace`, calls target the leader window.
