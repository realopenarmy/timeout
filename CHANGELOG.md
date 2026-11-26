# Changelog

Newest first. Each entry starts with the VERSION it ships in. The first line of each entry is what an installed bot tells its owner when it picks up that version, so keep it to one plain sentence.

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
