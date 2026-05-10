# Security

This is a security-hardened fork of [hald/things-mcp](https://github.com/hald/things-mcp) (v0.7.3).

## Changes from upstream

### 1. Removed osascript shell interpolation (command injection mitigation)

**File:** `src/things_mcp/url_scheme.py` → `execute_url()`

The upstream implementation executed Things URLs via:

```python
subprocess.run([
    'osascript', '-e',
    f'do shell script "open -g \\"{url}\\""'
], ...)
```

This pattern interpolates the `url` variable inside a shell command string executed by `osascript`. While `urllib.parse.quote()` in `construct_url()` mitigates most injection vectors, the pattern itself is fragile — a sufficiently crafted input could potentially escape the quoting and inject arbitrary shell commands.

**This fork** replaces it with:

```python
subprocess.run(['open', '-g', url], check=True, capture_output=True)
```

By passing the URL as a list element to `subprocess.run` (no `shell=True`), the URL is never interpreted by a shell. This eliminates the command injection vector entirely.

### 2. Added URL scheme validation

**File:** `src/things_mcp/url_scheme.py` → `execute_url()`

Added a guard that validates the URL starts with `things:///` before execution:

```python
if not url.startswith("things:///"):
    raise ValueError(f"Invalid Things URL scheme: {url[:50]}")
```

This prevents `execute_url()` from being used to open arbitrary URLs (`http://`, `file://`, or system paths) even in prompt injection scenarios where an attacker manipulates the LLM into constructing a non-Things URL.

## General security considerations for things-mcp

These apply to both this fork and the upstream version:

- **No authentication in HTTP mode**: When `THINGS_MCP_TRANSPORT=http`, the server accepts connections without any authentication. Use `127.0.0.1` (default) and avoid `0.0.0.0` unless you understand the implications.
- **Full database access**: The server exposes all Things 3 data (Inbox, Today, Logbook, Trash, notes, checklists) without filtering. Any MCP client connected to the server has complete read access.
- **Prompt injection risk**: As with any MCP server, an LLM agent could be manipulated into creating, modifying, or completing tasks without explicit user intent. This is an architectural risk of MCP, not specific to this server.
- **No outbound network calls**: The server makes no external network requests. All data processing is local.

## Reporting vulnerabilities

For issues specific to this fork, open an issue at [elizagarate/things-mcp](https://github.com/elizagarate/things-mcp/issues).

For issues in the upstream project, report to [hald/things-mcp](https://github.com/hald/things-mcp/issues).
