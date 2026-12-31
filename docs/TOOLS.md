# Tools reference

The leader endpoint exposes 54 tools, including LSP (Language Server Protocol)
queries. Worker windows expose 53 of them; `list_workspaces` is registered only
on the leader.

| Tool | Module | Description |
| --- | --- | --- |
| `execute_command` | commands | Execute any VS Code command by ID |
| `list_commands` | commands | List available VS Code commands (optionally internal) |
| `get_code_actions` | commands | Get available refactors and quick fixes at a line |
| `open_file` | navigation | Open a file in the editor |
| `open_file_at_line` | navigation | Open a file at a specific line |
| `open_file_at_position` | navigation | Open a file at a specific line and column |
| `select_lines` | navigation | Select lines in the active editor |
| `reveal_in_explorer` | navigation | Reveal a file in the Explorer sidebar |
| `focus_editor` | navigation | Focus the editor group |
| `close_editor` | navigation | Close the active editor |
| `close_all_editors` | navigation | Close all editors |
| `get_open_editors` | editors | List open editors: path, visible, active, unsaved, group |
| `list_files` | workspace | List files by glob pattern |
| `read_file` | workspace | Read file content |
| `read_files` | workspace | Read multiple files in one call; per-file errors inline |
| `apply_workspace_edit` | workspace | Multi-file edit batch (ranges, create, delete) |
| `get_file_info` | workspace | Size, modified time, and type for one or more paths |
| `write_file` | workspace | Write content to a file (creates or overwrites) |
| `create_file` | workspace | Create a new empty file |
| `delete_file` | workspace | Delete a file or directory (trash by default) |
| `get_workspace_folders` | workspace | List workspace roots |
| `get_configuration` | configuration | Read effective VS Code settings (section or key) |
| `list_workspaces` | cluster | List windows: id, name, folders, role, state (leader only) |
| `add_workspace_folder` | workspace | Add a folder to a multi-root workspace |
| `update_workspace_folder` | workspace | Rename or re-path a workspace folder |
| `remove_workspace_folder` | workspace | Remove a folder from the workspace |
| `search_files` | search | Grep file contents across the workspace (regex optional) |
| `list_logs` | logs | List VS Code log sessions and files |
| `read_log` | logs | Read or tail a VS Code log file with optional grep |
| `start_debugging` | debug | Start a debug session from a launch configuration |
| `stop_debugging` | debug | Stop the active debug session |
| `step_over` | debug | Step over the current line |
| `step_into` | debug | Step into the function at the current line |
| `step_out` | debug | Step out of the current function |
| `continue` | debug | Continue execution in the debugger |
| `add_breakpoint` | debug | Add a breakpoint at a file and line |
| `remove_breakpoint` | debug | Remove a breakpoint at a file and line |
| `list_breakpoints` | debug | List all breakpoints |
| `get_debug_variables` | debug | Get frame-local variables from a paused session |
| `get_stack_trace` | debug | Get call stack frames |
| `evaluate_in_debug_console` | debug | Frame-scoped evaluate against paused locals |
| `execute_in_terminal` | terminal | Execute a command in the integrated terminal |
| `get_terminal_output` | terminal | Get captured terminal output |
| `find_references` | lsp | Find references to the symbol at the cursor |
| `go_to_definition` | lsp | Go to the symbol definition |
| `go_to_type_definition` | lsp | Go to the type definition |
| `go_to_implementation` | lsp | Go to the symbol implementation |
| `get_hover` | lsp | Get hover information at the cursor |
| `get_diagnostics` | lsp | Get file diagnostics (capped at 200 lines) |
| `get_document_symbols` | lsp | Get symbols in the active document |
| `get_workspace_symbols` | lsp | Search workspace symbols |
| `get_call_hierarchy` | lsp | Get incoming and outgoing call hierarchy |
| `rename_symbol` | lsp | Rename a symbol across the workspace |
| `get_completions` | lsp | Get completion items at the cursor |

## Multi-root workspaces

File, navigation, search, and breakpoint tools default to the first workspace
folder. Pass `workspaceFolder` to target another folder on `read_file`,
`read_files`, `write_file`, `apply_workspace_edit`, `create_file`,
`delete_file`, `list_files`, `open_file`, `open_file_at_line`,
`open_file_at_position`, `reveal_in_explorer`, `add_breakpoint`, and
`remove_breakpoint`. `get_configuration` accepts `workspaceFolder` to fold in
that folder's settings. `search_files` searches every folder unless
`workspaceFolder` or `path` scopes it.

## Debugging

`start_debugging` finds a launch configuration by name in two places, preferring
folder-level configs:

1. A folder's `.vscode/launch.json`; pass `folder` to target a specific
   workspace folder (defaults to the first).
2. The workspace file (`*.code-workspace`) `launch` section, available in
   multi-root workspaces opened from a workspace file.

For workspace-file configs the extension reads the configuration from the
workspace file and starts it directly, which also avoids a VS Code quirk where
name-based lookup with an undefined folder fails.

`evaluate_in_debug_console` resolves the top stack frame's `frameId` and passes
it to the debug adapter protocol (DAP) `evaluate` request, so expressions see
paused local variables:

```text
evaluate_in_debug_console("pre")   -> 69.75
evaluate_in_debug_console("self")  -> Order(order_id='ORD-001', ...)
```

Without a paused debug session it falls back to global-scope evaluation.

Debug workflow:

1. Open the target file: `open_file("src/main.py")`
2. Set breakpoints: `add_breakpoint("src/main.py", 42)`
3. Start debugging: `start_debugging("Launch Config Name")`
4. Step: `step_over()`, `step_into()`, `step_out()`
5. Inspect: `get_stack_trace()`, `get_debug_variables()`,
   `evaluate_in_debug_console("my_var")`
6. Continue: `continue()`
7. Stop: `stop_debugging()`

## Terminal, search, and LSP limits

- `execute_in_terminal` creates and tracks integrated terminals, keeps at most
  15 open, and captures output for up to 30 seconds per execution, retaining
  the last 100 KB per terminal. `get_terminal_output` captures output only for
  terminals created through `execute_in_terminal`; full capture requires shell
  integration.
- `search_files` skips files larger than 512 KB, scans at most 2,000 files,
  returns at most 1,000 matches, and accepts up to 10 context lines.
- `get_diagnostics` caps output at 200 lines and appends a `... and N more`
  suffix when truncated.
- `get_configuration` redacts keys whose dotted path segments look like
  `token`, `secret`, `password`, `api_key`, `credential`, `connection_string`,
  `private_key`, `authorization`, `auth`, or `bearer`, and masks URL userinfo.
  Redaction is name-based: a secret under an innocuous key is not detected.
- `apply_workspace_edit` validates the batch before applying it, but the apply
  itself is one VS Code workspace edit with no rollback; a rejected batch is not
  guaranteed to leave prior edits undone. Deletes in the batch go through the OS
  trash unless `files.enableTrash` is off.
- `delete_file` moves to the OS trash by default (`useTrash: false` deletes
  permanently), and `recursive` defaults to false.

Cluster routing and window targeting are documented in
[CLUSTERS.md](CLUSTERS.md).
