# BanLink troubleshooting

Start with `/banlink status` in game or `banlink status` in the console: it names what is wrong and which config key to fix. The console messages below are the ones you are most likely to meet.

## Discord connection

**No Discord bot token: the Discord side of BanLink is off.**
`discord.token` is empty. Paste the token from the developer portal (Bot page) and run `/banlink reload`.

**discord.token does not look like a Discord bot token.**
A bot token has three parts separated by dots. You probably copied the application ID, the client secret or a truncated value. Copy the token again from the Bot page.

**Discord rejected the bot token.**
The token was reset or belongs to another application. Reset it on the Bot page, paste the new one, `/banlink reload`.

**Could not connect to Discord (...). BanLink will retry on its own.**
The server has no network yet, or Discord is down. BanLink retries after 15 s, 30 s, 1 min, 2 min, then every 5 min. Nothing to do unless it never recovers: then check the server's outgoing connections.

**The bot is not a member of the Discord server with ID ...**
`discord.guild-id` is not the server the bot was invited to, or the bot was never invited. The console prints the servers the bot is in and an invite link.

**Could not register slash commands ... applications.commands scope**
The bot was invited without the `applications.commands` scope. Generate the invite link again (OAuth2, URL Generator) with both `bot` and `applications.commands`, open it, and re-invite. No need to kick the bot first.

## Slash commands do not appear in Discord

- `discord.guild-id` is empty: commands are registered globally and Discord can take up to an hour to show them. Fill in the server ID, `/banlink reload`, and they appear within seconds.
- The bot was invited without the `applications.commands` scope: see above.
- Discord caches commands: press Ctrl+R in the Discord client.

**You are not allowed to use this command. It requires the helper level.**
The user's roles are not mapped under `permissions` in `config.yml`. Add the role ID to the right level and `/banlink reload`. Roles are checked at each command, no restart needed.

## Channels

**no text channel with ID ... is visible to the bot**
The ID is wrong, or the bot cannot see the channel. Check the channel's permissions: the bot's role needs *View Channel*.

**the bot lacks View Channel, Send Messages or Embed Links in #...**
Give the bot's role those three permissions on the channel.

**Moderation from Discord is disabled until the audit channel works.**
`audit.channel-id` is empty or unusable. BanLink refuses to run moderation commands without a working audit channel, by design: every action from Discord must be traceable. Fix the channel and `/banlink reload`.

**Punishment #... was not posted to Discord: the bot is not connected.**
The bot was starting or reconnecting when the punishment happened. It is not queued; LiteBans keeps the record and `/history` shows it.

## LiteBans

**LiteBans not found. Install LiteBans next to BanLink, it is required.**
LiteBans is not in `plugins/`, or failed to start. Check the LiteBans lines earlier in the console.

**LiteBans did not record anything within 5 seconds.**
Sent from Discord, the command reached LiteBans but produced no entry: the player name is unknown to LiteBans, there was nothing to lift, or the player is offline for a `/kick`. The console shows LiteBans' own answer.

**The reason must not start with a duration.**
`/ban Steve 30d scam` would become a 30-day ban, because LiteBans reads `30d` as a duration. Use `/tempban`, or reword the reason.

## Account linking and mirror

**Unknown or expired code.**
Codes last five minutes and work once. Run `/link` in game again. Three failed attempts in ten minutes block further attempts for ten minutes.

**Mirror: could not apply "timed out" ... Missing Permissions**
The bot needs *Moderate Members* (for timeouts) and *Ban Members* (for bans), and its highest role must be above the highest role of the target. Discord never allows a timeout on a server administrator or owner, whatever the bot's permissions.

**Link storage failed to open (mysql ...)**
Host, port, database, user or password are wrong, or the database refuses connections from the Minecraft server's address. The console shows the database's own error. With `storage.type: mysql`, BanLink also needs to download the driver once; without internet, place `mariadb-java-client-3.5.10.jar` in `plugins/BanLink/libs/` yourself.

## Java and server versions

BanLink runs on Minecraft 1.8 through the latest version, on any Java from 8 up. If the plugin does not load at all with an *UnsupportedClassVersionError*, the server runs a Java older than 8, which Minecraft itself no longer supports.

## Running next to DiscordSRV or another Discord bot plugin

BanLink ships its own copy of the Discord library, renamed so it cannot conflict with other plugins. Both can run on the same server with different bots, or even the same bot token. Using the same token is not recommended: each plugin would register its own commands under the same bot.

## Still stuck?

Set `advanced.debug: true`, restart, and share the console lines starting with `[BanLink]` along with the output of `banlink status`.
