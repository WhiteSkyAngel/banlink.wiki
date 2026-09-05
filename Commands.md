# BanLink commands

## Levels

Discord roles are mapped to three levels in `config.yml` under `permissions`. Levels stack: a moderator can do everything a helper can. Anyone whose roles are not listed is refused, always. The check happens on the Minecraft server, never in Discord.

| Level | Discord commands |
|---|---|
| everyone | `/link`, `/unlink` (own account only) |
| helper | `/warn`, `/kick`, `/history`, `/banlink status` |
| moderator | helper + `/mute`, `/tempmute`, `/unmute`, `/tempban` |
| admin | moderator + `/ban`, `/unban`, `/unlink player:` |

## Discord slash commands

All replies are private (only the person who ran the command sees them).

### Moderation

| Command | Options | What it does |
|---|---|---|
| `/ban` | `player`, `reason`, `silent` | Permanent ban |
| `/tempban` | `player`, `duration`, `reason`, `silent` | Ban for a limited time |
| `/unban` | `player`, `reason`, `silent` | Lift a ban |
| `/mute` | `player`, `reason`, `silent` | Permanent mute |
| `/tempmute` | `player`, `duration`, `reason`, `silent` | Mute for a limited time |
| `/unmute` | `player`, `reason`, `silent` | Lift a mute |
| `/warn` | `player`, `reason`, `silent` | Warn |
| `/kick` | `player`, `reason`, `silent` | Kick an online player |

- `player` is a Minecraft username. IP addresses are never accepted from Discord.
- `duration` uses the LiteBans syntax: `30m`, `12h`, `7d`, `2w`, `1mo`, `1y`, combinable like `1d12h`.
- `reason` is optional; LiteBans uses its default when empty. A reason must not start with a duration on `/ban`, `/mute` and `/warn`, because LiteBans would read it as one. Use `/tempban` or `/tempmute` for timed punishments.
- `silent` hides the in-game broadcast, like the `-s` flag.

Each command is sent to LiteBans as a console command and confirmed only once LiteBans records the entry: the reply shows the punishment ID. If nothing is recorded within five seconds (unknown player, nothing to lift), the reply says so. Every command is written to the audit channel and to the server console with the Discord user's name and ID.

### Information

| Command | Options | What it does |
|---|---|---|
| `/history` | `player` (username or UUID) | The player's LiteBans record, newest first, eight entries per page with buttons to navigate |
| `/banlink status` | | Health of the bridge: Discord, LiteBans, channels, storage, configuration problems |

### Account linking

| Command | Options | What it does |
|---|---|---|
| `/link` | `code` | Links this Discord account to the Minecraft account that generated the code in game |
| `/unlink` | `player` (admins only) | Removes your own link, or, with `player`, someone else's |

Codes last five minutes, work once, and a Discord user gets three attempts per ten minutes.

## In-game commands

| Command | Permission | What it does |
|---|---|---|
| `/link` | `banlink.link` (everyone by default) | Shows a one-time code to type on Discord |
| `/banlink status` | `banlink.admin` (operators by default) | Health of the bridge |
| `/banlink reload` | `banlink.admin` | Re-reads `config.yml`, reconnects the bot, reloads the links file |

If another plugin also registers `/link`, Bukkit keeps both reachable: BanLink's is `/banlink:link`.

## Rate limit

One Discord user may run at most `advanced.rate-limit` moderation commands per ten seconds (five by default).
