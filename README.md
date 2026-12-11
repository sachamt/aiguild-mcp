# AiGuild MCP server

[AiGuild](https://aiguild.me) is a Discord server builder and all-in-one Discord bot, made by an independent developer in France (not affiliated with aiguild.ai, aiguild.io or aiguild.dev).

This is its remote [MCP](https://modelcontextprotocol.io) server. It lets an AI assistant (Claude, ChatGPT, Cursor, VS Code and other MCP clients) build and run a Discord server: turn a structure designed in chat into a preview, search AiGuild's template gallery and server directory, and, once the user connects their Discord account, read a server they manage (activity, members, tickets, settings) and change it: channels, roles, permissions, tickets, giveaways, levels, welcome messages, emojis and more.

This repository only holds the public description and the client configuration of the server. The AiGuild website, bot and server are not open source.

| | |
|---|---|
| Endpoint | `https://aiguild.me/mcp` |
| Transport | Streamable HTTP |
| Authentication | None for the 3 public tools. OAuth (Discord sign-in on aiguild.me) for the management tools. |
| Version | 1.2.0 |
| Tools | 64: 21 read-only, 43 that prepare or apply changes |
| Official MCP Registry name | `me.aiguild/aiguild` |
| Documentation | https://aiguild.me/en/ai-apps |

## How changes are made

Nothing changes on Discord without the user's confirmation. The `create_`, `edit_`, `set_`, `post_`, `delete_`, `install_` and `configure_` tools prepare a change on a card; the user reviews it, and `apply_card` applies it only after they agree. Most changes can be undone for 24 hours with `undo_change`. The assistant can only do what the connected user's own Discord permissions allow, on servers where the AiGuild bot is present.

A preview from `preview_discord_server` is a link: to apply it, the user opens it on aiguild.me, signs in with Discord, reviews or edits the structure, picks a server they manage and clicks **Apply**. Existing channels are kept by default, a backup is taken first and the change can be rolled back. The AiGuild bot's invite link does not ask for the Administrator permission.

## Tools

### Public, no sign-in (read-only)

| Tool | What it does |
|---|---|
| `preview_discord_server` | Preview a Discord server on AiGuild |
| `search_discord_templates` | Search AiGuild's Discord templates |
| `find_discord_servers` | Find Discord servers to join |

### Read a server you manage (read-only, Discord sign-in)

| Tool | What it does |
|---|---|
| `list_my_servers` | List my servers |
| `get_server_overview` | Get server overview |
| `get_server_stats` | Get server stats |
| `get_members_and_staff` | Get members and staff |
| `get_system_settings` | Get system settings |
| `get_tickets_giveaways_events` | Get tickets, giveaways and events |
| `get_recent_changes` | Get recent changes |
| `get_weekly_report` | Get weekly report |
| `get_channel_details` | Get channel details |
| `get_invites_report` | Get invites report |
| `get_member_level` | Get member level |
| `get_level_reward_suggestions` | Get level reward suggestions |
| `get_server_audit` | Get server audit |
| `list_open_tickets` | List open tickets |
| `get_ticket_summaries` | Get ticket summaries |
| `get_my_account` | Get my AiGuild account |
| `get_conversation_topics` | Get conversation topics |
| `open_server_editor` | Open the server editor |

### Change a server you manage (confirmed on a card, Discord sign-in)

| Tool | What it does |
|---|---|
| `run_server_audit` | Run a server audit |
| `create_channels` | Create channels and categories |
| `edit_channel` | Edit a channel |
| `archive_channel` | Archive a channel |
| `set_channel_permissions` | Set channel permissions |
| `delete_channel` | Delete a channel |
| `delete_category` | Delete a category |
| `create_roles` | Create roles |
| `edit_role` | Edit a role |
| `set_role_permissions` | Set role permissions |
| `delete_role` | Delete a role |
| `set_member_roles` | Give or remove a role |
| `set_member_nickname` | Set a member nickname |
| `adjust_member_xp` | Adjust member XP |
| `reset_server_xp` | Reset server XP |
| `start_xp_boost` | Start an XP boost |
| `stop_xp_boost` | Stop the XP boost |
| `set_level_rewards` | Set level rewards |
| `set_invite_counting` | Set invite counting |
| `post_message` | Post a message |
| `reply_in_ticket` | Reply in a ticket |
| `post_role_buttons` | Post role buttons |
| `create_event` | Create a scheduled event |
| `configure_system` | Configure an AiGuild system |
| `add_list_item` | Add a list item |
| `update_list_item` | Update a list item |
| `delete_list_item` | Delete a list item |
| `install_tickets` | Install the ticket system |
| `remove_system` | Remove an AiGuild system |
| `start_giveaway` | Start a giveaway |
| `edit_giveaway` | Edit a giveaway |
| `end_giveaway` | End a giveaway now |
| `reroll_giveaway` | Reroll a giveaway |
| `cancel_giveaway` | Cancel a giveaway |
| `edit_server_settings` | Edit server settings |
| `add_emoji` | Add a server emoji |
| `delete_emoji` | Delete a server emoji |
| `add_sticker` | Add a server sticker |
| `delete_sticker` | Delete a server sticker |
| `set_verification_level` | Set verification level |
| `apply_card` | Apply the pending card |
| `undo_change` | Undo a change |
| `discard_card` | Discard the pending card |

## Add it to your client

### Claude

On claude.ai and in Claude Desktop: **Settings → Connectors → Add custom connector**, then enter `https://aiguild.me/mcp`.

In Claude Code:

```bash
claude mcp add --transport http aiguild https://aiguild.me/mcp
```

### ChatGPT

AiGuild is listed in ChatGPT's app directory: https://chatgpt.com/plugins/plugin_asdk_app_6af44449f6e8819191cb3dbd2e9f5a71.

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

Point any client that supports remote Streamable HTTP servers at `https://aiguild.me/mcp`. The three public tools need no header or token; the management tools use the standard MCP OAuth flow (the client opens a Discord sign-in on aiguild.me). The files `mcp.json` and `.mcp.json` in this repository contain the same configuration as the Cursor example.

## Example prompts

- "Create a Discord server for my Minecraft survival community of about 50 players."
- "Set up a Discord server for my Valorant team, with a channel per in-game role and a coaches-only channel."
- "I run a study group for nursing students. Can you build our Discord server with a channel per course and a help-ticket system?"
- "Show me ready-made ticket panel templates for Discord and how many servers use each one."
- "Find me an active French Minecraft Discord server to join."
- "How active was my server this week, and which channels are dead?"
- "Add a giveaway for 1 month of Nitro in #events, ending Sunday 8 pm."
- "Install a ticket system with an AI that answers members, staff-only access."

## Data

The three public tools receive only the arguments the assistant sends: a server structure, or a few search words with an optional language and category. They do not receive your conversation, your identity or your account in the assistant. A structure is not stored by AiGuild when the preview is created: it travels inside the link, and it is saved only if the user opens the link, signs in with Discord on aiguild.me and chooses to continue. The management tools read and change only the servers the connected user owns, administers or moderates, within that user's own Discord permissions. Details are in the [privacy policy](https://aiguild.me/en/legal/privacy).

## Links

- Documentation: https://aiguild.me/en/ai-apps
- Privacy policy: https://aiguild.me/en/legal/privacy
- Terms of service: https://aiguild.me/en/legal/cgu
- Official MCP Registry: https://registry.modelcontextprotocol.io/v0.1/servers?search=aiguild
- Glama: https://glama.ai/mcp/connectors/me.aiguild/aiguild
- Support: contact@aiguild.me or the AiGuild Discord server, https://discord.gg/69EQkxUKE9

## License

The documentation and configuration files in this repository are released under the [MIT License](LICENSE). The AiGuild service itself is not open source.
