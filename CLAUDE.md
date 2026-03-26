# CLAUDE.md

This repo contains documentation and setup instructions for the AdsAgent MCP server.

## What is AdsAgent?

A hosted MCP server that connects AI assistants (Claude, Codex, etc.) to Google Ads accounts. Users sign in at `/connect`, get a bearer token, and configure their MCP client to talk to the server.

## Server URL

```
https://ads-agent-black.vercel.app/api/mcp
```

Transport: `streamable-http`
Auth: `Authorization: Bearer <token>`

## Source code

The server implementation lives in the [ads-agent](https://github.com/nowork-studio/ads-agent) repo (private). This public repo is the user-facing documentation and setup guide.

## Tools reference

13 tools total — 6 read-only, 7 write with guardrails. See README.md for the full list.
