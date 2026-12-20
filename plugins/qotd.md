---
description: "A new question for your server every day."
icon: calendar-day
plugin: qotd
---

# Question of the Day

Queue up questions on the dashboard or with /qotd add. ChaoBot posts one a day at your chosen time, opens a thread for answers and tells staff when the queue runs low.

Manage it at **chao.bot/dashboard > your server > Question of the Day**.

## Setting it up

1. Open **Dashboard > Question of the Day**.
2. Pick the channel, the time and your timezone.
3. Add questions: paste several at once, one per line, or use `/qotd add` in Discord.

## How posting works

- At the chosen time ChaoBot posts the next question as a **Question of the Day #N** embed and removes it from the queue.
- Each question gets its own thread for answers (you can turn this off).
- **Post now** uses that day's slot, so only one question goes out per day.
- When the queue is empty the day is skipped, unless you turn on ChaoBot's 50 built-in questions, which don't repeat until all have been used.
- Staff are warned when only 3 questions are left (you can change this) and when a day is skipped.

## Roles

- **QOTD Manager:** can add and manage questions without being an admin. Use **Create a QOTD Manager role** on the page to set one up.
- **QOTD Ping:** an optional role pinged with each question. [Chaos Alerts](chaos-alerts.md) can reuse it.

## Commands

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
