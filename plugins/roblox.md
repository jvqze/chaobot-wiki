---
description: "Verify members' Roblox accounts and ban or kick players from your games."
icon: cube
plugin: roblox
---

# Roblox

Verification with verified roles, group rank binds and nicknames, plus Discord to Roblox game bans (Roblox Ban API), unbans and live kicks for the experiences your server owns.

Manage it at **chao.bot/dashboard > your server > Roblox**.

## Verification

Members link their account at [chao.bot/verify](https://chao.bot/verify), either by signing in with Roblox or by pasting a phrase into their Roblox About section. One link works in every server that uses ChaoBot.

On **Dashboard > Roblox** you can set:

- verified and unverified roles,
- roles by Roblox group rank,
- a nickname template, such as `{display-name} (@{roblox-name})`.

These are applied when someone joins and after they verify. `/update` reapplies them.

## Game moderation

1. On **Dashboard > Roblox**, link a game by pasting an Open Cloud API key for it. ChaoBot checks the key can read that game's bans before saving it.
2. Add the **ChaoBot connector** script to the game for live kicks. It's offered as an `.rbxmx` (drag into Studio) and a `.luau` file, with your topic already filled in.
3. Use `/game ban`, `/game kick`, `/game unban` and `/game status`, or the `game` option on `/ban` and `/unban`.

Game bans use Roblox's Ban API, work while the player is offline, can be timed, and block alt accounts by default. Every action is written to the mod log.

When ChaoBot leaves your server, your saved API keys are deleted.

## Commands

### /game

Moderate players in your linked Roblox games.

Who can use it: **Moderators**

```
/game ban [roblox] [member] [game] [place] [duration] [reason] [allow_alts]
/game unban [roblox] [member] [game] [place] [reason]
/game kick [roblox] [member] [game] [reason]
/game status [roblox] [member] [game] [place]
/game history [roblox] [member] [game]
/game list
```

| Subcommand | What it does |
| --- | --- |
| `ban` | Ban a player from your Roblox game(s) using Roblox's Ban API. |
| `unban` | Lift a Roblox game ban. |
| `kick` | Kick a player from live servers (needs the ChaoBot connector script). |
| `status` | Is this player banned from your game(s)? |
| `history` | Roblox ban history for a player, including bans made in-game or in Studio. |
| `list` | Games linked to this server. |

### /update

Re-apply Roblox roles and nickname (yours, or a member's if you can manage roles).

Who can use it: **Everyone**

```
/update [member]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `member` | user | No | Member to update (needs Manage Roles) |

### /verify

Link your Roblox account and get this server's verified roles.

Who can use it: **Everyone**

```
/verify
```

### /whois

Look up a member's linked Roblox account, or who a Roblox account belongs to.

Who can use it: **Everyone**

```
/whois [member] [roblox]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `member` | user | No | Discord member |
| `roblox` | text | No | Roblox username, id or profile link |
