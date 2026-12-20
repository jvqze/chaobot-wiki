---
description: "Stops raids and hijacked staff accounts before the damage spreads."
icon: shield-halved
plugin: shield
---

# Chaos Shield

Anyone who bans, kicks or deletes too fast is quarantined and their damage is undone. Dangerous permissions, unknown bots and vanity changes are blocked, new accounts can be gated, and the whole server can be locked in one click.

Manage it at **chao.bot/dashboard > your server > Chaos Shield**.

## Setting it up with /setup

Run `/setup` (server owner, Manage Server or Administrator). It:

1. Checks ChaoBot's permissions and role position and tells you what to fix.
2. Asks for a protection level: **Relaxed**, **Balanced** or **Strict**.
3. Offers the join gate, panic mode, blocking new bots, and log channels.
4. Creates (or reuses) a **Quarantine** role just under ChaoBot's role and hides every channel from it.
5. Creates a private **ChaoBot Logs** category and turns protection on.

Running it again is safe; it doesn't create duplicates. The **Run setup** button on **Dashboard > Chaos Shield** does the same thing.

## What it protects against

### Anti-nuke

ChaoBot counts each person's bans, kicks, channel and role creates and deletes, webhook changes and emoji deletes, per minute and per hour. Anyone who goes over a limit is quarantined (or has their dangerous roles stripped, or is kicked or banned, depending on your settings), and ChaoBot undoes what they did: bans are lifted and deleted or created channels and roles are put back.

### Instant blocks

- A role given Administrator or another dangerous permission is reverted.
- Bots added by someone who isn't trusted are removed.
- Changing the vanity URL counts as an attack.
- Attempts to free a quarantined member are stopped.

### Quarantine

Quarantine saves the member's roles and gives them back on release. Leaving and rejoining doesn't get anyone out.

### Lockdown

`/lockdown start` locks every public channel and pauses invites. `/lockdown end` restores each channel exactly as it was.

### Join gate

Filter new joins by account age, missing profile picture, or invite links in their name.

## Trust list

Add your own bots and trusted admins with `/trust add` so their normal work isn't treated as an attack. The server owner is always trusted.

## Dashboard

The Chaos Shield page has the protection level, an editable limits table, each guard's toggle, the trust list, join gate settings, quarantined members with **Release** buttons, and a **Lock server** button.

## Commands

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
