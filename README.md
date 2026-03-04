# teams

Microsoft Teams CLI for Claude Code. Query messages for incident reports and context gathering.

An alternative to the Microsoft 365 connector, which is only available on certain plans.


## Requirements

- [uv](https://docs.astral.sh/uv/getting-started/installation/)


## Usage

```bash
./teams setup              # First-time auth (get Client ID and Tenant ID from your Teams admin)
./teams search "outage"    # Search messages across Teams
./teams teams              # List joined teams
./teams channels TEAM_ID   # List channels in a team
./teams messages TEAM_ID CHANNEL_ID --since 24h   # Get channel messages
./teams chats              # List recent chats
./teams chat CHAT_ID --since 2h   # Get chat messages
```

All commands support `--json` for raw JSON output.


## Claude Code Setup

Give Claude Code the URL to this repo and ask it to set up the Teams CLI. It will read [CLAUDE_SETUP.md](CLAUDE_SETUP.md) and follow the steps.


## Azure App Setup (admins only)

1. Azure Portal > Entra ID > App registrations > New
2. Name it, single-tenant, no redirect URI
3. Note the Application (client) ID and Directory (tenant) ID
4. API permissions > Add > Microsoft Graph > Delegated:
   - `User.Read`
   - `Chat.Read`
   - `ChannelMessage.Read.All`
   - `Team.ReadBasic.All`
   - `Channel.ReadBasic.All`
5. Authentication > Allow public client flows > Yes
6. Share the Client ID and Tenant ID with users
