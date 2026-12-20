---
description: "Tell your server when a creator posts or goes live."
icon: bell
plugin: socialAlerts
---

# Chaos Alerts

Follow YouTube channels, Twitch streamers, TikTok accounts and any website's RSS feed. ChaoBot posts your own message when there's a new video, Short, TikTok, stream or post, with an optional role ping.

Manage it at **chao.bot/dashboard > your server > Chaos Alerts**.

## Adding a creator

1. Open **Dashboard > Chaos Alerts**.
2. Pick a platform and paste an @handle, username or link, or a website's feed address. Up to 25 creators and feeds per server.
3. Choose the channel and who gets pinged: nobody, a role, @everyone, @here, or the QOTD Ping role.
4. Press **Test** to post a sample. Tests are marked as tests and never ping anyone.

Only new posts are announced. Adding a creator doesn't announce their old videos.

## Per-creator settings

- **YouTube:** separate switches for videos, Shorts and live streams.
- **Twitch:** what happens when the stream ends: edit the alert to "was live for ...", delete it, or leave it.
- **Announcement channels:** optionally auto-publish the alert to following servers.

## Message variables

| Variable | Replaced with |
| --- | --- |
| `{creator}` | The creator's name |
| `{title}` | Video or stream title |
| `{url}` | Link to the post or stream |
| `{game}` | Game being streamed (Twitch) |
| `{author}` | Who wrote the post (RSS, if the feed says) |
| `{summary}` | Start of the post (RSS, if the feed has one) |
| `{ping}` | The role ping you chose |

## How often it checks

| Platform | Every |
| --- | --- |
| Twitch | 2 minutes |
| YouTube | 5 minutes |
| TikTok | 10 minutes |
| RSS feeds | 10 minutes |

TikTok has no official API, so TikTok alerts are best effort.

## Commands

This plugin has no slash commands; everything is set up on the dashboard.
