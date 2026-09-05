# BanLink setup guide

BanLink connects LiteBans to your Discord server: punishments issued in game show up in a staff channel, and your staff can moderate from Discord with slash commands. Setup takes about ten minutes.

## Requirements

- A Spigot or Paper server, Minecraft 1.8 or newer, running Java 8 or newer.
- LiteBans installed and working.
- A Discord server where you have the *Manage Server* permission.

## 1. Create the Discord bot

1. Open https://discord.com/developers/applications and click **New Application**. Name it, for example `BanLink`.
2. In the left menu, open **Bot**. Click **Reset Token** and copy the token. You will paste it into the config in a moment. Treat it like a password.
3. Still on the Bot page, no *Privileged Gateway Intent* is needed. Leave them off.
4. In the left menu, open **OAuth2**, then **URL Generator**. Tick the scopes `bot` and `applications.commands`. Under *Bot permissions*, tick **View Channels**, **Send Messages** and **Embed Links**. If you plan to use the mirror (game bans and mutes repeated on Discord), also tick **Ban Members** and **Moderate Members**.
5. Open the generated link and invite the bot to your server.

## 2. Install the plugin

1. Drop `BanLink.jar` into `plugins/` and start the server once. BanLink creates `plugins/BanLink/config.yml` and tells you in the console that no token is configured yet. That is expected.
2. Open `plugins/BanLink/config.yml`. Every option is explained in the file. Fill in:
   - `discord.token`: the bot token from step 1.
   - `discord.guild-id`: your Discord server ID. Enable *Developer Mode* in Discord (User Settings, Advanced), then right-click the server icon and choose *Copy Server ID*.
   - `discord.staff-channel-id`: the channel where in-game punishments will be posted. Right-click the channel, *Copy Channel ID*. Make it staff-only.
   - `audit.channel-id`: the channel where every action taken from Discord is logged. Required before staff can moderate from Discord. Make it staff-only too.
   - `permissions`: the Discord roles allowed to use the commands, by level. Right-click a role, *Copy Role ID*. See [commands.md](commands.md) for what each level can do.
   - Put every ID between quotes.
3. Run `/banlink reload` in game (as an operator) or `banlink reload` from the console.

## 3. Check that everything works

Run `/banlink status` in game. A healthy setup looks like this:

```
BanLink v1.0.0 ok
 Discord: connected as BanLink, gateway 100 ms, commands on "Your server"
 LiteBans: hooked (v2.19.0), listening for punishments
 Staff channel: #staff
 Audit channel: #audit
 Link storage: yaml (links.yml, 0 links), mirror off
```

Anything still missing is listed under *Config* with the exact key to fix. The same report is available on Discord with `/banlink status`.

Then issue a test punishment in game, for example `/tempban SomePlayer 1m test`. An embed appears in the staff channel within a second. Lift it with `/unban SomePlayer` and a second embed follows.

## 4. Optional features

- **Account linking**: players run `/link` in game, get a six-character code, and type `/link code:XXXXXX` on Discord. Nothing to configure. See [commands.md](commands.md).
- **Mirror**: with `mirror.enabled: true`, a game ban also bans the linked Discord account and a game mute becomes a Discord timeout. The bot needs *Ban Members* and *Moderate Members*, and its role must be above the roles of the people it moderates. Discord never allows a timeout on a server administrator or owner.
- **Shared storage**: on a network, set `storage.type: mysql` so every server shares the same account links. BanLink downloads the database driver on first use; see the comments in `config.yml`.

## Updating

Replace the jar and restart. Your `config.yml` is kept; new options are documented in the changelog and can be added by hand, or you can compare with the default file shipped inside the jar.

Having trouble? See [troubleshooting.md](troubleshooting.md).
