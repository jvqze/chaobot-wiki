---
description: "A reason to come back every day."
icon: fire
plugin: streaks
---

# Streaks

Members keep a streak by showing up. It shows on their rank card, and a missed day ends it unless a streak saver covers it.

Manage it at **chao.bot/dashboard > your server > Streaks**.

## Setting it up

1. Open **Dashboard > Streaks** and turn it on.
2. Choose how members check in: sending a message once a day, or answering each [Question of the Day](qotd.md).
3. Set the timezone, so a day ends at your server's midnight.

## How it works

- The first message of the day counts, in any channel you haven't left out.
- When answers to the Question of the Day count instead, members answer in the question's thread, or in its channel if threads are off. A day without a new question doesn't break anything.
- With [Leveling](leveling.md) on, each check-in adds bonus text XP: 5 XP times the length of the streak, up to 50 XP, unless you change it.
- At 7, 14, 30, 50, 100, 200 and 365 days ChaoBot reacts to the message. It can post a short congratulation instead, or do nothing.

## Streak savers

Members earn a saver every 7 check-ins and can hold 2 (you can change both). One saver covers one missed day and is used by itself the next time they check in.

## Starting over

**Reset** on the dashboard page clears every streak, best streak and saver in the server. It can't be undone.

## Commands

### /streak

Daily streaks in this server.

Who can use it: **Everyone**

```
/streak show [user]
/streak top
```

| Subcommand | What it does |
| --- | --- |
| `show` | See your streak, or someone else's. |
| `top` | The longest streaks running right now. |
