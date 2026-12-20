---
description: "cb! commands, timers, spam filters and stream tools for your Twitch or YouTube chat, managed on chao.bot."
icon: video
---

# Stream bot

ChaoBot can look after your Twitch or YouTube live chat as well as your Discord server: answer `cb!` commands, post timed messages while you're live, remove spam, and change your title. On Twitch it can also change your category, make clips, run ads and add stream markers. YouTube works a little differently: see [How YouTube is different](#how-youtube-is-different).

Manage it at **chao.bot/dashboard/stream**.

## Connecting your channel

### Twitch

1. Open **chao.bot/dashboard/stream** and press **Connect Twitch channel**.
2. Sign in to Twitch **as your channel's account** and accept. This proves the channel is yours and lets ChaoBot's account chat there.
3. ChaoBot makes its account a moderator of your channel by itself. If that didn't work, type `/mod chaobot` (ChaoBot's Twitch name is shown on the page) in your chat.

### What ChaoBot asks Twitch for

| Twitch permission | What ChaoBot uses it for |
| --- | --- |
| Join your chat as a bot | Answering commands, timers and filters, with Twitch's Chat Bot badge. |
| Add or remove moderators | Making its own account a moderator. It never changes anyone else. |
| Manage your broadcast | `cb!title`, `cb!game`, `cb!marker` and the title and category on the dashboard. |
| Run commercials | `cb!ad`, which is off until you turn it on. |
| Create clips | `cb!clip`. |
| Read your subscribers | `$(subcount)`. Only the total, never who. |

ChaoBot keeps this sign-in, encrypted, so the tools keep working. If it stops working (you changed your Twitch password, for example), the dashboard asks you to reconnect.

ChaoBot needs to be a moderator to delete messages, time people out, ban, and see who follows you. Without it, commands and timers still work.

### YouTube

1. Open **chao.bot/dashboard/stream** and press **Connect YouTube channel**.
2. Sign in to Google, pick **your channel**, and accept.
3. The first time ChaoBot sees you live, it makes its own YouTube channel a moderator of your chat. If that didn't work, the dashboard says so: in YouTube Studio, open **Settings > Community > Moderators** and add ChaoBot's channel (its name is shown on the page).

ChaoBot uses your Google sign-in to see your channel's name, handle and picture, find your live stream (even an unlisted one), make its channel a moderator, change your title, and read your subscriber count. Google shows this as one broad YouTube permission, because it doesn't offer a smaller one for live chat; ChaoBot does nothing else with it. It keeps the sign-in encrypted.

Signing in again as the same channel from another Discord account moves the channel to that account. Its settings stay.

## Commands

Commands start with the prefix, `cb!` unless you change it. Each command has:

- A **name** and up to 5 **aliases** (`cb!socials` and `cb!links` can answer the same way).
- A **response** of up to 500 characters, with variables. YouTube cuts messages at 200 characters.
- **Who can use it**: everyone, subscribers (members on YouTube), VIPs (Twitch only), moderators or only you. Each level includes the ones above it.
- A **cooldown** in seconds. Moderators and the broadcaster skip it.

Moderators can manage commands from chat:

| Chat command | What it does |
| --- | --- |
| `cb!addcom lurk Thanks for lurking, $(user)!` | Adds a command. |
| `cb!editcom lurk New response` | Changes a command's response. |
| `cb!delcom lurk` | Deletes a command. |
| `cb!permit someone` | Lets them post one link in the next 60 seconds (you can change the time). |

### Variables

| Variable | Becomes |
| --- | --- |
| `$(user)` | The person who used the command. |
| `$(touser)` | The first word after the command (without `@`), or the user. |
| `$(query)` | Everything after the command. |
| `$(1)` … `$(9)` | One word after the command. |
| `$(count)` | How many times the command has been used (adds one each time). |
| `$(channel)` | Your channel's name. |
| `$(uptime)` | How long you've been live. |
| `$(followage)` | How long the user has followed you. Twitch only. |
| `$(game)`, `$(title)` | Your current category (Twitch only) and stream title. |
| `$(subcount)` | How many subscribers you have. |
| `$(amount)` | In a YouTube thank-you message: the Super Chat amount, or how many memberships were gifted. |
| `$(random 1-100)` | A random number in that range. |
| `$(discord)` | Your Discord invite. |

### Built-in commands

Each can be turned off on the dashboard. A custom command can't use these names. On YouTube, `cb!followage`, `cb!game`, `cb!clip`, `cb!ad` and `cb!marker` don't exist and get no answer.

