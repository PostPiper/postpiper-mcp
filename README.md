# PostPiper MCP

Draft, review, schedule, and publish social posts with the hosted [PostPiper](https://www.postpiper.ai/) MCP server.

This repository contains an Agent Plugins 1.1.0 connector and a companion skill for compatible AI clients. There is no server to run or dependency to install from this repository. The remote endpoint is `https://mcp.postpiper.ai/mcp` over Streamable HTTP.

## Connect

1. Add a remote MCP server in your AI client's connection settings.
2. Set the endpoint to `https://mcp.postpiper.ai/mcp` and use Streamable HTTP transport.
3. Sign in to your PostPiper account through the client's OAuth flow.
4. Ask: “Use PostPiper to list my connected social accounts. Do not create or publish anything.”

Clients that support Agent Plugins can use this repository's `plugin.json` and `mcp.json`. If your client supports skills, enable `skills/postpiper-social-posts/SKILL.md` for the posting workflow. Configuration formats and installation steps vary by client.

A PostPiper account is required. Connect social accounts at [PostPiper Accounts](https://www.postpiper.ai/dashboard/accounts). No connected social account is needed to check your PostPiper identity or list accounts.

## Authentication

OAuth is the default. Compatible MCP clients discover authorization endpoints from the hosted server. The server advertises `postpiper:read`, `postpiper:write`, and `offline_access`; the connection requires read and write access, with offline access used for refresh tokens when requested by the client.

Alternatively, if your client supports bearer-token authentication and you already have a PostPiper API key, configure it as the bearer token in the client's private connection settings. Keep credentials in private connection settings. Never put secrets, `${VAR}` placeholders, or tokens in the manifest or endpoint URL.

If dynamic client registration is unavailable, configure an appropriately registered client ID and optional secret using your client's OAuth settings.

## Capabilities

- Identify your signed-in account and list connected social accounts.
- Create and edit drafts, and retrieve their full details.
- List drafts, scheduled, published, or failed posts by account, platform, or time range.
- Import public HTTPS images and reuse existing PostPiper media in drafts.
- Publish or schedule supported drafts after reviewing the content, media, target account, and time.

Follow the connected server's current tool descriptions for supported platforms, media limits, and required fields. Availability can change independently of this connector. Device uploads through `open_media_uploader` require an MCP Apps-compatible host. Public HTTPS image import is the portable alternative.

Example prompts:

> Create a draft for my connected X account: “Testing my PostPiper workflow.” Leave it as a draft.

> Show my scheduled posts for next week in Asia/Shanghai.

> Show the full draft and its target account before asking me to approve publication.

Draft creation and media uploads do not publish. Publishing and scheduling require explicit confirmation. Check a failed or timed-out write before retrying to avoid duplicate actions.

## Repository layout

```text
plugin.json                          Plugin identity and listing metadata
mcp.json                             Public hosted MCP connection
skills/postpiper-social-posts/SKILL.md Posting workflow for bots
```

See the [PostPiper MCP documentation](https://www.postpiper.ai/docs/mcp) for more information.
