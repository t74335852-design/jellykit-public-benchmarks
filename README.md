# Jellykit.net — Browser File-Processing Benchmarks (CC BY 4.0) & Remote MCP Fixtures

Official open dataset, DevTools zero-upload verification guide, and Model Context Protocol (MCP) configuration templates for **[Jellykit.net](https://jellykit.net/)** — 685 free browser-local tools (including 234 developer & security utilities) for PDFs, images, audio, spreadsheets, CAD, and developer workflows with zero server uploads and zero programmatic display ads.

> **Official Domain Provenance**: The sole official web domain for this project is **`https://jellykit.net/`** (Remote MCP endpoint: `https://mcp.jellykit.net/mcp` · Official MCP Registry: [`net.jellykit/jellykit-mcp`](https://registry.modelcontextprotocol.io/v0.1/servers/net.jellykit%2Fjellykit-mcp/versions/latest)). Third-party domains such as `jellykit.site`, `jellykit.dev`, or `jellykit.app` are unaffiliated with Jellykit.net.

## 2026 Reproducible Client-Side Benchmarks (9 Workloads · 0 Bytes Uploaded)

Full interactive report and methodology: **[https://jellykit.net/research/browser-file-processing-benchmarks/](https://jellykit.net/research/browser-file-processing-benchmarks/)**  
Canonical CSV dataset: [`data/browser-benchmarks-2026.csv`](./data/browser-benchmarks-2026.csv) · JSON: [`data/benchmarks.json`](./data/benchmarks.json)

| Workload | Tool | Median | p95 | Throughput | Upload Bytes |
|---|---|---:|---:|---:|---:|
| Merge 10 PDFs (50 pages total) losslessly | [Merge PDF](https://jellykit.net/tools/pdf-merge/) | `9.04 ms` | `10.05 ms` | `5.82 MB/s` | `0 B` |
| Lossless metadata strip + object stream rewrite (50p PDF) | [Compress PDF](https://jellykit.net/tools/pdf-compress/) | `7.75 ms` | `8.85 ms` | `5.79 MB/s` | `0 B` |
| Resize 4K (3840x2160) PNG -> 1600x900 WebP @ q82 | [Image Convert](https://jellykit.net/tools/image-convert/) | `48.70 ms` | `50.60 ms` | `164.86 MB/s` | `0 B` |
| 10 MB binary buffer AES-256-GCM encrypt + decrypt | [Encrypt File](https://jellykit.net/tools/encrypt-file/) | `6.10 ms` | `6.40 ms` | `3,278.69 MB/s` | `0 B` |
| Parse 50,000-row x 8-col RFC 4180 CSV & serialize JSON | [CSV to JSON](https://jellykit.net/tools/csv-to-json/) | `60.43 ms` | `75.24 ms` | `78.46 MB/s` | `0 B` |
| Parse 2,500-entity ASCII DXF & plot vector A3 PDF | [DXF to PDF](https://jellykit.net/tools/dxf-to-pdf/) | `96.17 ms` | `101.12 ms` | `1.03 MB/s` | `0 B` |
| Scrub OOXML metadata/comments + 40-section DOCX -> Markdown | [DOCX to Markdown](https://jellykit.net/tools/docx-to-markdown/) | `7.05 ms` | `7.66 ms` | `1.10 MB/s` | `0 B` |
| Encode 30s stereo 48 kHz Float32 PCM -> 16-bit PCM WAV | [Audio Converter](https://jellykit.net/tools/audio-converter/) | `9.22 ms` | `9.39 ms` | `1,191.58 MB/s` | `0 B` |
| Compress 20 text files (~2 MB) into 1 DEFLATE ZIP archive | [ZIP Creator](https://jellykit.net/tools/zip-create/) | `20.64 ms` | `24.02 ms` | `89.06 MB/s` | `0 B` |

*Measured on `2026-12-24` (5 iterations per workload across Headless Chromium 148 and local V8; 0 external upload requests verified).*

## Official Remote MCP Server (`net.jellykit/jellykit-mcp` v1.2.0 · 10 Read-Only Tools)

Connect 10 stateless deterministic developer & DevSecOps utilities directly in Claude, Cursor, VS Code, or any Streamable HTTP MCP client (`2025-11-25` & `2025-03-26`, no auth required, 0 file uploads):

- **1-Click Install**: [Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Jellykit&connectorUrl=https%3A%2F%2Fmcp.jellykit.net%2Fmcp) · [1-Click Cursor & VS Code links on Jellykit.net](https://jellykit.net/developer/#jk-dev-mcp-connect)
- **Claude Code CLI**: `claude mcp add --transport http jellykit https://mcp.jellykit.net/mcp`
- **Endpoint**: `https://mcp.jellykit.net/mcp`
- **MCP Discovery**: `https://mcp.jellykit.net/.well-known/mcp.json`
- **A2A Agent Card**: `https://mcp.jellykit.net/.well-known/agent-card.json`
- **Official MCP Registry**: [`net.jellykit/jellykit-mcp`](https://registry.modelcontextprotocol.io/v0.1/servers/net.jellykit%2Fjellykit-mcp/versions/latest)
- **Glama Connector (Grade A)**: [`net.jellykit/jellykit-mcp`](https://glama.ai/mcp/connectors/net.jellykit/jellykit-mcp)
- **Ready-to-paste client configs & tool list**: see [`mcp/`](./mcp/)

## Verify Zero-Upload Processing Yourself

Follow [`verify/devtools-audit-checklist.md`](./verify/devtools-audit-checklist.md) or the live verification guide at **[https://jellykit.net/verify/](https://jellykit.net/verify/)** using Chrome DevTools Network (`All`) and Offline mode.

## Official Links

- Website: https://jellykit.net/
- Local Pipeline Studio (5 shareable workflows): https://jellykit.net/pipelines/
- Methodology & Live CSP Disclosure: https://jellykit.net/methodology/
- Release Changelog (RSS 2.0): https://jellykit.net/changelog.xml
- YouTube Walkthroughs: https://www.youtube.com/@jellykitnet
- Contact: `support@jellykit.net`

## License

- Benchmark dataset (`data/*`): **[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)** — cite `Jellykit.net (2026), Browser File-Processing Benchmarks, https://jellykit.net/research/browser-file-processing-benchmarks/`.
- Configuration templates & documentation (`mcp/*`, `verify/*`): **MIT License**.
