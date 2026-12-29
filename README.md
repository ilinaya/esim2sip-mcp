# esim2sip for AI assistants

Connect Claude and other MCP clients to your [esim2sip](https://esim2sip.io) account: Mexico
voice and VoLTE eSIM lines that register on your own PBX or SBC.

This repository holds the public client-side pieces only: a Claude plugin with two skills,
the Claude Code marketplace manifest, and the server description published to the MCP
registry. The esim2sip service itself is hosted; an esim2sip account is required.

> **Status:** in testing with selected accounts. Opens to all esim2sip customers on 12 January 2027.

## Connect

| Client | How |
|---|---|
| Claude Code | `/plugin marketplace add ilinaya/esim2sip-mcp` then `/plugin install esim2sip@esim2sip`, then `/mcp` and sign in |
| Claude (web, desktop, mobile) | Add the esim2sip connector, or a custom connector with the address below |
| Any MCP client with remote server support | Add an HTTP server with the address below; sign-in is OAuth in your browser |

```
https://mcp.esim2sip.io/mcp
```

What the plugin does, the permissions it asks for and troubleshooting:
[`plugins/esim2sip/README.md`](plugins/esim2sip/README.md).

## Layout

```
.claude-plugin/marketplace.json      Claude Code marketplace manifest
plugins/esim2sip/
  .claude-plugin/plugin.json         plugin manifest
  .mcp.json                          the remote esim2sip MCP server (OAuth sign-in)
  skills/diagnose-line/SKILL.md
  skills/account-health-review/SKILL.md
  README.md
  LICENSE
server.json                          MCP registry entry (remote server, no package)
SECURITY.md                          how to report a vulnerability
LICENSE
```

## Support

https://esim2sip.io/support or hello@esim2sip.io

## License

MIT, see `LICENSE`. It covers the files in this repository, not the esim2sip service.
