---
description: "A disguised channel that removes spam bots on sight."
icon: bug
plugin: chaosTrap
---

# Chaos Trap

Anyone who posts in the trap is softbanned, banned, kicked or timed out. The trap wears a believable name that changes on a schedule, so spam tools can't learn to avoid it.

Manage it at **chao.bot/dashboard > your server > Chaos Trap**.

## How it works

Spam bots post the same message in every channel they can see. A trap channel is a channel no real member has a reason to post in, so anyone who does is almost certainly a bot.

## Setting it up

1. Open **Dashboard > Chaos Trap**.
2. Create a trap channel (it's placed next to your chat channels) or pick an existing one. You can have up to 5.
3. Choose the action:

| Action | What happens |
| --- | --- |
| Softban (default) | Kicks the account and deletes its recent messages. |
| Ban | Bans the account. |
| Kick | Kicks the account. |
| Timeout | Times the account out. |
| Delete and log | Only deletes and logs. Useful for testing. |

## Disguise

- The channel name can change on a schedule, from hourly to weekly.
- Names can be believable names your server doesn't use, your own list, random letters, or no disguise. A matching emoji and separator follow your server's channel style.
- Optionally recreate the channel on each rename, so tools that remember channel IDs lose track. Anything in the trap is lost each time.

## Keeping real members safe

- A pinned warning tells people not to post there.
- Owners, admins, moderators and exempt roles are never caught. **Test with an alt account.**
- A caught member gets a DM before removal, with an optional one-time rejoin link.
- The log shows the message, account age and roles, plus a running count.

## Permissions

ChaoBot needs Ban Members, Manage Channels and Manage Messages (plus Timeout Members for timeouts), and its role must be above the roles of the members it catches.

## Commands

This plugin has no slash commands; everything is set up on the dashboard.
