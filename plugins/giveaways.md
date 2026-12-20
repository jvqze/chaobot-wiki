---
description: "Run giveaways with a button to enter and a fair draw."
icon: gift
plugin: giveaways
---

# Giveaways

Start a giveaway with a prize, a length and a number of winners. Members press **Enter**, and ChaoBot draws when the time is up.

Manage it at **chao.bot/dashboard > your server > Giveaways**.

## Setting it up

1. Open **Dashboard > Giveaways**, turn it on and choose the **Giveaway Manager roles**. Anyone with Manage Server can always run giveaways.
2. Run `/giveaway start` with the prize, the length and the number of winners.
3. ChaoBot posts it, draws at the end, announces the winners and can DM them.

You can require a role or a minimum [level](leveling.md) to enter.

## While it's running, and after

- **Edit** the prize, the end time or the number of winners at any point.
- **End** it early, or **cancel** it without a draw.
- **Reroll** to draw again, or swap out one winner who didn't claim.

## Giveaway pages

Every giveaway has its own public page on chao.bot showing who entered and who won. You can hide the list of people who entered. Winners are announced with an image banner, on a background you can change.

## Limits

- Up to 25 giveaways running at once, with up to 25 winners each.
- A giveaway can last from 30 seconds to 60 days.

## Commands

### /giveaway

Run giveaways: members enter with a button and ChaoBot draws the winners.

Who can use it: **Manage Server**

```
/giveaway start <prize> <duration> [winners] [channel] [description] [required_role] [min_level] [ping] [background]
/giveaway edit <giveaway> [description] [ends_in] [add_time] [prize] [winners] [background]
/giveaway end <giveaway>
/giveaway reroll <giveaway> [replace]
/giveaway cancel <giveaway>
/giveaway list
```

| Subcommand | What it does |
| --- | --- |
| `start` | Start a giveaway. |
| `edit` | Change a running giveaway. Everyone who entered stays entered. |
| `end` | End a giveaway now and draw the winners. |
| `reroll` | Draw again for a giveaway that has ended. |
| `cancel` | Cancel a running giveaway without drawing anyone. |
| `list` | This server's running and recent giveaways. |
