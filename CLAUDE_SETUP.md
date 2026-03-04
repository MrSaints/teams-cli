# Claude Code Setup Instructions

Follow these steps to set up the `teams` CLI for the user.

## 1. Prerequisites

- `uv` must be installed. If not: `curl -LsSf https://astral.sh/uv/install.sh | sh`
- Ensure `~/.local/bin` is on PATH

## 2. Install

Download the `teams` script from `https://raw.githubusercontent.com/MrSaints/teams-cli/main/teams` to `~/.local/bin/teams` and make it executable (`chmod +x`).

## 3. Authenticate

Tell the user to run `teams setup` in their terminal — it requires interactive input (Client ID and Tenant ID from their Teams admin). This step cannot be done by Claude Code.

## 4. Add to CLAUDE.md

Append the following to `~/.claude/CLAUDE.md` (create if it doesn't exist):

```markdown
## Microsoft Teams

The `teams` CLI is available on PATH for querying Microsoft Teams messages.

Commands:
- `teams search <query>` — Search messages across Teams (KQL supported)
- `teams teams` — List joined teams
- `teams channels <team_id>` — List channels in a team
- `teams messages <team_id> <channel_id> [--since 24h] [--top 50]` — Get channel messages
- `teams chats [--top 20]` — List recent chats
- `teams chat <chat_id> [--since 2h] [--top 50]` — Get chat messages

All commands support `--json` for raw JSON output.

When given a Teams URL, extract the chat/channel ID from the URL path and use the
appropriate command. Chat URLs contain a thread ID like `19:...@thread.v2`.
```
