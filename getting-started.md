---
description: "Add ChaoBot to a server, open the dashboard and set up the essentials."
icon: rocket
---

# Getting Started

This takes about five minutes. You need **Manage Server** (or Administrator) in the server you're adding ChaoBot to.

## 1. Add ChaoBot

1. Go to [chao.bot](https://chao.bot) and press **Add to Discord**.
2. Pick your server and keep the requested permissions ticked. ChaoBot asks for what its plugins need; removing permissions now usually means a plugin quietly can't do its job later.
3. In **Server Settings > Roles**, drag the **ChaoBot** role above the roles it should manage. Discord won't let a bot change, mute or ban anyone whose highest role is above its own.

## 2. Open the dashboard

1. Go to [chao.bot/dashboard](https://chao.bot/dashboard) and sign in with Discord.
2. Pick your server. Servers where you have Manage Server, or a dashboard manager role, are listed.
3. The **Overview** page shows every plugin. Turn on the ones you want; each has its own settings page.

## 3. Recommended first steps

| Step | Where | Why |
| --- | --- | --- |
| Run `/setup` | Discord | Turns on [Chaos Shield](plugins/chaos-shield.md): anti-nuke, quarantine role, private log channels. |
| Pick staff roles | Dashboard > Moderation | Decides who can use moderation commands. See [Dashboard and permissions](dashboard.md). |
| Choose log channels | Dashboard > Audit Logs | So you can see what changed and who did it. |
| Add a trap channel | Dashboard > Chaos Trap | Catches spam bots that post in every channel. |
| Post a ticket panel | Dashboard > Tickets | Gives members a private way to reach staff. |

## 4. Try a command

Type `/` in any channel and pick a ChaoBot command, for example `/serverinfo` or `/help`. If your server has the text prefix on, `cb!help` works too.

## Something not working?

Check the [FAQ](faq.md) first. Most problems are role order or a missing channel permission. If you're still stuck, ask in the [support server](https://discord.gg/SJ9VPYEWCv).