| Command | Who | What it does |
| --- | --- | --- |
| `cb!commands` | Everyone | Lists the custom commands that person can use. |
| `cb!uptime` | Everyone | How long you've been live. |
| `cb!followage [user]` | Everyone | How long someone has followed you. |
| `cb!discord` | Everyone | Your Discord invite, if you've added one. |
| `cb!title [new title]` | Everyone reads, moderators change | Shows or changes the stream title. On YouTube, only while you're live. |
| `cb!game [category]` | Everyone reads, moderators change | Shows or changes the category. |
| `cb!clip` | Everyone | Makes a clip and posts the link. Once every 30 seconds for the whole chat. Live only. |
| `cb!addcom`, `cb!editcom`, `cb!delcom` | Moderators | Manage commands from chat. |
| `cb!permit` | Moderators | Allow one link. |
| `cb!ad [30-180]` | Moderators | Runs an ad (30 seconds unless you say). Off until you turn it on. Live only. |
| `cb!marker [note]` | Moderators | Adds a stream marker so you can find the moment later. Live only. |

## Timers

A timer posts a message every few minutes (5 to 240) **only while you're live**, and only once chat has had a set number of messages since its last post, so ChaoBot never talks to an empty chat. At most one timer posts at a time.

## Spam filters

| Filter | Catches |
| --- | --- |
| Links | Links to sites that aren't on your allow list. `cb!permit` lets one through. |
| Caps | Messages that are mostly capital letters (emotes don't count). |
| Symbols | Messages that are mostly symbols. |
| Repetition | The same letter or word over and over, or the same message three times in a row. |
| Banned words | Words or phrases you list. `*` matches the rest of a word: `heck*` catches "hecking". |
| Emote spam | Too many emotes in one message. |
| Message length | Messages longer than the limit. |

Each filter can delete the message, time the person out or ban them, and can post a short warning in chat. Pick who is exempt (subscribers and up, VIPs and up, or moderators only). Moderators and the broadcaster are never filtered.

On YouTube, filters start set to delete, and a filter set to time out deletes someone's first message and only times them out if they do it again within 10 minutes. Timeouts there last at most 24 hours. YouTube Studio's own **blocked words** (Settings > Community) work alongside ChaoBot, so use them for words you always want gone and keep ChaoBot's filters for the rest.

## Stream managers

Add people you trust by their Twitch username, or their YouTube @handle, under **Managers** on your channel's page. They can change commands, timers, filters, built-ins, and your title and category. They can't add managers, see or change your Discord server, or disconnect the channel.

To open your channel, a manager signs in to chao.bot with Discord as usual and presses **Confirm Twitch account** (or **Confirm YouTube channel**) on the stream bot page once. That only tells ChaoBot which account is theirs: it keeps no permissions on their account, and it's never shown in chat or logs. Anyone else who tries to open your channel is told they're not allowed.

## How YouTube is different

### How ChaoBot finds your stream

ChaoBot checks connected channels every couple of minutes, so it starts answering within a few minutes of you going live. Unlisted streams are found by asking with your sign-in, about every 20 minutes. To start sooner, press **Check now** on your channel's page.

### Quiet mode

On a very busy day ChaoBot may go quiet in a YouTube chat for the rest of the day: commands, timers, warnings and thank-yous wait, and filters only delete messages. Now and then it may pause in a chat completely. Either way your channel's page says so, and everything is back to normal at midnight Pacific time.

### Super Chats and memberships

Super Chats, Super Stickers, new members, membership milestones and gifted memberships are posted to your Discord log. Under **Thank-you messages** you can also have ChaoBot thank people in chat (off unless you turn it on).

## Your Discord server

Link the channel to one of your Discord servers (ChaoBot needs to be in it) to post a log to a channel you pick: every filter action, chat command change, permit, title or category change from chat, and ad, plus Super Chats and memberships on YouTube. People are shown by their Twitch or YouTube name.

The server's own dashboard shows which stream channels log there, but its managers can't edit them unless you add them as stream managers.

## Disconnecting

Press **Disconnect channel** at the bottom of the channel's page. ChaoBot stops reading your chat, forgets the channel's settings and hands its sign-in back.

- **Twitch:** it stays a moderator until you type `/unmod chaobot`. You can also remove its access from Twitch under **Settings > Connections**, which turns the stream bot off for your channel until you connect again.
- **YouTube:** it stays a moderator until you remove it in YouTube Studio under **Settings > Community > Moderators**. You can also remove its access from your Google account under **Security > Third-party apps**.
