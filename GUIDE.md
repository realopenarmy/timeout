# Timeout: admin guide

How to set up Timeout, give and end timeouts in X group chats, share the private log sheet with other admins, and handle the edge cases we've tested.

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Commands](#commands)
- [How the log sheet works](#how-the-log-sheet-works)
- [Giving another admin access](#giving-another-admin-access)
- [Take-over](#take-over)
- [Transfer ownership](#transfer-ownership)
- [Backups for non-owners](#backups-for-non-owners)
- [The timeout post](#the-timeout-post)
- [Closed DMs: yellow and red cards](#closed-dms-yellow-and-red-cards)
- [Edge cases](#edge-cases)
- [Feedback](#feedback)
- [Updates](#updates)
- [For your members](#for-your-members)

## What it does

Timeout gives people timeouts in X group chats where you're an admin. X group chats have no mute, so the bot removes the person and adds them back when the timer runs out.

- Every timeout is logged first, in a private Google Sheet for that group.
- The group's admins share one sheet, so everyone sees the same history.
- It never reads group messages, other chats, or unrelated email.
- It never removes an admin or you, and never edits the group name, description, or settings.
- Just before a normal timeout removal, it posts the red card in the group with the length of the timeout.
- Replies start with the group name in brackets, like `[Group A]`.

## Quick start

1. **Install the bot.** Open the Timeout share link and add the bot. It walks you through the rest, one step at a time.
2. **Give your X handle.** It saves it so it knows which admin you are.
3. **Connect X.** Needed to check each group's admin list.
4. **Connect Google Sheets and Drive.** Use the Google account you want for the logs, and tell the bot which Gmail that is. Gmail is connected too, only so the bot can spot Google's sheet access-request emails.
5. **Sign in to X in the bot's browser once.** It hands you its screen. Type your password and, if asked, your X Chat passcode yourself. Never paste passwords or codes in chat.
6. **Name your first group.** Paste the group chat link (best, since names change) or give its name. The bot checks you're an admin, then finds or sets up that group's sheet.
7. **Give a timeout:** `timeout @handle for 5 mins`

## Commands

| Say | What happens |
|---|---|
| `timeout @handle for 5 mins` | Logs it, posts the red card in the group, removes them, and re-adds them on time. Over 24 hours, it asks you to confirm. |
| `end timeout @handle` | Re-adds them now and closes the row. Works on any admin's timeout, and on a red card after you've added them back by hand. |
| `end timeout` | One person out: ends it. Several: lists them and asks which. |
| `end all` | Ends every open timeout in the group. |
| `switch to <group>` | Changes the active group. `in <group>` works too. |
| `rename <group> to <new>` | Updates the group name. Only the sheet owner's bot renames the sheet file. |
| `have link` | Join a sheet another admin owns. |
| `transfer sheet to @handle` | Hand sheet ownership to another admin. |
| `take over the sheet` | Take the log when the owner is no longer an admin. |
| `share <group> sheet with <gmail> as @handle` | Owner only. Shares the sheet directly with a current admin. |
| `resend link to @handle` | Sends the sheet link again and restarts the access watch. |
| `tutorial` / `guide` / `help` | Sends the link to this guide. |

Answer the bot's questions in words (yes, no, approve, sent, done). It asks one question at a time, and if you reply with only an emoji reaction it asks again.

## How the log sheet works

Each group gets one Google Sheet, named "Timeout log - group name", found by the group's chat ID rather than its name.

- **Owner row:** one row with the sheet owner's X handle and Gmail.
- **Admin rows:** one per admin with access, with their handle and Gmail.
- **Timeout rows:** who, which admin, start, end, status (out, back, yellow card, red card, or needs re-add), who ended it, when.

Notes:
- No sheet, no timeout. Only admins with sheet access can give timeouts.
- The first admin to use the bot in a group is asked whether they want to own the sheet. The owner controls who else gets access.
- Your bot's Drive connection has limited access, so it can't see a sheet someone else shared with you. When it asks, paste the sheet link into the bot's private chat and it opens the sheet from there.
- Never post the sheet link in the group or its description. Share it only by private DM or in the bot's private chat.

## Giving another admin access

When the owner gives a timeout, the bot checks for admins who don't have sheet access yet.

1. **The bot asks the owner.** It lists everyone missing in one message: "@a, @b are admins but have no sheet access. want me to DM them the link? (say all, none, or name them)"
2. **The owner says yes.** The bot drafts a 1:1 DM with the link. You press Send on the card.
3. **The new admin taps Request access.** They open the link signed into their Gmail. On their own bot they say `have link`, then paste the link once access is approved.
4. **The access watch looks for the request.** For about an hour, the bot checks your Gmail only for Google's access-request email for that exact sheet. Then it deletes itself.
5. **The bot asks you to approve.** Say `approve`. The bot shares the sheet and adds their admin row. Don't approve from Google's email yourself, or the admin row won't be added.

> **Warning: if X blocks the DM, you must reply `sent`.** In encrypted chats, the bot often can't send the DM. It gives you the message text to send by hand instead. After you send it, reply `sent` in the bot's chat. If you don't, the bot can't watch for the access request and nothing happens. This is the step people miss most.

Opening or ignoring Google's request email doesn't matter. If nothing arrives within an hour, the bot tells you, and you can say `resend link to @handle`.

## Take-over

Take-over is for when the sheet owner has stopped being an admin. If they're still an admin, ask them to transfer instead.

- First come, first served among the remaining admins.
- It copies the whole log into a new sheet in your Drive. The old file stays the old owner's.
- Your bot adds one "taken over" row to the old sheet. That's the only change ever made to it, so the other admins' bots know where the log moved.
- Other admins lose access until you share the new sheet. Your bot offers each of them the new link.
- If someone already took over, your bot tells you who, and they'll offer you the link.
- If the main sheet was deleted, your bot rebuilds the log from your personal backup.

> **Two sheets can share a name.** After a take-over, Drive may show two files called "Timeout log - group name". The bots don't care, because they use each sheet's ID. If you open the log yourself, open the newer one. The old one has a "taken over" row. We chose not to rename it automatically, because a bot can't rename a sheet someone else owns.

## Transfer ownership

1. **Say `transfer sheet to @handle`.** They must be a current admin with sheet access.
2. **Open the sheet, then Share.** Set their Gmail to Owner (Transfer ownership).
3. **Google emails them.** They tap Accept in that email, or open the sheet, tap Share, and accept there.
4. **The bot offers to DM them.** It reminds them to accept. If X blocks the DM, send the bot's text yourself, then reply `sent`.
5. **Their bot picks it up** on their next command in the group.

## Backups for non-owners

If you don't own a group's sheet, your bot copies the full log into a private "Timeout backup - group name" in your Drive after every command. If the owner deletes the main sheet, say `take over the sheet` to rebuild from it. The backup is never shared. Once you become the owner, it stops updating.

## The timeout post

Just before a normal timeout removal, the bot posts the red card in the group with this text in the same message:

```
🟥 @member, timeout from the admins for 5 mins. You'll be added back after.
```

The length is whatever you set. It never names which admin issued the timeout, but X shows the post as sent from your account. There's no wait: the card goes out first so the member can see it, then they're removed right away. If the image won't attach, the bot sends the text alone and tells you. If the post fails completely, the removal still goes through and you're told. If the person isn't in the group, there's no post, and the bot tells you.

This is separate from the two-yellows red card, which keeps its own wording and still waits 2 minutes before removal so they can see it.

## Closed DMs: yellow and red cards

X won't let anyone add a person back if their DMs are closed to you, not even you by hand. So before any removal, the bot checks whether your account can add that person back.

| Check result | What the bot does |
|---|---|
| Can be added back | Normal timeout. |
| DMs closed | No automatic re-add. The bot counts that person's yellow cards in this group's whole log, then follows the card ladder below. |
| Can't tell | It asks you privately whether to remove anyway, and removes only if you say yes. |

| Yellow cards so far | What the bot does |
|---|---|
| 0 | The first yellow card posts automatically. No question, no removal. |
| 1 | It asks whether to give a second yellow card. Yes: posts it, no removal. No or no answer: stops. |
| 2 or more | It asks whether to give a red card. Yes: posts it, waits 2 minutes so they can see it, then removes them. No or no answer: stops. |

A yellow card is not a timeout: no one is removed, and the row is logged as yellow card. A red card has no automatic re-add and no re-add timer. The row stays red card until you add them back by hand and say `end timeout @member`, which also finds red card rows.

The yellow card is a bright yellow tilted card on a dark gray background, with YELLOW CARD under it. The red card is the same shape in red, with RED CARD under it. Each is posted in the group with its text in the same message. If an image won't attach, the bot sends the text alone and tells you.

<p>
<img src="cards/yellow-card.png" alt="A bright yellow tilted card on a dark gray background, with YELLOW CARD under it" width="240">
<img src="cards/red-card.png" alt="A bright red tilted card on a dark gray background, with RED CARD under it" width="240">
</p>

Both yellow cards post the same text with the yellow card image:

```
⚠️ @member, you've been warned by the admins. Re-adds are automatic only if your DMs are open or you follow an admin; otherwise they're done by hand and may take a while.
```

Red card:

```
🟥 @member, red card from the admins after two yellows. You're being removed.
```

A card's text never names which admin issued it, but X shows it as sent from your account. A normal timeout also posts the red card, with different text and no 2-minute wait. See [The timeout post](#the-timeout-post).

> **Shared re-add retry.** If a re-add fails anyway, the row is marked needs re-add and only your bot tells you, privately. Every admin's bot retries those rows from its own account at the start of each command in that group, and closes any that work. There are no timers for this, so if no admin uses their bot for a while, the person stays out until someone does or adds them by hand.

Example: a member is timed out, but their DMs closed in the meantime, so the timer's re-add fails with "this person's inbox is closed". The row becomes needs re-add. The next admin whose account they can be added from runs any command, and that bot adds them back and closes the row. You can also add them by hand, or they can rejoin by invite link, then say `end timeout @member`.

## Edge cases

### Timers and the browser

| Situation | What to know |
|---|---|
| Re-add runs a few minutes late | Normal. The timer catches up, re-adds them, updates the sheet, and cleans up. Step in only if the bot says the re-add failed. |
| Re-add failed | The row is marked needs re-add and every admin's bot retries it on its next command. Or add them by hand, then say `end timeout @handle` so the row closes. |
| Row still shows out after the end time | The bot flags it once. Say `end timeout @handle` to check and close it. |
| Two actions at once | The bot uses its browser for one task at a time, so a second task waits up to 10 minutes. |
| Bot signed out of X | It hands you its screen to sign in again. |
| Removal fails partway | The row is closed as not removed and the bot names the failed step. It never retries by guessing. |
| Timeout card image didn't attach | The text is sent alone and the bot tells you. The removal still goes ahead. |
| Timeout card didn't post | The removal still goes ahead and the bot tells you privately. |

### Encrypted chats

| Situation | What to know |
|---|---|
| X asks for your X Chat passcode | Happens from time to time in encrypted chats. The bot closes that row as not removed and hands you its screen. Type the passcode once, then give the timeout again. |
| Bot can't send a DM | It gives you the text to send by hand. After you send it, reply `sent`, or the access watch never starts. |
| Group name looks scrambled | Encrypted names can come back garbled, so the bot keeps the name it saved earlier. |

### Groups and members

| Situation | What to know |
|---|---|
| Group renamed | The bot notices the new title during a timeout and updates it. Only the owner's bot renames the sheet file. Old rows keep the old name. |
| Similar display names | The bot only counts a member after reading their exact @handle. A name match is never enough. If it's unsure, it reports a failure instead of guessing. |
| Lookalike accounts | Two members can share a name and photo but be different accounts. The bot opens each match and removes only the exact @handle. If the target still shows after a reload, it reports a failure. Check the members list and remove the right one by hand. |
| Someone marked back isn't in the group | Tell the bot. It believes you, re-adds them, and fixes the row. |
| Bot forgets which group | Each copy remembers groups by chat ID. A fresh copy starts empty, so name the group once, ideally by chat link. |
| Person already timed out | The bot says who has them out and until when. |
| Repeat timeouts | If they had timeouts recently (last 24 hours by default), the bot shows the total minutes and asks before going ahead. |
| Target is an admin or you | Refused. |
| You're no longer an admin | The bot refuses and does nothing else. |
| Several people out and you say `end timeout` | It lists them and asks which. It ends them all only if you say `end all`. |

### Sheet and access

| Situation | What to know |
|---|---|
| No sheet found but there are other admins | One of them may own it. Paste the link if you have it, or say `have link`. The bot won't start a second sheet unless you say exactly `no sheet exists, start one`, after checking with the other admins. |
| You're the only admin | The bot offers to make you the owner. |
| Bot can't find a shared sheet | Its Drive access is limited. Paste the sheet link in the bot's private chat. |
| Admin leaves the group | The owner's bot tells you which Gmail to remove. Remove it yourself in Share, then say `done`. The bot keeps reminding you until you do. |
| Approving access | Approve through the bot, not from Google's email, so the admin row stays in sync. |
| Who starts an access offer | Only the owner's bot, when the owner runs a command in that group. Other admins use `have link`. |

### Take-over and ownership

| Situation | What to know |
|---|---|
| Two admins try to take over | The first one wins. The second bot sees the taken over row and stops. |
| Ex-owner comes back | Their bot sees the taken over row, stops logging on the old sheet, and asks for the new link. |
| New owner leaves too | The ex-owner can say `take over the sheet` to go back to the old sheet. |
| Old copy in your own Drive | If you take over a log you once owned, your old copy is renamed "OLD - Timeout log - group (date)", so you don't open the wrong one. |
| Which sheet is current after take-over | Bots go by the taken over row and the sheet you paste, not by old memory. |
| Main sheet deleted | Non-owners rebuild from their personal backup. Anything logged after the last backup is missing. |

## Feedback

If something looks wrong, say `feedback` or `report a problem` in your private chat with the bot (not in a group). It will draft a short report, show it to you, and send it to the person who publishes Timeout only after you say yes.

Leave out group names, member handles, sheet links, files, and email addresses unless you mean to share them. You can add a handle or email if you want a reply.

Copies installed before this guide's 2026-11-26.3 update need one reinstall before the bot will offer this, because the built-in safety rules have to allow it.

## Updates

Timeout updates itself. At the start of every job, your bot pulls this repo and follows its `PLAYBOOK.md`, so rule changes and fixes reach every installed copy without a reinstall. When the version changes, the bot tells you in one line what's new (from `CHANGELOG.md`).

- **What updates on its own:** the rules, messages, card images, and this guide.
- **What needs a reinstall:** the bot's name, picture, built-in safety rules, and connectors. These rarely change, and the changelog says so when they do.
- **If the repo can't be reached,** the bot keeps using its last copy and carries on.
- **Other admins on old copies:** take-over and access rules need everyone on a recent version. Anyone who installed before self-updating was added should reinstall once from the share link.
- **Old link preview on X:** X caches previews. Add `?v=` and a number to the share link to refresh it.

## For your members

Pin or share this slide in your group so members know what a timeout means. It has no links or handles.

![Slide explaining Timeout to group members in five short lines](docs/members-slide.png)

```
Heads up: admins here can give a short timeout. X has no mute, so you're removed for a little while and added back automatically when time's up. Each timeout is logged privately for admins. Something look off? Just ask an admin.
```
