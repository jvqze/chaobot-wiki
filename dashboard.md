---
description: "Who can manage ChaoBot, how staff levels work, and the cb! text prefix."
icon: sliders
---

# Dashboard and Permissions

## Who can open the dashboard

You can manage a server at [chao.bot/dashboard](https://chao.bot/dashboard) if you are:

- the server owner,
- a member with **Administrator** or **Manage Server**, or
- a member with one of the server's **dashboard manager roles** (set on the Overview page). This lets trusted staff manage ChaoBot without giving them Manage Server in Discord.

## Staff levels for commands

Moderation commands check a staff level, not just Discord permissions.

| Level | Who | Can use |
| --- | --- | --- |
| Moderator | Moderator roles chosen on **Dashboard > Moderation** | `/warn`, `/mute`, `/timeout`, `/kick`, `/ban`, `/purge`, `/slowmode`, warnings and history |
| Admin | Admin roles chosen on the same page, or Administrator | Everything above, plus `/unban` and clearing warnings |

If no staff roles are set yet, ChaoBot falls back to Discord's own permissions so it works straight after you invite it: Moderate Members, Kick Members, Ban Members or Manage Messages count as moderator, and Manage Server counts as admin. Administrators always pass.

## Command settings

On the dashboard's **Commands** page (under Overview in the sidebar) you can:

- turn any command off for the server,
- limit a command to certain roles or channels,
- turn the text prefix on or off and change it.

## The text prefix

Every slash command also works as a text command. The default prefix is `cb!`:

```
cb!warn @someone spamming in general
cb!rank
cb!qotd add What's your favourite game?
```

The prefix can be one to five characters with no spaces. Slash commands keep working whatever you choose.

## Turning plugins off

A plugin that's off ignores its events and its commands reply with a short note and a link to the dashboard page where it can be turned back on.
