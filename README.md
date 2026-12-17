# Monograph for AI assistants

Connect your AI assistant to [Monograph](https://usemonograph.com), a writing tool for LinkedIn. Save ideas to your Brain, write drafts in your own voice, see your calendar, and check how recent posts did.

Agents cannot publish instantly. An agent can schedule a post at least 10 minutes ahead, so you have time to check, change or cancel it.

## What is in this repository

| Path | Purpose |
| --- | --- |
| `plugin.json` | Agent Plugins manifest |
| `.cursor-plugin/plugin.json` | Cursor plugin manifest (adds the logo) |
| `mcp.json` | Hosted MCP server: `https://usemonograph.com/mcp` (`streamable-http`) |
| `skills/monograph/SKILL.md` | Short guide that teaches an assistant when to use each tool |

There is no application code and there are no secrets here. The MCP server is hosted by Monograph.

## Sign in

The first time the assistant uses Monograph it opens a Monograph sign-in page in your browser (a secure email link, no password). You approve the connection there. You can disconnect any app in Monograph under Settings, then Connect AI agents.

You need a Monograph account. A 7-day trial is available at <https://usemonograph.com>.

## Tools

`save_to_brain`, `search_brain`, `get_voice`, `create_draft`, `update_draft`, `list_drafts`, `list_scheduled_posts`, `schedule_post`, `reschedule_post`, `cancel_scheduled_post`, `linkedin_status`, `get_post_performance`, `top_posts`.

Full guide: <https://usemonograph.com/mcp-guide>

## Install

- **Cursor:** add this repository as a plugin from the Cursor marketplace, or add the server URL under MCP settings.
- **Rakazo:** Integrations, then From GitHub, and paste this repository URL.
- **Any MCP client:** use the server URL `https://usemonograph.com/mcp` with OAuth.

## Links

- Privacy: <https://usemonograph.com/privacy>
- Terms: <https://usemonograph.com/terms>
- Support: <support@usemonograph.com>

Monograph is operated by Readylog Ltd.
