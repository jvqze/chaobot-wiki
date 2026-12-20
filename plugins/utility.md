---
description: "Polls, reminders, AFK, user and server info."
icon: toolbox
plugin: utility
---

# Utility

Everyday commands that are always available, plus polls.

## Commands

### /poll

Create polls.

Who can use it: **Moderators**

```
/poll create <message> [duration] [multiselect] [channel]
```

| Subcommand | What it does |
| --- | --- |
| `create` | Create a poll. A popup will ask for the choices. |

### /afk

Mark yourself as away. Cleared automatically the next time you send a message.

Who can use it: **Everyone**

```
/afk [reason]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `reason` | text | No | Optional note shown to people who mention you |

### /avatar

Show someone's avatar (and banner) at full size.

Who can use it: **Everyone**

```
/avatar [user] [server]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `user` | user | No | Member (defaults to you) |
| `server` | boolean | No | Prefer their server-specific avatar if they have one (default: yes) |

### /help

What ChaoBot can do, and how to use each command.

Who can use it: **Everyone** (also works in DMs)

```
/help [command]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `command` | text | No | A specific command to explain |

### /remind

Personal reminders, delivered here or by DM.

Who can use it: **Everyone**

```
/remind set <in> <about> [dm]
/remind list
/remind cancel <id>
```

| Subcommand | What it does |
| --- | --- |
| `set` | Remind you about something after a delay. |
| `list` | Your pending reminders. |
| `cancel` | Cancel a reminder. |

### /serverinfo

An overview of this server and which ChaoBot plugins are on.

Who can use it: **Everyone**

```
/serverinfo
```

### /userinfo

Account and membership details for a member.

Who can use it: **Everyone**

```
/userinfo [user]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `user` | user | No | Member (defaults to you) |
