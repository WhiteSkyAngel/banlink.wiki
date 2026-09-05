# BanLink permissions

Three different things are called "permissions" around BanLink. This page covers all three.

## 1. Who may use the Discord commands: levels in `config.yml`

Staff access on Discord is decided by the role mapping under `permissions` in `plugins/BanLink/config.yml`, not by Discord's own permissions. BanLink checks the roles of the member on the Minecraft server, at every command. Anyone whose roles are not listed is refused.

```yaml
permissions:
  helper:
    role-ids: ["123456789012345678"]
  moderator:
    role-ids: ["234567890123456789"]
  admin:
    role-ids: ["345678901234567890", "456789012345678901"]
```

Right-click a role in Discord and choose *Copy Role ID* (Developer Mode must be enabled). Several roles can share a level. Levels stack: a moderator role can do everything a helper role can.

| Level | Discord commands |
|---|---|
| everyone (no role needed) | `/link`, `/unlink` for your own account |
| helper | `/warn`, `/kick`, `/history`, `/banlink status` |
| moderator | helper + `/mute`, `/tempmute`, `/unmute`, `/tempban` |
| admin | moderator + `/ban`, `/unban`, `/unlink player:` |

Changes take effect after `/banlink reload`. No restart, no re-invite.

Discord also shows a permission hint on each command (for example *Moderate Members*), which controls who *sees* the command in the client. It is only a hint: whoever sees it is still checked against the role mapping above.

## 2. In-game permission nodes

For your permissions plugin (LuckPerms or similar).

| Node | Default | Grants |
|---|---|---|
| `banlink.admin` | operators | `/banlink status` and `/banlink reload` |
| `banlink.link` | everyone | `/link`, to get a code and link a Discord account |

BanLink adds no permission to LiteBans commands: in game, staff keep using LiteBans exactly as before.

## 3. What the bot needs on Discord

Set when you invite the bot (OAuth2 URL Generator) or afterwards on its role.

| Permission | Needed for |
|---|---|
| View Channels, Send Messages, Embed Links | Posting in the staff channel and the audit channel |
| Ban Members | Only if `mirror.ban` is on: banning and unbanning the linked Discord account |
| Moderate Members | Only if `mirror.mute` is on: timing out the linked Discord account |

The bot needs **no privileged gateway intent**: leave *Presence*, *Server Members* and *Message Content* off on the Bot page of the developer portal.

For the mirror, the bot's highest role must sit above the roles of the people it moderates, and Discord never allows a timeout on a server administrator or owner.
