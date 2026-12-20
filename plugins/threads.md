---
description: "Auto-threads for busy channels and tidy forums."
icon: comments
plugin: threads
---

# Threads & Forums

Keep busy channels readable and forums tidy.

Manage it at **chao.bot/dashboard > your server > Threads & Forums**.

## Auto-threads

Pick text or announcement channels, and every message posted there gets its own thread. Good for showcase, feedback and suggestion-style channels where replies would otherwise get mixed up.

For each channel you choose:

- **Thread name**: `{content}` is the start of the message, `{user}` the author's name.
- **Only media**: only messages with an image, file or link get a thread, so chatter stays in the channel.
- **Archive after** 1 hour, 1 day, 3 days or a week of quiet.
- **Slowmode** inside the thread, and a **welcome message** (`{user}` mentions the author).

The thread belongs to ChaoBot, so the author can still rename or close it with `/thread`.

ChaoBot needs **Create Public Threads** (and **Send Messages in Threads** for the welcome message) in those channels.

## Forums

Add a forum channel and ChaoBot can:

- **Greet every new post** with your message (`{user}` mentions the poster).
- **Mark posts solved**: `/solved` adds the forum's "Solved" tag (you pick the tag name; create the tag in the forum's settings first) and can lock the post too. The poster or anyone with Manage Threads can use it. Leave the tag name empty to only post the message (and lock).
- **Close quiet posts** after a number of days with no messages. A closed post opens again when someone writes in it. Pinned and locked posts are left alone.

ChaoBot needs **Manage Threads** in the forum to tag, lock and close other people's posts.

## Commands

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
