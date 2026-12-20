---
description: "Post announcements and reminders on a timetable."
icon: clock
plugin: scheduledMessages
---

# Scheduled Messages

Event reminders, weekly threads and rule refreshers that go out on time, whether or not anyone is online to send them.

Manage it at **chao.bot/dashboard > your server > Scheduled Messages**.

## Setting it up

1. Open **Dashboard > Scheduled Messages**, turn it on and set your timezone.
2. Write a message and pick when it goes out: once on a date, every day, on certain weekdays, or on a day of the month.
3. Choose the channel and who to ping, if anyone.
4. Press **Test** to see exactly what will be posted.

## If something goes wrong

- If a message couldn't be sent, the reason is in the dashboard's activity log with what to fix.
- If ChaoBot was offline at the time, the message still goes out up to two hours late. After that, a one-off is marked as missed and a repeating one waits for its next turn.

Each server can have up to 25 scheduled messages.

## Commands

This plugin has no slash commands; everything is set up on the dashboard.
