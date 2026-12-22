# TournamentStudio MCP server
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-jtparrett-tournamentstudio-mcp-2b80fe9c/badge.svg)](https://www.tensorblock.co/mcp/servers/github-jtparrett-tournamentstudio-mcp-2b80fe9c)


Run a tournament from your AI assistant. Plan a schedule, open registration, seed a bracket, record results and share live standings. Changes appear in the same events you manage on [TournamentStudio](https://tournament.studio).

**Server URL**  `https://tournament.studio/mcp`

[Setup guide](https://tournament.studio/integrations/mcp) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/studio.tournament%2Ftournaments/versions/latest) · [Pricing](https://tournament.studio/pricing) · [Privacy](https://tournament.studio/privacy)

## Connect

1. Add the server URL to a client that supports Streamable HTTP and OAuth with Client ID Metadata Documents (CIMD).
2. Sign in to TournamentStudio and review the requested access.
3. Ask “What’s my TournamentStudio usage?” to check the connection for free.

The MCP server runs on TournamentStudio. This repository contains the public connection settings and tool guide. There is no local server to install.

### Codex CLI

```sh
codex mcp add tournamentstudio --url https://tournament.studio/mcp
codex mcp login tournamentstudio --scopes profile
```

### Claude Code

```sh
claude mcp add --transport http tournamentstudio https://tournament.studio/mcp
```

Use `/mcp` to check the connection and authenticate. For a project configuration, see [.mcp.json](.mcp.json).

### VS Code

Copy the `tournamentstudio` entry from [.vscode/mcp.json](.vscode/mcp.json) into the workspace’s MCP configuration, preserving any servers you already have. Start the server and approve the sign-in prompt.

## Try it

- “Plan a 16-player double elimination bracket with four stations and 12-minute matches. How long should I book the venue?”
- “Create a Swiss tournament called Saturday Open with a 32-player cap and send me the sign-up URL.”
- “Show the next matches and the OBS browser source for the live scoreboard.”

The first prompt previews a schedule. Creating or copying an event uses your hosting allowance. Free accounts get 100 MCP tool calls per UTC calendar month. Unlimited has no monthly tool-call cap. Connecting, listing tools and checking usage are free.

## Tools

| Task | Tools |
| --- | --- |
| Check your account | `get_profile`, `get_usage` |
| Plan and find events | `plan_tournament`, `list_tournaments`, `get_tournament`, `list_templates` |
| Set up events | `create_tournament`, `update_setup`, `save_map`, `import_participants`, `duplicate_tournament` |
| Reuse setups | `save_template`, `delete_template` |
| Manage invitations | `get_invite`, `regenerate_invite`, `preview_invite`, `join_tournament`, `leave_tournament` |
| Manage officials | `add_cohost`, `remove_cohost`, `add_judge`, `judge_myself` |
| Run rounds | `practice_timer`, `start_tournament`, `pair_next_round`, `advance_stage` |
| Score and judge | `record_result`, `submit_judging`, `reopen_match`, `reopen_tournament` |
| Broadcast and export | `set_live_match`, `next_live_match`, `previous_live_match`, `get_screens`, `export_results` |
| Simulate, reset or remove | `fill_random_results`, `reset_tournament`, `delete_tournament` |

## Access and safety

Your assistant can read and change events according to your role. Organisers can see private registration answers. Only connect clients you trust and keep confirmation prompts enabled for changes. Use a test event for simulations. Keep login credentials, private invitations and participant information out of GitHub issues.

The [registry manifest](server.json) identifies this server as `studio.tournament/tournaments`. For support, contact [TournamentStudio](mailto:info@rcdrift.uk).
