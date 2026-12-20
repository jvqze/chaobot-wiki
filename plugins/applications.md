---
description: "Staff applications and more, with a proper form page for each."
icon: file-pen
plugin: applications
---

# Applications

Forms for staff applications, event sign-ups and partner requests. Every form has its own page at `chao.bot/applications/<server id>/<form code>`. Members open it from a panel in Discord (or `/apply`), sign in with Discord, answer on one page, and your team accepts or declines from a review channel or the dashboard.

Manage it at **chao.bot/dashboard > your server > Applications**.

## Setting it up

1. Open **Dashboard > Applications** and turn it on.
2. Add a form: give it a name (this is the button label) and questions. Questions can be a short answer, a paragraph, or multiple choice (one answer, or several).
3. Pick a **review channel** for that form, and optionally **reviewer roles** (anyone with Manage Server can always review).
4. Pick the panel channel and press **Post panel**. Press it again after changing forms and ChaoBot updates the same message.

After you save a form, its **Form link** shows on the dashboard with a Copy button. The panel's buttons and `/apply` lead to the same page, and you can share the link anywhere else too.

## Filling in a form

The member signs in with Discord, so staff always know who applied. A form can have up to 15 questions, all on one page. Short answers and paragraphs can have a minimum and maximum length; the page shows a character count and points out anything missing before it's sent. Answers are kept in the member's browser until they send, so a refresh doesn't lose them.

The page also tells members when they can't apply and why: they aren't in the server, they're missing a required role, their account is too new, one is already waiting, or they were declined recently (with the date they can try again).

## Who can apply

Each form can ask for:

- **Required roles**: only members with one of them can apply.
- **Minimum account age**, in days.
- **Cooldown**: days after a decline before someone can apply again (0 = straight away).

Someone with an application waiting for review can't send another one for the same form. **Closed** forms stay set up: their button is greyed out and the page says they're closed.

`/apply` runs the same checks in Discord, then replies with the link.

## Reviewing

Each application is posted to the review channel with the member's answers, how old their account is and when they joined, plus **Accept** and **Decline** buttons. ChaoBot can open a thread on each one for your team to talk it over; answers too long for the post are put in full in that thread.

- **Accept** gives the form's roles and removes the ones you chose (for example an "Applicant" role). ChaoBot only changes roles below its own top role, and never ones with powerful permissions like Administrator or Ban Members.
- **Decline** asks for an optional reason, which is sent to the member.
- Nobody can decide their own application, except server Administrators.

The member gets a DM with your accept or decline message. Placeholders: `{server}`, `{form}`, `{user}` and `{note}` (the reason you gave). If their DMs are closed, ChaoBot tells the reviewer.

## Commands

### /apply

Apply for something in this server, like a staff role.

Who can use it: **Everyone**

```
/apply <form>
```

| Option | Type | Required | Details |
| --- | --- | --- | --- |
| `form` | text | Yes | What to apply for |
