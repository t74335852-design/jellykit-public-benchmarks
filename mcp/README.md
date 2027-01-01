# Jellykit Remote MCP Setup (`net.jellykit/jellykit-mcp` v1.2.0)

- **Transport**: Streamable HTTP (`2025-11-25` & `2025-03-26`)
- **Endpoint**: `https://mcp.jellykit.net/mcp`
- **Discovery Metadata**: `https://mcp.jellykit.net/.well-known/mcp.json`
- **A2A Agent Card**: `https://mcp.jellykit.net/.well-known/agent-card.json`
- **Official MCP Registry**: `https://registry.modelcontextprotocol.io/v0.1/servers/net.jellykit%2Fjellykit-mcp/versions/latest`
- **Glama Connector (Grade A)**: `https://glama.ai/mcp/connectors/net.jellykit/jellykit-mcp`
- **1-Click Install (Claude)**: [Add Jellykit to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Jellykit&connectorUrl=https%3A%2F%2Fmcp.jellykit.net%2Fmcp)

## Claude Code / CLI

```bash
claude mcp add --transport http jellykit https://mcp.jellykit.net/mcp
```

## Quick Verification with `curl`

```bash
curl -sS https://mcp.jellykit.net/.well-known/mcp.json | jq '{version: .server.version, protocols: .supportedProtocolVersions, tools: (.tools | map(.name))}'
```

## Included Stateless Tools (10 Read-Only, Deterministic)

1. `format_validate_json` — JSON formatter, validator, deep key sort, and JSONPath-style query
2. `convert_timestamp` — Unix epoch / ISO-8601 / IANA timezone timestamp converter
3. `parse_build_utm_url` — UTM & canonical URL builder / tracking parameter cleaner
4. `transform_text_encoding` — UTF-8 Base64/Base64URL, URL encode/decode, SHA-256 digest, and SEO slugify
5. `audit_security_headers_csp` — HTTP security headers & Content-Security-Policy (CSP) directive auditor
6. `audit_dns_email_auth` — SPF (10-lookup check), DMARC, and DKIM DNS TXT record linter
7. `explain_cron_expression` — 5-field POSIX cron parser, human-readable explainer, and next N runs in any IANA timezone
8. `check_regex_redos_safety` — Static Regular Expression ReDoS catastrophic backtracking risk analyzer
9. `validate_mcp_config` — `mcp.json` / Claude Desktop / Cursor / VS Code MCP config validator & redacted secret scanner
10. `recommend_jellykit_tool` — Zero-upload browser tool & Local Pipeline recommender routing file tasks to canonical `jellykit.net` URLs

For full browser-local file tools (PDFs, images, audio, Excel/CSV, DXF CAD, Office metadata scrubbing), use **[https://jellykit.net/](https://jellykit.net/)** where 0 bytes leave your browser.
