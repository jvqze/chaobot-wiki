---
description: "Your server's week in one picture."
icon: newspaper
plugin: recap
---

# Weekly Recap

Once a week ChaoBot posts a card with what happened in the server.

Manage it at **chao.bot/dashboard > your server > Weekly Recap**.

## Setting it up

1. Open **Dashboard > Weekly Recap** and turn it on.
2. Pick the channel, the day, the time and your timezone. It's Sunday at 18:00 unless you change it.
3. Press **Post now** to see this week's. The next one still goes out on schedule, and a post from the button doesn't ping anyone.

ChaoBot needs View Channel, Send Messages, Embed Links and Attach Files in that channel. Without Attach Files it posts the same recap as text.

## What's on it

| Part | Where it comes from |
| --- | --- |
| Most active members | The five who earned the most text and voice XP in the last seven days. Needs [Leveling](leveling.md). |
| New members | How many people joined. With [Server Insights](insights.md) on, also how many messages were sent. |
| Most starred message | Needs [Starboard](starboard.md). |
| Longest streak | Needs [Streaks](streaks.md). |
| New counting record | Only in a week when the record was beaten. Needs [Counting](counting.md). |
| Birthdays coming up | The next seven days. Needs [Birthdays](birthdays.md). |

You can switch each part off. Parts from a plugin that's off are left out by themselves, and a week with nothing to show is skipped.

{% hint style="info" %}
If the recap channel is open to everyone but your starboard isn't, the most starred message is left out, so nothing private ends up in public.
{% endhint %}
