---
description: "The party game of secret roles, for 5 to 20 players."
icon: masks-theater
plugin: mafia
---

# Mafia

A few players are secretly the Mafia. Everyone else has to work out who before it's too late. ChaoBot deals the roles, runs the nights and counts the votes, so everyone gets to play.

Manage it at **chao.bot/dashboard > your server > Mafia**.

## Setting it up

1. Open **Dashboard > Mafia** and turn it on.
2. Pick text or voice as the default, how long nights and days last, and any extra roles.

The host can change all of that for their own game with **Settings** in the lobby.

| Played by | What ChaoBot needs |
| --- | --- |
| Text, in a thread | Create Public Threads and Send Messages in Threads. With Manage Messages it also keeps the thread quiet at night and stops players who are out from writing. |
| Voice | Mute Members. Everyone is muted at night, and players who are out stay muted until the game ends. |

{% hint style="info" %}
If ChaoBot joined your server before Mafia existed, turn on **Mute Members** for its role in Server Settings > Roles before playing by voice.
{% endhint %}

## Playing

1. Someone runs `/mafia start`, and others press **Join**. You need at least 5 players.
2. The host presses **Start**. Press **My role** to see who you are. Only you can see it.
3. **At night**, press **Night action** to use your role. The night ends once everyone has chosen or the time is up.
4. **By day**, talk it over and vote. The person with the most votes is out. A tie saves everyone.
5. The town wins when all of the Mafia are out. The Mafia win once they are at least as many as everyone else.

The Mafia see each other's choices at night and can whisper to each other. If they don't agree, one of their picks is chosen at random.

## Roles

| Role | What they do |
| --- | --- |
| 🔪 Mafia | Take someone out each night. One for up to 8 players, two up to 12, three up to 17, then four. |
| 🩺 Doctor | Saves one person a night, but not the same one twice in a row. |
| 🔎 Detective | Finds out whether one person a night is Mafia. |
| 🧑‍🌾 Villager | Has a voice and a vote. |
| 🃏 Jester (extra) | Wins by getting voted out. The others play on. |
| 🔫 Vigilante (extra) | Has one bullet for the whole game, used at night. |
| 🛡️ Bodyguard (extra) | Guards someone each night and goes down in their place. |
| 🎩 Mayor (extra) | Has a vote that counts twice. |

In small games only the first extra roles that fit are used, so there are always at least two villagers.

## Commands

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
