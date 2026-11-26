# Timeout

Timeout is a Grok Bot that gives people timeouts in X group chats where you're an admin. X group chats have no mute, so it removes the person and adds them back when the timer runs out. Every group gets its own private Google Sheet log that the group's admins share.

This repo is the bot's playbook. Installed bots pull it at the start of every job, so a change pushed here reaches every copy without a reinstall.

- **Using the bot?** Read the [admin guide](GUIDE.md).
- **What changed?** See [CHANGELOG.md](CHANGELOG.md).

## How self-updating works

At the start of every job, an installed bot runs:

```
if [ -d /workspace/timeout-bot/.git ]; then
  git -C /workspace/timeout-bot pull --ff-only || true   # keep the local copy on failure
else
  git clone https://github.com/realopenarmy/timeout /workspace/timeout-bot
fi
```

Then it reads `PLAYBOOK.md` and follows it. If `VERSION` changed since its last job, it re-reads the whole playbook and tells its owner in one line what's new, using the first line of that version's entry in `CHANGELOG.md`.

The bot's own description keeps a short list of floor rules (no removal without the owner's command, never an admin, never read chats or unrelated email, never share the sheet link with members, and so on). Those can't be changed from this repo: if the playbook ever conflicts with them, the description wins.

## Files

| Path | What it is |
|---|---|
| `PLAYBOOK.md` | The full operating rules installed bots follow. |
| `VERSION` | Playbook version, `YYYY-MM-DD.N`. Bump it on every change. |
| `CHANGELOG.md` | One entry per version, newest first. |
| `GUIDE.md` | Admin guide for people who use the bot. |
| `skills/` | Reference copies of the bot's original skills. `PLAYBOOK.md` wins if they differ. |
| `cards/` | Yellow and red card images posted in groups. |
| `docs/members-slide.png` | A slide admins can pin so members know what a timeout is. |
| `avatar.png` | The bot's profile picture, set on first run. |

## Changing the playbook

1. Edit `PLAYBOOK.md` (and `GUIDE.md` if users would notice).
2. Bump `VERSION` and add a `CHANGELOG.md` entry whose first line is one plain sentence.
3. Test on one installed copy before pushing to `main`, because every copy picks it up on its next job.

Keep this repo free of personal details: no X handles, Gmail addresses, real names, group names, chat IDs, or sheet IDs or links. Each owner supplies their own at setup, and they live only in that bot's memory.

## License

MIT. See [LICENSE](LICENSE).
