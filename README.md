# mcp-server-sequential-thinking · Linux stdio

Built with [mcp-pack](https://github.com/MauricioPerera/mcp-pack) from https://github.com/modelcontextprotocol/servers.
See manifest.json for provenance and licenses/ for notices.

Run `sh mcp test` then `sh mcp list`, `sh mcp search QUERY` or `sh mcp describe NAME`.
Call with `sh mcp call NAME '{}'` or pass JSON on stdin with `sh mcp call NAME -`.
Each CLI command starts the original server. Use `sh mcp serve` for a persistent stdio client.
The catalog snapshot and tools/ shortcuts reflect build time. The CLI discovers live tools.

Requires Linux (amd64, arm64), sh, dirname, uname and executable files.
If download lost file permissions, run `chmod +x bin/*`. Check integrity with `sha256sum -c SHA256SUMS`.
Requires glibc 2.28+, an executable temporary directory and space for the unpacked runtime. Dependencies and their notices are inside the runtime archive. No global installation.
External service requirements of the original server still apply.
