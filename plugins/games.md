---
description: "Chess, checkers, Connect Four, minesweeper and tic-tac-toe."
icon: chess-knight
plugin: games
---

# Games

Play against a friend, the computer, or someone with about your rating from any server. Games work in Discord and on [chao.bot/play](https://chao.bot/play), and you can switch between the two in the middle of a match.

Manage it at **chao.bot/dashboard > your server > Games**.

## Setting it up

1. Open **Dashboard > Games** and turn it on.
2. Optional: switch off games you don't want.
3. Optional: keep `/play` to one channel on the dashboard's **Commands** page.

ChaoBot needs View Channel, Send Messages, Embed Links and Attach Files where people play.

## Starting a game

Run `/play` and pick a game. Then choose:

| Choice | What happens |
| --- | --- |
| **Find a match** | ChaoBot looks for someone with about your rating, in any server or on the website. You're pinged when it finds one. |
| **Challenge anyone here** | Posts a challenge that the first person to press **Play** gets. |
| **Computer** | Easy, medium or hard. Minesweeper has solo boards instead. |

To challenge one person, use `/play` with `opponent:`. Add `pace: Relaxed` for a day per move instead of a clock.

## The games

| Game | Ranked | Clock |
| --- | --- | --- |
| Chess | Yes | 10 minutes each, plus 5 seconds a move |
| Checkers | Yes | 5 minutes each, plus 5 seconds a move |
| Connect Four | Yes | 3 minutes each, plus 4 seconds a move |
| Minesweeper race | Yes | 10 minutes at most |
| Tic-Tac-Toe | No | 1 minute each, plus 3 seconds a move |

New to one of them? `/games learn` has a short tutorial for each, and the same ones are on the website with boards to try things on.

### The minesweeper race

Both players get the same board, and the first to clear it wins. Hitting a mine freezes you for 10 seconds, and the third mine loses the race. Every race board can be solved without guessing.

In Discord, press **Open my board** to get your own private board. The buttons cover the outlined part of it: the arrows move that part, and **Flag** switches between digging and flagging. It's quicker on the website, where you see everything at once.

## Ratings

- Everyone starts at 1200. Beating a stronger player earns more than beating a weaker one.
- The same two people can change each other's rating three times a day per game. After that they can keep playing, just not for points.
- Games against the computer never count, and neither does a game that someone gives up in the first moves.
- `/games top` shows the best players in your server or everywhere. `/games stats` shows your own.

{% hint style="info" %}
Rankings are public. Use `/games visibility` to take your name off them. The people you play against still see your Discord name and picture.
{% endhint %}

## Commands

### /games

Learn the games, and see ratings and rankings.

Who can use it: **Everyone**

```
/games learn <game>
/games stats [user]
/games top <game> [where]
/games visibility <name>
```

| Subcommand | What it does |
| --- | --- |
| `learn` | A short tutorial, step by step. |
| `stats` | Your ratings, or someone else's. |
| `top` | The best players of a game. |
| `visibility` | Show or hide your name on the public rankings. |

### /play

Play chess, checkers, Connect Four, minesweeper or tic-tac-toe.

Who can use it: **Everyone**

```
/play <game> [opponent] [pace]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `game` | text | Yes | What to play Choices: `Chess`, `Checkers`, `Connect Four`, `Minesweeper`, `Tic-Tac-Toe`. |
| `opponent` | user | No | Challenge someone. Leave empty to find a match, play the computer, or ask the channel |
| `pace` | text | No | How fast a challenge is played (Live unless you change it) Choices: `Live: a clock for each player`, `Relaxed: a day for every move`. |
