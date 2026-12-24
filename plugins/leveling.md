---
description: "Reward activity in chat and voice."
icon: chart-line
plugin: leveling
---

# Leveling

Text and voice XP with rank cards and leaderboards, level-up announcements, ignored channels, and role rewards.

Manage it at **chao.bot/dashboard > your server > Leveling**.

## Setting it up

1. Open **Dashboard > Leveling** and turn it on.
2. Choose where level-up messages go (a specific channel, the channel they were chatting in, a DM, or nowhere).
3. Add role rewards for levels, and any channels that shouldn't give XP.

Server owners, Administrators, members with Manage Server and your dashboard manager roles can manage leveling, on the dashboard or with `/levels`.

## Resetting XP

Reset one member with `/levels reset user:`. To reset everyone, pick **Text** or **Voice** on the dashboard's Leaderboard card and press **Reset text XP** (or voice). Tick the box to clear both. In Discord, run `/levels reset` without a member and confirm. Resetting one track keeps the other, and level roles members already have stay.

## Public leaderboard page

Your server can have its own page on chao.bot with everyone's ranks, levels, streaks and your role rewards. Turn on **Public leaderboard page** on the dashboard's Leveling page and pick an address, like `chao.bot/leaderboard/your-server`. `/rank` and `/leaderboard` then link to it.

It's off until you turn it on, because anyone with the link can see members' names and pictures. A member who doesn't want that can run `/visibility` and pick **Hide**: they keep their rank and show up as "Hidden member".

## Importing XP from old messages

If leveling was turned on after your server got going, ChaoBot can work out text XP from the messages already sent. Press **Start import** on the dashboard's Leveling page, or run `/levels import` (add `user:` for one member).

- ChaoBot reads every channel and thread it can see, 100 messages at a time, so a big server can take a while. You can leave the page; it keeps going. Run `/levels import` again to see how far it's got, or stop it from the dashboard or with `/levels import stop:True`.
- Each member gets the XP their messages would have earned with your current settings: the middle of the XP range per message, the cooldown, ignored channels and roles, and their role boosts.
- Nobody's XP goes down. Members only gain what their history earns above what they have now, so nothing is counted twice. For an exact rebuild, reset text XP first, then import.
- Bots, webhooks, system messages and members who have left don't count. Level roles are handed out; no level-up messages are posted.
- Channels ChaoBot can't read are skipped. It needs View Channel and Read Message History there, and Manage Threads to read archived private threads.
- After an import finishes, the next one can start an hour later. Up to 5,000,000 messages are read per import.

## Commands

### /leaderboard

Top members by text or voice level.

Who can use it: **Everyone**

```
/leaderboard <type> [page]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `type` | text | Yes | Which leaderboard Choices: `Text`, `Voice`. |
| `page` | integer | No | Page number (10 per page) |

### /levels

Manage leveling: set or give XP, reset it, and import it from old messages.

Who can use it: **Manage Server**

```
/levels set <user> <type> <level>
/levels give <user> <type> <xp>
/levels reset [user] [type]
/levels import [user] [stop]
/levels channel [channel]
/levels ignore <channel>
/levels info
```

| Subcommand | What it does |
| --- | --- |
| `set` | Set a member's level on one track (XP resets to 0). |
| `give` | Give a member XP on one track. |
| `reset` | Reset a member's progress, or everyone's when no member is picked. |
| `import` | Work out text XP from old messages. Run it again to see how far it has got. |
| `channel` | Where level-ups are announced. Leave empty to clear. |
| `ignore` | Toggle whether a channel gives XP. |
| `info` | Show the current leveling settings. |

### /rank

See your text and voice levels.

Who can use it: **Everyone**

```
/rank [user]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `user` | user | No | Whose rank to show (defaults to you) |

### /visibility

Show or hide your name on this server's public leaderboard page.

Who can use it: **Everyone**

```
/visibility <name>
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `name` | text | Yes | Whether people on the website can see who you are Choices: `Show`, `Hide`. |
