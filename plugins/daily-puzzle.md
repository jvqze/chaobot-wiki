---
description: "One code to crack a day, the same for everyone."
icon: puzzle-piece
plugin: puzzle
---

# Daily Puzzle

Chaos Code is a new puzzle every day: find the hidden code of five symbols in six tries. Everyone gets the same code, in Discord and on [chao.bot/puzzle](https://chao.bot/puzzle).

Manage it at **chao.bot/dashboard > your server > Daily Puzzle**.

## How to play

Run `/puzzle`, or press **Play** on the daily post. Your board is private. Pick five symbols and press **Guess**; a symbol can appear more than once. Then each one is marked:

| Mark | What it means |
| --- | --- |
| 🟩 | Right symbol, right place |
| 🟨 | In the code, but somewhere else |
| ⬛ | Not in the code |

A new code starts at midnight UTC. **Share result** posts only the coloured squares, so it gives nothing away.

You can switch between Discord and the website at any time: it's the same board. Results from the website count for the server where you last used `/puzzle`.

## Setting it up

1. Open **Dashboard > Daily Puzzle** and turn it on. That's enough for `/puzzle`.
2. Optional: pick a channel for the daily post. It announces each new puzzle with a Play button and how yesterday went.
3. Optional: turn on **Show this server on chao.bot/puzzle** to join the public ranking.

## Server ranking

A solved puzzle is worth 6 points on the first try, down to 1 on the last. Each day a server's ten best players count, so a small server can beat a big one. The public ranking shows the server's name, icon and score. Members' names are never shown there.

## Commands

### /puzzle

Play today's Chaos Code: everyone gets the same code to crack.

Who can use it: **Everyone**

```
/puzzle [view]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `view` | text | No | Play (the default), your stats, or how this server is doing today Choices: `Play`, `My stats`, `This server today`. |
