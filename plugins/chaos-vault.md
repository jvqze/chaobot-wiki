---
description: "Backups of your roles and channels, ready to put back."
icon: vault
plugin: vault
---

# Chaos Vault

Chaos Vault saves your roles, channels, categories, permissions and webhooks on a schedule. If they're wiped, pick a backup and ChaoBot rebuilds them.

Manage it at **chao.bot/dashboard > your server > Chaos Vault**.

## Setting it up

1. Open **Dashboard > Chaos Vault** and turn it on.
2. Pick how often to back up: every 12 hours, daily or weekly.
3. Choose how many backups to keep (2 to 15) and a log channel.

Take a backup by hand before any big change. When there are more backups than you keep, the oldest one is removed. You can lock up to 5 backups so they're never removed. A scheduled backup is skipped while the server looks wrecked, so a raid can't replace your good copies.

## Restoring

Open the backup on the dashboard, or run `/vault restore`. Only the server owner and Administrators can restore.

- **Put back what's missing** recreates roles, channels and webhooks that are gone.
- **Reset everything to the backup** also sets the ones that still exist back to how they were saved.

A restore never deletes anything: channels and roles made after the backup stay where they are. It shows how far along it is, and you can stop it part way. What was already restored stays.

## What isn't saved

- Messages, members and the roles each member had.
- Emoji and stickers.
- Webhook links. Discord gives a recreated webhook a new link, so update anything that used the old one.

## Commands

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
