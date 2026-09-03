# Guild Tag Manager

Discord bot for tracking clan or guild tags in member display names. Hybrid slash and prefix commands, backed by KynuxDB.

| | |
|---|---|
| **Language** | JavaScript (Node.js) |
| **Entry point** | `clan.js` |

## Highlights

- Slash (`/`) and prefix (`!`) command support
- Persistent storage with `@kynuxcloud/kynuxdb`
- Tag usage statistics for your community
- Configuration through `.env`

## Getting started

```bash
git clone https://github.com/z3itt/discord-guild-tag-manager.git
cd discord-guild-tag-manager
npm install
```

Create `.env`:

```env
BOT_TOKEN=your_discord_bot_token
CLIENT_ID=your_bot_client_id
GUILD_ID=your_development_guild_id
PREFIX=!
```

Run:

```bash
node clan.js
```

## Commands

| Command | Type | Description |
|---------|------|-------------|
| `/baslat` | Slash | Start tag tracking |
| `/stats` | Slash | Show tag statistics |
| `!baslat` | Prefix | Same as `/baslat` |
| `!stats` | Prefix | Same as `/stats` |

## Contact

- **Author:** [z3itt](https://github.com/z3itt)
- **Email:** info@z3itt.com
