---
description: "Private support channels or threads at the press of a button."
icon: ticket
plugin: tickets
---

# Tickets

Post a panel; each press opens a private channel or thread for the member and your support roles. Claim, close, and keep a transcript.

Manage it at **chao.bot/dashboard > your server > Tickets**.

## Setting it up

1. Open **Dashboard > Tickets**.
2. Choose what each ticket is: a **private channel** or a **private thread**.
3. Pick your support roles, and the category (channels) or the channel (threads) where tickets open.
4. Design the panel and post it in a channel.

## Channels or threads

Each panel picks one:

| | Private channel | Private thread |
| --- | --- | --- |
| Where it opens | A new channel in a category you choose. | A private thread in the panel's channel, or another text channel you choose. |
| Who can see it | The member, your support roles, and admins. | The member, your support roles, and anyone with **Manage Threads**. |
| When it closes | The channel is deleted. | The thread is renamed "[Closed] ...", the member is removed, and it's archived and locked. |
| Good for | Servers that want tickets kept apart in their own category. | Servers that don't want channels piling up. |

For thread tickets, ChaoBot adds the people in your support roles to each thread (up to 25). Members need to see the thread's channel and have **Send Messages in Threads** there to open a ticket.

## Transcripts

When a ticket closes, ChaoBot saves a transcript that looks like the Discord channel: messages, embeds, buttons, images, files, replies and reactions. Staff can open it from the dashboard or the link in the log, at `chao.bot/transcripts/...`.

- Click a name or avatar to see that person's profile: when they joined Discord and the server, their ID, how many messages they sent in the ticket, their badges and their roles.
- **Export HTML** downloads the transcript as a single file that opens in any browser.
- All times are in UTC.

## Permissions ChaoBot needs

### Channel tickets

Channel tickets only need two permissions on ChaoBot's role, and in the ticket category:

- **View Channels**, to hide each ticket from everyone except the member and your support roles.
- **Manage Channels**, to create ticket channels and delete them when they close.

Everything else is optional. Without one of these permissions, tickets still open and close, and ChaoBot says what was skipped:

| Permission | What it's for |
| --- | --- |
| Send Messages, Embed Links | The welcome message and Close button in new tickets. Without them, close tickets with `/ticket close`. |
| Pin Messages | Pinning the welcome message. |
| Read Message History | Saving the conversation in the transcript. |
| Attach Files, Embed Links | Letting members share files and links in their ticket. ChaoBot can only share permissions it has. |
| Manage Messages | Letting support roles delete messages in tickets. |
| Mention @everyone, @here and All Roles | Pinging support roles that aren't mentionable. |
| Manage Roles | `/ticket add` and `/ticket remove`. |

### Thread tickets

Thread tickets need three permissions in the channel the threads open in:

- **View Channels**
- **Create Private Threads**
- **Send Messages in Threads**, to add people to the thread and post in it.

Optional:

| Permission | What it's for |
| --- | --- |
| Manage Threads | Locking the thread when it closes. Without it, the thread is archived but not locked, so someone still in it can reopen it by sending a message. |
| Embed Links, Pin Messages, Read Message History, Mention All Roles | The same as for channel tickets. |

`/ticket add` and `/ticket remove` in a thread ticket don't need Manage Roles: they add or remove people from the thread.

When something is missing, the reply names the permission. The dashboard's activity log and setup check show it too.

## Commands

### /ticket

Manage the ticket you're in.

Who can use it: **Everyone**

```
/ticket close [reason]
/ticket claim
/ticket add <user>
/ticket remove <user>
/ticket rename <name>
```

| Subcommand | What it does |
| --- | --- |
| `close` | Close this ticket and save a transcript. |
| `claim` | Mark yourself as handling this ticket. |
| `add` | Let another member see this ticket. |
| `remove` | Remove a member from this ticket. |
| `rename` | Rename this ticket. |
