---
description: "Warn, mute, kick and ban, with logs and automatic escalation."
icon: gavel
plugin: moderation
---

# Moderation

Choose which roles can moderate, where actions are logged, whether members are DMed, and set automatic escalation after repeated warnings.

Manage it at **chao.bot/dashboard > your server > Moderation**.

## Setting it up

1. Open **Dashboard > Moderation**.
2. Pick your **moderator** and **admin** roles. See [Dashboard and permissions](../dashboard.md) for what each level can do.
3. Choose a **mod log** channel. Every action is written there with the moderator, reason and case number.
4. Decide whether members get a DM when they're warned, muted, kicked or banned.
5. Optional: set **escalation**, for example a timeout after 3 warnings and a ban after 5.

## Tips

- `/history` and `/modlogs` show a member's past cases, so new staff can see context before acting.
- `/ban` can also ban the member's linked Roblox account from your games. See [Roblox](roblox.md).

## Commands

### /ban

Ban a user from the server and, optionally, from your Roblox game(s).

Who can use it: **Moderators**

```
/ban [user] [reason] [duration] [delete_days] [game] [roblox] [game_duration] [game_only] [allow_alts]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `user` | user | No | User to ban (member or ID) |
| `reason` | text | No | Reason for the ban |
| `duration` | text | No | Lift the Discord ban after this long, e.g. 12h or 7d (empty = permanent) |
| `delete_days` | integer | No | Days of their recent messages to delete (0-7) |
| `game` | text | No | Also ban them from a linked Roblox game (or all of them) |
| `roblox` | text | No | Roblox username or id (defaults to the user's linked account) |
| `game_duration` | text | No | How long the game ban lasts, e.g. 7d or 12h (empty = permanent) |
| `game_only` | boolean | No | Only ban from Roblox — leave their Discord membership alone |
| `allow_alts` | boolean | No | Let their alt accounts keep playing (default: blocked) |

### /history

A member's moderation history in this server.

Who can use it: **Moderators**

```
/history <user> [type] [page]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `user` | user | Yes | Member |
| `type` | text | No | Only show one kind of action Choices: `warn`, `timeout`, `mute`, `kick`, `ban`, `unban`, `automod`. |
| `page` | integer | No | Page number (10 per page) |

### /kick

Kick a member from the server.

Who can use it: **Moderators**

```
/kick <user> [reason]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `user` | user | Yes | Member to kick |
| `reason` | text | No | Reason for the kick |

### /modlogs

Browse this server's moderation log, or look up one case.

Who can use it: **Moderators**

```
/modlogs view [case] [type] [user] [page]
/modlogs reason <case> <reason>
```

| Subcommand | What it does |
| --- | --- |
| `view` | Recent cases, or a single case by number. |
| `reason` | Update the reason on a case. |

### /mute

Mute a member (Discord timeout).

Who can use it: **Moderators**

```
/mute <user> <duration> [reason]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `user` | user | Yes | Member to mute |
| `duration` | text | Yes | e.g. 10m, 2h, 1d (max 28 days) |
| `reason` | text | No | Reason for the mute |

### /note

Private staff notes about a member. Only staff see them.

Who can use it: **Moderators**

```
/note add <user> <text>
/note list <user>
/note remove <id>
```

| Subcommand | What it does |
| --- | --- |
| `add` | Add a note about a member. |
| `list` | Read the notes about a member. |
| `remove` | Remove a note. |

### /purge

Bulk-delete recent messages in this channel.

Who can use it: **Moderators**

```
/purge <amount> [user] [contains]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `amount` | integer | Yes | How many messages (1-100) |
| `user` | user | No | Only delete messages from this user |
| `contains` | text | No | Only delete messages containing this text |

### /slowmode

Set or clear slowmode for this channel.

Who can use it: **Moderators**

```
/slowmode <interval>
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `interval` | text | Yes | e.g. 5s, 30s, 2m, 1h — or "off" |

### /timeout

Time a member out (Discord timeout).

Who can use it: **Moderators**

```
/timeout <user> <duration> [reason]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `user` | user | Yes | Member to time out |
| `duration` | text | Yes | e.g. 10m, 2h, 1d (max 28 days) |
| `reason` | text | No | Reason for the timeout |

### /unban

Lift a ban — on Discord and, optionally, in your Roblox game(s).

Who can use it: **Admins**

```
/unban [user_id] [reason] [game] [roblox] [game_only]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `user_id` | text | No | The banned user's ID |
| `reason` | text | No | Reason |
| `game` | text | No | Also lift their ban in a linked Roblox game (or all of them) |
| `roblox` | text | No | Roblox username or id (defaults to the user's linked account) |
| `game_only` | boolean | No | Only lift the Roblox ban — keep the Discord ban |

### /unmute

Remove a member's timeout.

Who can use it: **Moderators**

```
/unmute <user> [reason]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `user` | user | Yes | Member to unmute |
| `reason` | text | No | Reason |

### /warn

Warn a member.

Who can use it: **Moderators**

```
/warn <user> <reason>
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `user` | user | Yes | Member to warn |
| `reason` | text | Yes | Reason for the warning |

### /warnings

View or clear a member's warnings.

Who can use it: **Moderators**

```
/warnings view <user>
/warnings clear <user>
```

| Subcommand | What it does |
| --- | --- |
| `view` | List a member's warnings in this server. |
| `clear` | Remove all of a member's warnings in this server. |
