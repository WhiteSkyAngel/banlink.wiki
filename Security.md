# How BanLink handles security

BanLink sits between two systems that both hold power over your community: LiteBans, which decides who may play, and Discord, where your staff talks. This page explains what BanLink does to keep that bridge safe, so you can judge it rather than trust it.

## What BanLink never does

- **It never touches the LiteBans database directly.** It listens to LiteBans events and sends LiteBans commands, through the public LiteBans API only. No database credentials, no table names, no raw access.
- **It never sends an IP address to Discord.** IP bans are announced as IP bans; the address itself is never part of any message, whatever the settings.
- **It never asks for a password.** Account linking uses a six-character code shown in game and typed on Discord. The code lives five minutes, works once, and is only ever kept as a SHA-256 hash in memory.
- **It never pings anyone.** Mentions are disabled on every message the bot sends, so a reason like `@everyone` typed by a player cannot notify your whole server.

## Who may do what

- Discord roles map to three levels (helper, moderator, admin) in `config.yml`. **Anyone whose roles are not listed is refused.** There is no default access.
- The check runs on the Minecraft server, on the member data Discord attaches to each interaction. Nothing a Discord client claims is trusted.
- Every moderation command has a rate limit per Discord user, so a compromised staff account cannot fire dozens of punishments per second.

## Every action from Discord is traceable

- Moderation from Discord is **disabled until an audit channel is configured**, and refuses to run if that channel becomes unusable. Each action is written there with the Discord user's name and ID, the exact command sent to LiteBans, and the outcome.
- The same line is written to the server console. Even if the Discord server disappears, the trail exists.
- Commands are executed as the console, and the resulting punishment in the staff channel says *Console via Discord: @user*.

## Input from Discord is treated as hostile

- Player names must be real Minecraft usernames: letters, digits, underscores, at most sixteen characters. Nothing else reaches LiteBans.
- Durations must match the LiteBans syntax.
- Reasons lose control characters and anything LiteBans could read as a command flag. A reason that starts with a duration is refused on permanent commands, because LiteBans would turn the punishment into a temporary one.
- Discord markdown and Minecraft colour codes in names and reasons are neutralised before display.

## Least privilege on Discord

- The bot requests **no optional gateway intent**. It cannot read messages, see presences or list members.
- It only needs *View Channels*, *Send Messages* and *Embed Links*. *Ban Members* and *Moderate Members* are needed only if you enable the mirror.
- The bot token stays in `config.yml` and is only ever sent to Discord. BanLink warns you if that file is writable by every user of the machine.

## What BanLink stores

- Account links: the Minecraft UUID, the player name at link time, the Discord user ID and a timestamp. In `plugins/BanLink/links.yml`, or in your own MySQL/MariaDB database with its own tables.
- Nothing else. No messages, no IPs, no tokens beyond the configuration file.
- With MySQL, the database password stays in `config.yml`: it is never printed in the console, in `/banlink status` or on Discord.

## Third-party code

BanLink bundles well-known open-source libraries (the Discord library JDA and its dependencies) unmodified. Their licences and notices are in `THIRD-PARTY-NOTICES.md` inside the jar. The MySQL driver is not bundled: it is downloaded from Maven Central only if you choose MySQL storage, and its checksum is verified before it is loaded.
