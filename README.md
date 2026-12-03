<p align="center"><img src="assets/logo.png" width="96" alt="Motionflare"></p>

# Motionflare for AI assistants

Turn a website URL into an on-brand launch video without leaving your chat or coding agent. Motionflare reads your site and builds the video from its real logo, colors, copy and screenshots, with an original score. Ask for changes in plain words, make a vertical cut for Reels or Shorts, then export the MP4.

This repo packages the Motionflare MCP server and the `launch-video` skill for Claude Code, Codex, Gemini CLI and Grok Build (formerly Cursor). The server runs at Motionflare; there is no code to run on your machine.

- MCP server: `https://api.motionflare.ai/mcp` (streamable HTTP, OAuth sign-in, no API key)
- Official MCP Registry: `ai.motionflare/motionflare`
- Setup guide for every app: [motionflare.ai/mcp](https://motionflare.ai/mcp)

## Install

### Claude Code

```
/plugin marketplace add Motionflare/motionflare-plugin
/plugin install motionflare@motionflare
```

Then run `/mcp`, choose motionflare and sign in.

### Codex

```
codex plugin marketplace add Motionflare/motionflare-plugin
codex plugin add motionflare@motionflare
codex mcp login motionflare
```

### Gemini CLI

```
gemini extensions install https://github.com/Motionflare/motionflare-plugin
```

Gemini CLI opens the sign-in page the first time a tool needs it.

### Grok Build (formerly Cursor)

[Add Motionflare to Grok Build](https://cursor.com/en/install-mcp?name=motionflare&config=eyJ1cmwiOiJodHRwczovL2FwaS5tb3Rpb25mbGFyZS5haS9tY3AifQ%3D%3D), or add this under `mcpServers` in `~/.cursor/mcp.json`:

```json
"motionflare": { "url": "https://api.motionflare.ai/mcp" }
```

### Claude (web, desktop, mobile)

[Add Motionflare as a custom connector](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Motionflare&connectorUrl=https%3A%2F%2Fapi.motionflare.ai%2Fmcp), then select Connect and sign in.

### ChatGPT and other apps

Add a remote MCP server at `https://api.motionflare.ai/mcp`. It signs in with OAuth, so it needs no API key or headers. Step-by-step instructions are at [motionflare.ai/mcp](https://motionflare.ai/mcp).

## Try it

> Make a 15-second launch video for https://example.com

Your assistant gets the price first and asks before it spends any credits. Every video also lands in your Motionflare projects, where you can keep editing.

Check the connection with: "What would a 15-second Motionflare video cost?"

## What's inside

| Path | For |
|---|---|
| `.mcp.json` | The remote server, shared by Claude Code, Codex and Grok Build |
| `skills/launch-video/` | How an agent briefs, prices, revises and exports a video |
| `.claude-plugin/` | Claude Code plugin and marketplace |
| `.codex-plugin/`, `.agents/plugins/` | Codex plugin and marketplace |
| `.cursor-plugin/` | Grok Build plugin |
| `gemini-extension.json` | Gemini CLI extension |
| `server.json` | The [MCP Registry](https://registry.modelcontextprotocol.io) entry |

## Links

[Website](https://motionflare.ai) · [Privacy](https://motionflare.ai/privacy) · [Terms](https://motionflare.ai/terms) · [Contact](https://motionflare.ai/contact)

## License

MIT for the files in this repo. The Motionflare service is covered by its [terms](https://motionflare.ai/terms).
