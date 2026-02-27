# Charter Governance — Connector Configuration

## Default Configuration (Local stdio)

The default `.mcp.json` connects to Charter's MCP server running locally via stdio:

```json
{
  "mcpServers": {
    "charter": {
      "type": "stdio",
      "command": "python3",
      "args": ["-m", "charter.mcp_server"]
    }
  }
}
```

**Requirements**: `pip install charter-governance[mcp]`

If your Python is not on the default PATH, specify the full path:

```json
{
  "mcpServers": {
    "charter": {
      "type": "stdio",
      "command": "/Library/Frameworks/Python.framework/Versions/3.13/bin/python3",
      "args": ["-m", "charter.mcp_server"]
    }
  }
}
```

## Alternative: Remote SSE Connection

For shared Charter instances (e.g., team server, Mac Mini):

```json
{
  "mcpServers": {
    "charter": {
      "type": "sse",
      "url": "http://your-server:8375/sse"
    }
  }
}
```

Start the SSE server: `charter mcp-serve --transport sse --port 8375`

## Alternative: Charter Daemon

For enterprise deployment with continuous AI tool detection and monitoring:

```json
{
  "mcpServers": {
    "charter": {
      "type": "http",
      "url": "http://localhost:8374/mcp"
    }
  }
}
```

Start the daemon: `charter serve --port 8374`

## Available MCP Tools

Once connected, the following tools are available:

| Tool | Description | Read/Write |
|------|-------------|------------|
| ~~charter `charter_status` | Governance state overview | Read |
| ~~charter `charter_stamp` | Create attribution stamps | Write |
| ~~charter `charter_verify_stamp` | Verify stamp integrity | Read |
| ~~charter `charter_append_chain` | Log events to hash chain | Write |
| ~~charter `charter_read_chain` | Read recent chain entries | Read |
| ~~charter `charter_check_integrity` | Verify chain integrity | Read |
| ~~charter `charter_get_config` | Get active governance rules | Read |
| ~~charter `charter_identity` | Get identity information | Read |
| ~~charter `charter_audit` | Generate audit report | Read |
| ~~charter `charter_dispute_export` | Export dispute evidence package | Read |
| ~~charter `charter_dispute_verify` | Verify dispute evidence package | Read |
| ~~charter `charter_timestamp_anchor` | Create RFC 3161 timestamp anchor | Write |
| ~~charter `charter_timestamp_status` | Timestamp anchoring status | Read |
| ~~charter `charter_merkle_batch` | Batch entries into Merkle tree | Write |
| ~~charter `charter_merkle_prove` | Generate inclusion proof | Read |
| ~~charter `charter_merkle_verify` | Verify entry against tree | Read |
| ~~charter `charter_merkle_exchange_proof` | Create exchange proof | Read |
| ~~charter `charter_merkle_verify_exchange` | Verify exchange proof | Read |
| ~~charter `charter_merkle_status` | Merkle tree status | Read |

## Setup Verification

After configuring your connector, verify it works:

1. Open a Cowork session with the plugin active
2. Run `/governance-status`
3. You should see your identity, governance rules, and chain status

If Charter is not installed, run:
```bash
pip install charter-governance[mcp]
charter bootstrap
```
