---
description: "Collect ideas, let members vote, and answer them."
icon: lightbulb
plugin: suggestions
---

# Suggestions

Members post ideas with `/suggest`. Each one gets vote buttons, staff decide on it, and the author is told the outcome.

Manage it at **chao.bot/dashboard > your server > Suggestions**.

## Setting it up

1. Open **Dashboard > Suggestions**, turn it on and choose the suggestions channel.
2. Pick the staff roles that can decide. Anyone with Manage Server always can.
3. Tell members to use `/suggest`.

## Voting

Each member has one vote. Voting the other way moves it, and pressing the same button again takes it back. Voting closes once a suggestion is approved, implemented or denied. You can switch off votes against.

## Deciding

Staff mark a suggestion as **under consideration**, **approved**, **implemented** or **denied**, with a reason, from Discord or the dashboard. The result can be posted in a separate decisions channel.

## Options

- Open a thread under each suggestion for discussion.
- Hide who made each suggestion, so ideas are judged on their merits.

## Commands

### /suggest

Suggest something for this server. Everyone can vote on it.

Who can use it: **Everyone**

```
/suggest <idea>
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `idea` | text | Yes | Your suggestion |

### /suggestion

Decide on members' suggestions.

Who can use it: **Manage Server**

```
/suggestion approve <number> [reason]
/suggestion deny <number> [reason]
/suggestion consider <number> [reason]
/suggestion implement <number> [reason]
/suggestion reopen <number>
/suggestion delete <number>
```

| Subcommand | What it does |
| --- | --- |
| `approve` | Approve a suggestion. |
| `deny` | Deny a suggestion. |
| `consider` | Mark a suggestion as under consideration. Voting stays open. |
| `implement` | Mark a suggestion as done. |
| `reopen` | Reopen a suggestion and clear its decision. |
| `delete` | Delete a suggestion and its post. |
