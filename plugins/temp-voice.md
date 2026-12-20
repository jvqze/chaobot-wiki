---
description: "Join-to-create voice channels that clean up after themselves."
icon: microphone
plugin: tempVoice
---

# Temp Voice

Turn a lobby channel into a generator: members get their own voice channel with lock and limit controls, deleted when empty.

Manage it at **chao.bot/dashboard > your server > Temp Voice**.

## Setting it up

Open **Dashboard > Temp Voice** and pick (or create) the lobby channel. When someone joins it, ChaoBot creates their own channel and moves them in. It's deleted once everyone leaves.

## Commands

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
