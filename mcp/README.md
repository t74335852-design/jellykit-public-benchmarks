# Jellykit Remote MCP Setup (`net.jellykit/jellykit-mcp` v1.1.0)

- **Transport**: Streamable HTTP (`2025-03-26`)
- **Endpoint**: `https://mcp.jellykit.net/mcp`
- **Discovery Metadata**: `https://mcp.jellykit.net/.well-known/mcp.json`
- **A2A Agent Card**: `https://mcp.jellykit.net/.well-known/agent-card.json`
- **Official MCP Registry**: `https://registry.modelcontextprotocol.io/v0.1/servers/net.jellykit%2Fjellykit-mcp/versions/latest`

## Quick Verification with `curl`

```bash
curl -sS https://mcp.jellykit.net/.well-known/mcp.json | jq .server
```

## Included Stateless Tools

1. JSON formatter, validator, and JSONPath-style query
2. Unix epoch / ISO-8601 / IANA timezone timestamp converter
3. UTM & canonical URL builder / cleaner
4. Text transforms (Base64, URL encode/decode, SHA-256 digest, slugify)

For full browser-local file tools (PDFs, images, audio, Excel/CSV, DXF CAD, Office metadata scrubbing), use **[https://jellykit.net/](https://jellykit.net/)** where 0 bytes leave your browser.
