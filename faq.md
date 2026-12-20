---
description: "Answers to the most common ChaoBot questions."
icon: circle-question
---

# FAQ and Troubleshooting

## ChaoBot says "Missing Permissions" or does nothing

Almost always one of these:

1. **Role order.** ChaoBot's role must be above the member or role it's acting on. Move it up in **Server Settings > Roles**.
2. **Channel overrides.** A channel can deny ChaoBot View Channel, Send Messages or Embed Links even when the server role allows them. Check the channel's Permissions tab.
3. **The plugin is off.** Check the plugin's toggle on the dashboard.
4. **The command is restricted.** See the **Commands** page on the dashboard.

`/setup` lists the permissions ChaoBot is missing and any role-order problems.

## A command doesn't show up when I type /

Discord can take a few minutes to show new commands. Restart Discord (Ctrl+R on desktop). If it's still missing, a server admin may have hidden it in **Server Settings > Integrations > ChaoBot**, or turned it off on the dashboard.

## I can't see my server on the dashboard

You need Manage Server, Administrator, or a dashboard manager role in that server. If you just got the role, sign out of the dashboard and back in.

## Chaos Trap didn't catch my test

Staff are never caught: owners, admins, moderators and exempt roles. Test with an alt account that has no staff roles.

## Chaos Shield quarantined one of my admins

That's it working as designed: someone did something too fast (mass bans, deleting channels) or tried a blocked change. Check the shield log channel for the reason, then release them with `/quarantine remove` or the Release button on the dashboard. Add trusted bots and people with `/trust add` so it doesn't happen again.

## Roblox verification isn't giving roles

Make sure the verified role is set on **Dashboard > Roblox**, ChaoBot's role is above it, and the member has finished verifying at [chao.bot/verify](https://chao.bot/verify). Then run `/update`.

## How do I remove my data?

See the [Privacy Policy](https://chao.bot/legal/privacy). When ChaoBot leaves a server it deletes that server's saved Roblox API keys straight away.

## Where do I get help?

Join the [support server](https://discord.gg/SJ9VPYEWCv).
