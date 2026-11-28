# Changelog

Newest first. Each entry starts with the VERSION it ships in. The first line of each entry is what an installed bot tells its owner when it picks up that version, so keep it to one plain sentence.

## 2026-11-28.1

Timeouts now post the red card in the group with "@handle, timeout from the admins for N mins" just before removing them.

- Section 8: a normal timeout posts the red card (image plus that text) first, then removes the person right away in the same run. No 2-minute wait (that's only for the two-yellows red card).
- If the image won't attach, the text goes out alone. If the post fails entirely, the removal still happens and you're told.
- The card is not posted if the person isn't in the group.

## 2026-11-26.3

You can now send a problem report from this private chat: the bot drafts it, shows it, and submits it only after you say yes.

- Section 14: "feedback" / "report a problem", or a repeated failure, starts a draft in this chat (never in a group). Nothing private (chats, group names, member handles, sheet links, files, or emails) is included unless you paste it in.
- Submitting the form is one HTTP POST the bot makes itself, not a script from the repo.
- Copies installed before this version still treat feedback as out of scope until they reinstall once, because the built-in floor rules have to allow it.

## 2026-11-26.2

Timeouts now end on time even when a routine runs late, and older "Time-Out log" sheets are found again.

- Section 8: a background Shell timer is the exact end timer, with the one-off routine as backup; whichever runs second stops when it sees status back.
- B5: the Drive search also matches sheets named "Time-Out log - ...".
- The built-in floor rules now also allow the B6 ownership-transfer DM, which the owner sends from the card. Copies installed before this version still skip that DM and give the owner the text to send instead.

## 2026-11-26.1

Timeout now updates itself from this repo, so new rules reach you without a reinstall.

- Moved every operating rule from the bot's description and its timeout-sheet-admin skill into PLAYBOOK.md (sections 1 to 13 and Part B). No rule was changed.
- Card images now live in `cards/` in this repo. The bot still draws them if they're missing.
- `tutorial`, `guide` and `help` now link to GUIDE.md in this repo.
- The bot's built-in description keeps only its identity, the floor safety rules and the pull-first rule. Those rules win over the playbook if the two ever disagree.
- Needs one reinstall for copies installed before this version. After that, no reinstall is needed for playbook changes.
