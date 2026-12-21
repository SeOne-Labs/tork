# Tork MCP Server

[Back to Tork](README.md) &middot; [Indonesia](README.id.md) &middot; [中文](README.zh-CN.md)

Tork includes a built-in **Model Context Protocol (MCP)** stdio server so external AI coding agents can inspect repository state or request approval-gated Git actions.

## Running the MCP Server

Launch the installed Tork binary with the `--mcp` flag:

```sh
tork --mcp
```

On Windows, point your MCP client to the full executable path (for example `%LOCALAPPDATA%\Tork\tork.exe` with args `["--mcp"]`).

## Example Client Configuration

```json
{
  "mcpServers": {
    "tork": {
      "command": "tork",
      "args": ["--mcp"]
    }
  }
}
```

Adjust `command` to the installed path on your system.

## Safety Model

- **Read-only by default:** Write tools are only exposed when explicitly enabled inside Tork (**Settings → AI & MCP**).
- **Approval gating:** On Windows, mutating operations prompt for confirmation before executing.
- **Bounded output:** Git command output is capped and stripped of inherited `GIT_*` environment overrides.
- **Path validation:** File arguments must be valid repository-relative paths.

## Built-in Tools

Tork exposes repository inspection tools including status, branches, log, diffs, conflicts (`tork_conflicts`), and stashes (`tork_stashes`). Write actions remain disabled in read-only mode.

For issues or feedback regarding MCP integration, open an issue in [SeOne-Labs/tork](https://github.com/SeOne-Labs/tork/issues).
