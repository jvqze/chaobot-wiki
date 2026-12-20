---
description: "Count as high as you can together."
icon: hashtag
plugin: counting
---

# Counting

A channel where members send the next number in turn. One mistake and it can go all the way back to zero.

Manage it at **chao.bot/dashboard > your server > Counting**.

## Setting it up

1. Open **Dashboard > Counting**, turn it on and pick the channel.
2. Choose what happens on a mistake: the count resets to zero, or the wrong number is only removed.
3. Send `1` to start. You can add a comment after the number, like `42 nice`.

## Rules you can change

- Whether one person can count twice in a row.
- Whether messages that aren't numbers are removed.
- **Maths counts** (off unless you turn it on): sums count as their answer, so `7 x 11` is 77, `√49` is 7 and `66 % 10` is 6.
- A role for whoever broke the count.

## Saves

With saves on, the server earns one every so many correct counts (100 unless you change it). When someone breaks the count, a save is used up instead of going back to zero.

## Records

ChaoBot tracks the server's highest count and who has counted the most. It can celebrate milestones, like every 100th number, and a new record.

## Commands

### /counting

Check the counting channel, see top counters, or reset the count.

Who can use it: **Everyone**

```
/counting status
/counting leaderboard
/counting set <number>
/counting reset
```

| Subcommand | What it does |
| --- | --- |
| `status` | See the current number, next number, and server record. |
| `leaderboard` | See the top counters in this server. |
| `set` | Set the current count (Manage Server). |
| `reset` | Reset the current count back to 0 (Manage Server). |
