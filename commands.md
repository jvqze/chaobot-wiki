---
description: "Every ChaoBot slash command, who can use it and what it takes."
icon: terminal
generated: "Made by npm run wiki:pages in the ChaoBot repo. Edits here are replaced the next time it runs."
---

# Command Reference

ChaoBot has **51 slash commands**. Type `/` in Discord to see them, or use the text prefix (`cb!` by default) where your server has it turned on: `cb!warn @user spamming` runs `/warn`.

`<option>` is required and `[option]` is optional. Server admins can rename the prefix, turn commands off, or limit them to certain roles and channels on the dashboard's **Commands** page.

## At a glance

| Command | Category | Who | Description |
| --- | --- | --- | --- |
| [`/ban`](#ban) | Moderation | Moderators | Ban a user from the server and, optionally, from your Roblox game(s). |
| [`/history`](#history) | Moderation | Moderators | A member's moderation history in this server. |
| [`/kick`](#kick) | Moderation | Moderators | Kick a member from the server. |
| [`/modlogs`](#modlogs) | Moderation | Moderators | Browse this server's moderation log, or look up one case. |
| [`/mute`](#mute) | Moderation | Moderators | Mute a member (Discord timeout). |
| [`/note`](#note) | Moderation | Moderators | Private staff notes about a member. Only staff see them. |
| [`/purge`](#purge) | Moderation | Moderators | Bulk-delete recent messages in this channel. |
| [`/slowmode`](#slowmode) | Moderation | Moderators | Set or clear slowmode for this channel. |
| [`/timeout`](#timeout) | Moderation | Moderators | Time a member out (Discord timeout). |
| [`/unban`](#unban) | Moderation | Admins | Lift a ban — on Discord and, optionally, in your Roblox game(s). |
| [`/unmute`](#unmute) | Moderation | Moderators | Remove a member's timeout. |
| [`/warn`](#warn) | Moderation | Moderators | Warn a member. |
| [`/warnings`](#warnings) | Moderation | Moderators | View or clear a member's warnings. |
| [`/lockdown`](#lockdown) | Chaos Shield & Vault | Manage Server | Stop everyone from talking in every public channel during a raid. |
| [`/quarantine`](#quarantine) | Chaos Shield & Vault | Admins | Chaos Shield quarantine: take away every role and hide all channels. |
| [`/setup`](#setup) | Chaos Shield & Vault | Manage Server | Set up Chaos Shield: anti-nuke, quarantine role and log channels. |
| [`/trust`](#trust) | Chaos Shield & Vault | Admins | Members and roles Chaos Shield never counts or stops. |
| [`/vault`](#vault) | Chaos Shield & Vault | Manage Server | Chaos Vault: back up this server's roles and channels, and put them back. |
| [`/game`](#game) | Roblox | Moderators | Moderate players in your linked Roblox games. |
| [`/update`](#update) | Roblox | Everyone | Re-apply Roblox roles and nickname (yours, or a member's if you can manage roles). |
| [`/verify`](#verify) | Roblox | Everyone | Link your Roblox account and get this server's verified roles. |
| [`/whois`](#whois) | Roblox | Everyone | Look up a member's linked Roblox account, or who a Roblox account belongs to. |
| [`/ticket`](#ticket) | Tickets | Everyone | Manage the ticket you're in. |
| [`/leaderboard`](#leaderboard) | Leveling | Everyone | Top members by text or voice level. |
| [`/levels`](#levels) | Leveling | Manage Server | Manage leveling: set or give XP, reset it, and import it from old messages. |
| [`/rank`](#rank) | Leveling | Everyone | See your text and voice levels. |
| [`/visibility`](#visibility) | Leveling | Everyone | Show or hide your name on this server's public leaderboard page. |
| [`/invites`](#invites) | Invite Tracker | Everyone | See how many people someone has invited. |
| [`/birthday`](#birthday) | Birthdays | Everyone | Save your birthday once — every server with ChaoBot can celebrate it. |
| [`/qotd`](#qotd) | Question of the Day | Manage Server | Question of the Day: queue questions for ChaoBot to post, one a day. |
| [`/streak`](#streak) | Streaks | Everyone | Daily streaks in this server. |
| [`/puzzle`](#puzzle) | Daily Puzzle | Everyone | Play today's Chaos Code: everyone gets the same code to crack. |
| [`/games`](#games) | Games | Everyone | Learn the games, and see ratings and rankings. |
| [`/play`](#play) | Games | Everyone | Play chess, checkers, Connect Four, minesweeper or tic-tac-toe. |
| [`/mafia`](#mafia) | Mafia | Everyone | A party game: find the Mafia among you before they get everyone. |
| [`/poll`](#poll) | Polls | Moderators | Create polls. |
| [`/giveaway`](#giveaway) | Giveaways | Manage Server | Run giveaways: members enter with a button and ChaoBot draws the winners. |
| [`/suggest`](#suggest) | Suggestions | Everyone | Suggest something for this server. Everyone can vote on it. |
| [`/suggestion`](#suggestion) | Suggestions | Manage Server | Decide on members' suggestions. |
| [`/apply`](#apply) | Applications | Everyone | Apply for something in this server, like a staff role. |
| [`/solved`](#solved) | Threads & Forums | Everyone | Mark this forum post as solved. |
| [`/thread`](#thread) | Threads & Forums | Everyone | Tidy up a thread you started. |
| [`/voice`](#voice) | Temp Voice | Everyone | Manage your temporary voice channel. |
| [`/afk`](#afk) | Utility | Everyone | Mark yourself as away. Cleared automatically the next time you send a message. |
| [`/autoreply`](#autoreply) | Utility | Manage Server | Have ChaoBot answer when a word or phrase is said. |
| [`/avatar`](#avatar) | Utility | Everyone | Show someone's avatar (and banner) at full size. |
| [`/counting`](#counting) | Utility | Everyone | Check the counting channel, see top counters, or reset the count. |
| [`/help`](#help) | Utility | Everyone | What ChaoBot can do, and how to use each command. |
| [`/remind`](#remind) | Utility | Everyone | Personal reminders, delivered here or by DM. |
| [`/serverinfo`](#serverinfo) | Utility | Everyone | An overview of this server and which ChaoBot plugins are on. |
| [`/userinfo`](#userinfo) | Utility | Everyone | Account and membership details for a member. |

## Moderation

### /ban

Ban a user from the server and, optionally, from your Roblox game(s).

Who can use it: **Moderators**

```
/ban [user] [reason] [duration] [delete_days] [game] [roblox] [game_duration] [game_only] [allow_alts]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `user` | user | No | User to ban (member or ID) |
| `reason` | text | No | Reason for the ban |
| `duration` | text | No | Lift the Discord ban after this long, e.g. 12h or 7d (empty = permanent) |
| `delete_days` | integer | No | Days of their recent messages to delete (0-7) |
| `game` | text | No | Also ban them from a linked Roblox game (or all of them) |
| `roblox` | text | No | Roblox username or id (defaults to the user's linked account) |
| `game_duration` | text | No | How long the game ban lasts, e.g. 7d or 12h (empty = permanent) |
| `game_only` | boolean | No | Only ban from Roblox — leave their Discord membership alone |
| `allow_alts` | boolean | No | Let their alt accounts keep playing (default: blocked) |

### /history

A member's moderation history in this server.

Who can use it: **Moderators**

```
/history <user> [type] [page]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `user` | user | Yes | Member |
| `type` | text | No | Only show one kind of action Choices: `warn`, `timeout`, `mute`, `kick`, `ban`, `unban`, `automod`. |
| `page` | integer | No | Page number (10 per page) |

### /kick

Kick a member from the server.

Who can use it: **Moderators**

```
/kick <user> [reason]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `user` | user | Yes | Member to kick |
| `reason` | text | No | Reason for the kick |

### /modlogs

Browse this server's moderation log, or look up one case.

Who can use it: **Moderators**

```
/modlogs view [case] [type] [user] [page]
/modlogs reason <case> <reason>
```

| Subcommand | What it does |
| --- | --- |
| `view` | Recent cases, or a single case by number. |
| `reason` | Update the reason on a case. |

### /mute

Mute a member (Discord timeout).

Who can use it: **Moderators**

```
/mute <user> <duration> [reason]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `user` | user | Yes | Member to mute |
| `duration` | text | Yes | e.g. 10m, 2h, 1d (max 28 days) |
| `reason` | text | No | Reason for the mute |

### /note

Private staff notes about a member. Only staff see them.

Who can use it: **Moderators**

```
/note add <user> <text>
/note list <user>
/note remove <id>
```

| Subcommand | What it does |
| --- | --- |
| `add` | Add a note about a member. |
| `list` | Read the notes about a member. |
| `remove` | Remove a note. |

### /purge

Bulk-delete recent messages in this channel.

Who can use it: **Moderators**

```
/purge <amount> [user] [contains]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `amount` | integer | Yes | How many messages (1-100) |
| `user` | user | No | Only delete messages from this user |
| `contains` | text | No | Only delete messages containing this text |

### /slowmode

Set or clear slowmode for this channel.

Who can use it: **Moderators**

```
/slowmode <interval>
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `interval` | text | Yes | e.g. 5s, 30s, 2m, 1h — or "off" |

### /timeout

Time a member out (Discord timeout).

Who can use it: **Moderators**

```
/timeout <user> <duration> [reason]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `user` | user | Yes | Member to time out |
| `duration` | text | Yes | e.g. 10m, 2h, 1d (max 28 days) |
| `reason` | text | No | Reason for the timeout |

### /unban

Lift a ban — on Discord and, optionally, in your Roblox game(s).

Who can use it: **Admins**

```
/unban [user_id] [reason] [game] [roblox] [game_only]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `user_id` | text | No | The banned user's ID |
| `reason` | text | No | Reason |
| `game` | text | No | Also lift their ban in a linked Roblox game (or all of them) |
| `roblox` | text | No | Roblox username or id (defaults to the user's linked account) |
| `game_only` | boolean | No | Only lift the Roblox ban — keep the Discord ban |

### /unmute

Remove a member's timeout.

Who can use it: **Moderators**

```
/unmute <user> [reason]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `user` | user | Yes | Member to unmute |
| `reason` | text | No | Reason |

### /warn

Warn a member.

Who can use it: **Moderators**

```
/warn <user> <reason>
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `user` | user | Yes | Member to warn |
| `reason` | text | Yes | Reason for the warning |

### /warnings

View or clear a member's warnings.

Who can use it: **Moderators**

```
/warnings view <user>
/warnings clear <user>
```

| Subcommand | What it does |
| --- | --- |
| `view` | List a member's warnings in this server. |
| `clear` | Remove all of a member's warnings in this server. |

## Chaos Shield & Vault

### /lockdown

Stop everyone from talking in every public channel during a raid.

Who can use it: **Manage Server**

```
/lockdown start [reason]
/lockdown end
```

| Subcommand | What it does |
| --- | --- |
| `start` | Lock every public channel and pause invites. |
| `end` | Unlock and put every channel back exactly as it was. |

### /quarantine

Chaos Shield quarantine: take away every role and hide all channels.

Who can use it: **Admins**

```
/quarantine add <user> [reason]
/quarantine remove <user>
/quarantine list
```

| Subcommand | What it does |
| --- | --- |
| `add` | Quarantine a member. Their roles are saved for release. |
| `remove` | Release a member and give their roles back. |
| `list` | Who is in quarantine right now. |

### /setup

Set up Chaos Shield: anti-nuke, quarantine role and log channels.

Who can use it: **Manage Server**

```
/setup
```

### /trust

Members and roles Chaos Shield never counts or stops.

Who can use it: **Admins**

```
/trust add [user] [role]
/trust remove [user] [role]
/trust list
```

| Subcommand | What it does |
| --- | --- |
| `add` | Trust a member or role. |
| `remove` | Stop trusting a member or role. |
| `list` | Show everyone who is trusted. |

### /vault

Chaos Vault: back up this server's roles and channels, and put them back.

Who can use it: **Manage Server**

```
/vault backup
/vault list
/vault restore <backup> [mode]
/vault status
/vault stop
```

| Subcommand | What it does |
| --- | --- |
| `backup` | Save a backup of the server as it is right now. |
| `list` | Show the saved backups. |
| `restore` | Put a backup back. Owner and Administrators only. |
| `status` | See how a running restore is going. |
| `stop` | Stop a running restore. What was already restored stays. |

## Roblox

### /game

Moderate players in your linked Roblox games.

Who can use it: **Moderators**

```
/game ban [roblox] [member] [game] [place] [duration] [reason] [allow_alts]
/game unban [roblox] [member] [game] [place] [reason]
/game kick [roblox] [member] [game] [reason]
/game status [roblox] [member] [game] [place]
/game history [roblox] [member] [game]
/game list
```

| Subcommand | What it does |
| --- | --- |
| `ban` | Ban a player from your Roblox game(s) using Roblox's Ban API. |
| `unban` | Lift a Roblox game ban. |
| `kick` | Kick a player from live servers (needs the ChaoBot connector script). |
| `status` | Is this player banned from your game(s)? |
| `history` | Roblox ban history for a player, including bans made in-game or in Studio. |
| `list` | Games linked to this server. |

### /update

Re-apply Roblox roles and nickname (yours, or a member's if you can manage roles).

Who can use it: **Everyone**

```
/update [member]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `member` | user | No | Member to update (needs Manage Roles) |

### /verify

Link your Roblox account and get this server's verified roles.

Who can use it: **Everyone**

```
/verify
```

### /whois

Look up a member's linked Roblox account, or who a Roblox account belongs to.

Who can use it: **Everyone**

```
/whois [member] [roblox]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `member` | user | No | Discord member |
| `roblox` | text | No | Roblox username, id or profile link |

## Tickets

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

## Leveling

### /leaderboard

Top members by text or voice level.

Who can use it: **Everyone**

```
/leaderboard <type> [page]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `type` | text | Yes | Which leaderboard Choices: `Text`, `Voice`. |
| `page` | integer | No | Page number (10 per page) |

### /levels

Manage leveling: set or give XP, reset it, and import it from old messages.

Who can use it: **Manage Server**

```
/levels set <user> <type> <level>
/levels give <user> <type> <xp>
/levels reset [user] [type]
/levels import [user] [stop]
/levels channel [channel]
/levels ignore <channel>
/levels info
```

| Subcommand | What it does |
| --- | --- |
| `set` | Set a member's level on one track (XP resets to 0). |
| `give` | Give a member XP on one track. |
| `reset` | Reset a member's progress, or everyone's when no member is picked. |
| `import` | Work out text XP from old messages. Run it again to see how far it has got. |
| `channel` | Where level-ups are announced. Leave empty to clear. |
| `ignore` | Toggle whether a channel gives XP. |
| `info` | Show the current leveling settings. |

### /rank

See your text and voice levels.

Who can use it: **Everyone**

```
/rank [user]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `user` | user | No | Whose rank to show (defaults to you) |

### /visibility

Show or hide your name on this server's public leaderboard page.

Who can use it: **Everyone**

```
/visibility <name>
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `name` | text | Yes | Whether people on the website can see who you are Choices: `Show`, `Hide`. |

## Invite Tracker

### /invites

See how many people someone has invited.

Who can use it: **Everyone**

```
/invites user [user]
/invites leaderboard
/invites who <user>
```

| Subcommand | What it does |
| --- | --- |
| `user` | Invite stats for a member. |
| `leaderboard` | Top inviters in this server. |
| `who` | Who invited a member? |

## Birthdays

### /birthday

Save your birthday once — every server with ChaoBot can celebrate it.

Who can use it: **Everyone** (also works in DMs)

```
/birthday set <month> <day> [year]
/birthday remove
/birthday view [user]
/birthday upcoming
```

| Subcommand | What it does |
| --- | --- |
| `set` | Save your birthday (applies in every server). |
| `remove` | Remove your birthday everywhere. |
| `view` | See when someone's birthday is. |
| `upcoming` | The next few birthdays in this server. |

## Question of the Day

### /qotd

Question of the Day: queue questions for ChaoBot to post, one a day.

Who can use it: **Manage Server**

```
/qotd add <question>
/qotd queue
/qotd remove <position>
/qotd post
```

| Subcommand | What it does |
| --- | --- |
| `add` | Add a question to the end of the queue. |
| `queue` | See the next questions in line. |
| `remove` | Take a question out of the queue. |
| `post` | Post the next question now (counts as today's question). |

## Streaks

### /streak

Daily streaks in this server.

Who can use it: **Everyone**

```
/streak show [user]
/streak top
```

| Subcommand | What it does |
| --- | --- |
| `show` | See your streak, or someone else's. |
| `top` | The longest streaks running right now. |

## Daily Puzzle

### /puzzle

Play today's Chaos Code: everyone gets the same code to crack.

Who can use it: **Everyone**

```
/puzzle [view]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `view` | text | No | Play (the default), your stats, or how this server is doing today Choices: `Play`, `My stats`, `This server today`. |

## Games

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

## Mafia

### /mafia

A party game: find the Mafia among you before they get everyone.

Who can use it: **Everyone**

```
/mafia start [mode]
/mafia leave
/mafia stop
/mafia stats [user]
/mafia rules
```

| Subcommand | What it does |
| --- | --- |
| `start` | Open a lobby that people can join (5 to 20 players). |
| `leave` | Walk out of the game you're in. |
| `stop` | Stop the game in this channel (the host or a moderator). |
| `stats` | Who wins the most in this server. |
| `rules` | How to play, step by step. |

## Polls

### /poll

Create polls.

Who can use it: **Moderators**

```
/poll create <message> [duration] [multiselect] [channel]
```

| Subcommand | What it does |
| --- | --- |
| `create` | Create a poll. A popup will ask for the choices. |

## Giveaways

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

## Suggestions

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

## Applications

### /apply

Apply for something in this server, like a staff role.

Who can use it: **Everyone**

```
/apply <form>
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `form` | text | Yes | What to apply for |

## Threads & Forums

### /solved

Mark this forum post as solved.

Who can use it: **Everyone**

```
/solved
```

### /thread

Tidy up a thread you started.

Who can use it: **Everyone**

```
/thread rename <name>
/thread close
```

| Subcommand | What it does |
| --- | --- |
| `rename` | Rename this thread. |
| `close` | Close this thread. A new message opens it again. |

## Temp Voice

### /voice

Manage your temporary voice channel.

Who can use it: **Everyone**

```
/voice name <name>
/voice limit <limit>
/voice privacy <privacy>
/voice bitrate [kbps]
/voice region [region]
/voice trust <user>
/voice untrust <user>
/voice block <user>
/voice unblock <user>
/voice kick <user>
/voice claim
/voice transfer <user>
/voice info
/voice reset
/voice delete
/voice panel
```

| Subcommand | What it does |
| --- | --- |
| `name` | Rename your channel. |
| `limit` | Set how many people can join (0 = no limit). |
| `privacy` | Choose who can see and join your channel. |
| `bitrate` | Change the audio quality. |
| `region` | Change the voice region. |
| `trust` | Let someone always see and join your channel. |
| `untrust` | Take someone off your trusted list. |
| `block` | Stop someone seeing or joining your channel. |
| `unblock` | Take someone off your blocked list. |
| `kick` | Disconnect someone from your channel. |
| `claim` | Take over a channel whose owner has left. |
| `transfer` | Hand your channel to someone inside it. |
| `info` | See your channel's settings. |
| `reset` | Go back to the lobby's defaults and forget your saved settings. |
| `delete` | Delete your channel. |
| `panel` | Post a voice control panel in this channel (Manage Channels). |

## Utility

### /afk

Mark yourself as away. Cleared automatically the next time you send a message.

Who can use it: **Everyone**

```
/afk [reason]
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `reason` | text | No | Optional note shown to people who mention you |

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

### /counting

Check the counting channel, see top counters, or reset the count.

Who can use it: **Everyone**

```
/counting status
/counting leaderboard
/counting set <number>
/counting reset
```

| Subcommand | What it does |
| --- | --- |
| `status` | See the current number, next number, and server record. |
| `leaderboard` | See the top counters in this server. |
| `set` | Set the current count (Manage Server). |
| `reset` | Reset the current count back to 0 (Manage Server). |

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
