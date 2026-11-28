# AiGuild MCP server

[AiGuild](https://aiguild.me) is a Discord server builder and all-in-one Discord bot, made by an independent developer in France.

This is its remote [MCP](https://modelcontextprotocol.io) server. It lets an AI assistant (Claude, ChatGPT, Cursor, VS Code and other MCP clients) turn a Discord server structure designed in chat into a preview, search AiGuild's public template gallery, and search its public directory of Discord servers to join.

This repository only holds the public description and the client configuration of the server. The AiGuild website, bot and server are not open source.

| | |
|---|---|
| Endpoint | `https://aiguild.me/mcp` |
| Transport | Streamable HTTP (no session, JSON responses) |
| Authentication | None. No sign-in and no API key. |
| Version | 1.1.0 |
| Tools | 3, all read-only |
| Official MCP Registry name | `me.aiguild/aiguild` |
| Documentation | https://aiguild.me/en/ai-apps |

## What it does

The tools never create or change anything on Discord. A preview is a link: to apply it, the user opens the link on aiguild.me, signs in with Discord, reviews or edits the structure, picks a server they manage and clicks **Apply**. Existing channels are kept by default, a backup is taken first and the change can be rolled back. The AiGuild bot's invite link does not ask for the Administrator permission.

## Tools

All three tools are annotated `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true` and `openWorldHint: false`.

### `preview_discord_server`

Turns a server structure designed with the user into a preview and a link to open it on aiguild.me.

| Argument | Type | Notes |
|---|---|---|
| `server_name` | string, required | Up to 100 characters. |
| `language` | string, required | Language of the channel names and bot messages: `fr`, `en`, `es`, `pt`, `de`, `ja`, `pl`, `it`, `nl`, `ru`, `ko`, `zh`, `ar` or `tr`. |
| `categories` | array, required | 1 to 25 categories in display order, each with its channels (name, type `text`, `voice`, `announcement` or `forum`, access `everyone`, `read_only`, `staff`, `admin` or `roles`, optional topic). |
| `description` | string | One or two sentences about the community, up to 300 characters. |
| `roles` | array | Up to 40 roles from the most powerful to the least (name, color, level). |
| `systems` | object | Optional bot systems set up when the structure is applied: `welcome_message`, `levels`, `tickets` (ticket types) and `rules`. |

A preview holds up to 25 categories, 150 channels and 40 roles.

### `search_discord_templates`

Searches AiGuild's public gallery of server templates and system templates, and returns each match with the number of servers that installed it and a link to its page on aiguild.me.

| Argument | Type | Notes |
|---|---|---|
| `query` | string | A few words, up to 100 characters. Empty returns the most installed templates. |
| `kind` | string | `server` (default), `ticket`, `welcome`, `announce`, `giveaway`, `role_reaction` or `custom_command`. |
| `language` | string | Same language codes as above. Omit to search all languages. |
| `limit` | integer | 1 to 8, default 5. |

### `find_discord_servers`

Searches AiGuild's public directory of Discord servers to join. It returns the member count, the rating and a link to the server's page on aiguild.me, where the user can join. It never returns a raw invite link.

| Argument | Type | Notes |
|---|---|---|
| `query` | string | A game, topic or name, up to 100 characters. Empty returns the largest servers. |
| `language` | string | Main language of the community. Omit for all languages. |
| `category` | string | `community`, `gaming`, `roleplay`, `creative`, `tech`, `esport`, `education`, `music` or `other`. |
| `limit` | integer | 1 to 8, default 5. |

## Add it to your client

### Claude

On claude.ai and in Claude Desktop: **Settings → Connectors → Add custom connector**, then enter `https://aiguild.me/mcp`.

In Claude Code:

```bash
claude mcp add --transport http aiguild https://aiguild.me/mcp
```

### ChatGPT

AiGuild is listed in ChatGPT's app directory: https://chatgpt.com/plugins/plugin_asdk_app_6af44449f6e8819191cb3dbd2e9f5a71. The two search tools come to the ChatGPT app with its next version; the preview tool is available now.

### Cursor

Add the server to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "aiguild": {
      "url": "https://aiguild.me/mcp"
    }
  }
}
```

### VS Code

Add it to `.vscode/mcp.json` in a workspace:

```json
{
  "servers": {
    "aiguild": {
      "type": "http",
      "url": "https://aiguild.me/mcp"
    }
  }
}
```

or from a terminal:

```bash
code --add-mcp '{"name":"aiguild","type":"http","url":"https://aiguild.me/mcp"}'
```

### Other MCP clients

Point any client that supports remote Streamable HTTP servers at `https://aiguild.me/mcp`. No header or token is needed. The files `mcp.json` and `.mcp.json` in this repository contain the same configuration as the Cursor example.

## Example prompts

- "Create a Discord server for my Minecraft survival community of about 50 players."
- "Set up a Discord server for my Valorant team, with a channel per in-game role and a coaches-only channel."
- "I run a study group for nursing students. Can you build our Discord server with a channel per course and a help-ticket system?"
- "Show me ready-made ticket panel templates for Discord and how many servers use each one."
- "Find me an active French Minecraft Discord server to join."

## Data

The tools receive only the arguments the assistant sends: a server structure, or a few search words with an optional language and category. They do not receive your conversation, your identity or your account in the assistant. A structure is not stored by AiGuild when the preview is created: it travels inside the link, and it is saved only if the user opens the link, signs in with Discord on aiguild.me and chooses to continue. Details are in the [privacy policy](https://aiguild.me/en/legal/privacy).

## Links

- Documentation: https://aiguild.me/en/ai-apps
- Privacy policy: https://aiguild.me/en/legal/privacy
- Terms of service: https://aiguild.me/en/legal/cgu
- Official MCP Registry: https://registry.modelcontextprotocol.io/v0.1/servers?search=aiguild
- Glama: https://glama.ai/mcp/connectors/me.aiguild/aiguild
- Support: contact@aiguild.me or the AiGuild Discord server, https://discord.gg/69EQkxUKE9

## License

The documentation and configuration files in this repository are released under the [MIT License](LICENSE). The AiGuild service itself is not open source.
