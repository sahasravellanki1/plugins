# Changelog

All notable changes to this plugin will be documented here.

## 0.7.0 — initial release

- Added the `taskade` MCP server pointing at Taskade's hosted Streamable HTTP endpoint (`https://www.taskade.com/mcp`), with no API key, client ID, or `placement` configured. Cursor discovers the server's OAuth configuration (OAuth 2.0 with PKCE and automatic client registration) when the plugin connects.
- Added Taskade's 14 skills (`taskade`, `taskade-build-app`, `taskade-spreadsheet-to-app`, `taskade-fix-app`, `taskade-report`, `taskade-check-app`, `taskade-fix-first-screen`, `taskade-secure-app`, `taskade-fix-flows`, `taskade-clone-kit`, `taskade-publish-app`, `taskade-build-agent`, `taskade-repo-to-project`, `taskade-markdown`), copied unchanged from `taskade/mcp` at commit `d38e36b56101db8feb2cbf79ba1b61d0ad315ebc`.
- Version matches the vendor's `.cursor-plugin/plugin.json` (0.7.0).
- The endpoint, its OAuth metadata, and `tools/list` could not be probed from the authoring environment because `www.taskade.com` is blocked by the network allowlist.
- Logo: Taskade's official mark (`assets/logo.png`, 512×512) from the vendor repository.
