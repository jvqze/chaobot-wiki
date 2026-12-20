---
description: "Answer common questions the moment they're asked."
icon: reply
plugin: autoReplies
---

# Auto Replies

Pick the words or phrases to listen for and what ChaoBot says back. Good for download links, server IPs and anything else asked ten times a day.

Manage it at **chao.bot/dashboard > your server > Auto Replies**.

## Setting it up

1. Open **Dashboard > Auto Replies**, turn it on and add a reply.
2. Enter the trigger words or phrases, and whether they have to be the whole message, the start of it, or anywhere inside.
3. Choose how ChaoBot answers: a reply, an embed, a DM, or only a reaction on their message.
4. Use the **Try it** box to see which reply a message would set off, then save.

## Keeping it under control

- Limit a reply to certain channels or roles.
- Add a cooldown, or have it answer only some of the time.
- If a message matches more than one reply, the first one in the list is used.

Each server can have up to 50 auto replies.

## Commands

### /autoreply

Have ChaoBot answer when a word or phrase is said.

Who can use it: **Manage Server**

```
/autoreply add <trigger> <response> [match]
/autoreply list
/autoreply remove <trigger>
```

| Subcommand | What it does |
| --- | --- |
| `add` | Add an auto reply. |
| `list` | Show this server's auto replies. |
| `remove` | Remove an auto reply. |
