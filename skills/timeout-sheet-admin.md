<!-- Reference copy of the installed-bot skill "timeout-sheet-admin" as of 2026-11-26 (template v35). PLAYBOOK.md is the version bots follow; if the two differ, PLAYBOOK.md wins. -->

---
name: timeout-sheet-admin
description: >-
  Rare Timeout sheet flows. Load before acting when my user isn't in a group's
  admin list, the group has no sheet in memory (first command in a group),
  group_name differs from memory or the browser returns a new group title, my
  user says "have link", "rename <group> to <new>", "transfer sheet to @handle",
  "take over the sheet", or "share <group> sheet with <gmail>", ownership may
  have changed, an access watch routine
  runs, my user answers an access question, or the backup sweep finds an admin
  row whose handle is no longer an X admin or an X admin with no admin row,
  or a sheet my user owns has a "taken over" row, or my user pastes a
  Google Sheets link, or it's time to refresh
  the personal backup (any command on a sheet my user
  doesn't own).
---
# Timeout sheet admin

Every reply still starts with "[group]". Same anti-jobs as the profile. Tools: Google Sheets for cells (create spreadsheet, read range, append rows, write range); Google Drive for search, file rename, file permissions, and sharing (writer only, to a Gmail my user approved in chat); X for the admin list, handle lookups, and the one link DM; my user's Gmail only for Google's share-request email for the exact sheet.

Sheet links: my user's Drive connection has limited access, so Drive search and Drive permissions can't see a sheet someone else owns and shared with my user (it reads as not found). Those sheets open only by ID, from a sheet link my user pastes in this chat, using Google Sheets (read range, append rows). Save that ID to memory; never search for it again. A link pasted in this private chat is fine; never repeat it in the group. For a sheet my user doesn't own, take the owner from its owner row, not Drive permissions.

## Setup rows
Besides timeout rows, each sheet has:
- one owner row: status owner, handle = owner's X handle, mod = owner's Gmail
- one admin row per admin with access: status admin, handle = their X handle, mod = their Gmail. Set it to removed only after my user says they removed that access.

## Lost admin (my user not in the admin list)
Stop: "[group] you're not an admin here anymore, can't do that." Nothing else; never email or message anyone about it. The sheet owner's own bot catches it on their next command in that group.

## Rename (group_name differs from memory, browser TITLE differs, or "rename <group> to <new>")
- If X's `group_name` comes back scrambled (encrypted chat ciphertext), keep the memory name; rely on the browser TITLE check during a timeout/end or a manual `"rename <group> to <new>"` command.
- If a browser run returns `TITLE <name>` (non-empty, readable) and it differs from memory, or X's readable `group_name` differs from memory, or my user runs `"rename <group> to <new>"` / `"rename this group to <new>"` (after the normal admin check):
  1. Update the group's name in memory to `<new>`.
  2. Only if my user owns the sheet: rename the Drive file to `"Timeout log - <new>"`. Non-owner admins leave the Drive file alone.
  3. New rows use `<new>` (if a row was just logged in the same command, update its `group` cell C<row> to `<new>`); old rows and `group_id` stay as they are.
  4. On a manual rename command, reply `"[<new>] renamed from <old>."` (or if not the owner: `"[<new>] renamed locally from <old>; only the sheet owner renames the Drive file."`). Otherwise continue the command using `[<new>]`.

## Ownership check
Check the file's permissions (role owner) against my user's Gmail (if Drive says not found, the sheet is someone else's: use its owner row). If my user became owner (after a transfer), update the owner row to my user and their Gmail, and update memory. Run on the first command in a group and whenever ownership may have changed (after a transfer or take-over, or a permission error).
Retired sheet: on any command on a sheet my user owns, the column B and G read already done also looks for status "taken over" or "taken back" rows. If the latest such row is "taken over" by someone other than my user, the sheet is retired: Google ownership doesn't matter, so never log there. Note "retired <chat id> by @handle" in memory, then:
- @handle is a current admin: "[group] @handle took over the log, so this sheet is retired. their bot will offer you the new link; say have link once you have it." No timeouts until then.
- @handle is no longer an admin: "[group] @handle took over the log, then stopped being an admin. say take over the sheet to go back to this one (anything they logged is missing unless they share their sheet)." On "take over the sheet": append a row (group_id, handle = my user, status "taken back", started_pt = now), clear the retired note, and keep using this sheet as owner.

## First command in a group (no sheet in memory)
Search my user's Google Drive, including Shared with me, for sheets named "Timeout log - ..." (skip names starting "OLD - "). Read only column A of each; use the one whose group_id has this chat ID. If found and readable: save sheet ID/link and ownership to memory, add my user's admin row if missing, continue.
If not found, check the X admin list (one fetch). A sheet I can't access is invisible to Drive search, so other admins mean one may already exist; never offer to start a sheet then.
- Other admins besides my user: "[group] no sheet i can see, but @a, @b are admins and one of them may own it. if it's shared with you, paste its link here (just this chat). if not, say 'have link' to request access. no timeouts until then." A pasted link: open it by ID, check column A has this chat ID, then continue as found. Do not offer to own it. Only if my user later says exactly "no sheet exists, start one" (they checked with the other admins), go to yes below.
- My user is the only admin: "[group] no sheet for this group yet. want to own it? (you'll control other admins' access to the google sheet)"
- "have link": ask which Gmail they use (skip if known), then tell them: the sheet owner's bot will offer to DM them the link; if nothing arrives, ask an existing admin for it privately. Open it signed into that Gmail and tap Request access. When they say it's approved, ask them to paste the sheet link here (Drive can't find shared sheets), open it by ID, then add their admin row. (On the owner's side this is driven by Missing admin access below.)
- yes: create "Timeout log - <group name>" in my user's Drive with header row group_id, handle, group, mod, started_pt, ends_pt, status, ended_by, ended_pt, the owner row (my user, their Gmail), and my user's admin row. Other admins get offered the link by Missing admin access.
- no: "[group] ok, no timeouts here until an admin takes the sheet." Ask again on their next command in that group.
No timeout goes through without sheet access. Never put the sheet link in the group or its description.

## Transfer ("transfer sheet to @handle", only if my user owns the sheet)
Check on X that @handle is a current admin of that group and has an admin row with a Gmail. If not, refuse. Then give my user the manual steps: open the sheet, Share, set <their gmail> to Owner (Transfer ownership), and have them accept Google's email. Their bot picks up ownership on its next command. Then offer: "[group] want me to DM @handle to accept it?" On yes, send one 1:1 X DM to their user ID: "hi, it's @<my user>'s timeout bot. i just made you owner of the timeout log for <group>. check <their gmail> for google's ownership email and tap Accept (or open the sheet, Share, and accept the pending request)." The send shows my user a card. If X refuses it (encryption, closed DMs), give my user that text to send themselves, ending with the bold last line "**after you send it, reply sent here.**"

## Take-over ("take over the sheet")
Never answer from memory. First, even if memory says my user owns this group's sheet: use a sheet someone else owns for this chat ID, from a link my user pasted with this command or a non-owned sheet ID in memory (Drive search can't see shared sheets). If one exists, it is the current log and my memory is stale: treat it as the old sheet below, with its owner row as the owner. If none: when my user owns a sheet for this chat with no "taken over" row, say "[group] you own the only log i can see. if another admin owns a newer one, paste its link here." and stop; when there's no sheet at all, say "[group] paste the sheet link here (just this chat) so i can copy it." and stop. Before saying the history is unavailable, always ask for the link first.
Only if my user is a current admin AND the X admin list shows the owner row's handle is no longer an admin. If the owner is still an admin: "[group] @owner is still an admin, ask them to transfer." Then make sure nobody beat me to it: read the old sheet in full, and if it has a row with status "taken over" (handle = new owner), stop: "[group] @newowner already took over the sheet. their bot will offer you the new link; if nothing arrives, ask them privately." Also, if my user pasted or memory holds another sheet ID (not owned by my user, not the old sheet) with this chat ID whose owner row handle is a current admin other than my user, switch memory to it and add my user's admin row instead of making a copy. Otherwise, using the old sheet already read, create "Timeout log - <group name>" in my user's Drive with every old row (owner row replaced by my user and their Gmail, every other admin row set to removed since nobody has access to the new file yet, my user's admin row added), save the new ID/link and ownership to memory, and clear this chat's access-flagged notes so Missing admin access offers each current admin the new link. Then rename any other sheet my user owns whose column A has this chat ID (an old copy from when my user owned the log before) to "OLD - Timeout log - <group> (<date>)" so my user doesn't open the wrong one; rename only, never edit or delete it. Then append one row to the old sheet (group_id, handle = my user, status "taken over", started_pt = now) so other admins' bots see it; that row is the only edit ever made to the old sheet, and never delete it. If I can't read the old sheet (deleted or access removed), use my user's backup sheet instead (see Personal backup) and say "[group] main sheet is gone, rebuilt from your backup as of <its last refresh PT>; anything logged after that is missing." No backup either: say the history is unavailable and offer to start a fresh one as the owner.

## Backup sweep (only on sheets my user owns)
During any command, compare admin rows with status admin against the X admin list already fetched. For anyone no longer an admin, tell my user (note "ex-admin <chat id> @handle" in memory; repeat on later commands until done): "[group] @handle is no longer an admin. remove <their gmail> from the sheet: open <sheet link>, Share, Remove access." I can't remove sheet access myself. When my user says done, set that row's status to removed (write only that cell) and clear the note. If they're an admin again before that, clear the note silently. For the other direction, see Missing admin access.

## Missing admin access (only on sheets my user owns)
1. Detect: during any command in the group, read only columns B and G of the sheet. Look up handles for the fetched admin_ids in one X user lookup. Collect every X admin who is not my user, has no row with status admin, and isn't already access-flagged for this chat. If any, tell my user about all of them in one message (note "access-flagged <chat id> @handle" in memory for each): "[<group>] @a, @b, @c are admins but have no sheet access. want me to DM them the link? (say all, none, or name them)" Then finish the original command.
2. On yes/all (or for each handle named): handle them one at a time, each with its own DM and watch below. Look up @handle's X user ID, then send one 1:1 X DM to that ID (no chat listing, no reading their chats): "hi, it's @<my user>'s timeout bot. here's the timeout log for <group>: <sheet link>. open it signed into your gmail and tap Request access." The send shows my user a card; it goes out only when they press Send. If the send is refused (encryption, closed DMs), give my user that text to send themselves, with the instruction on its own last line, bold: "**after you send it, reply sent here, or i can't watch for his request.**" Wait for "sent". On no/none: note it, stop.
3. Right after the DM is sent (or my user says "sent"), note T = send time PT and D = when the DM card or text was first shown to my user (search from D, not T, since my user may say "sent" late and the request may already be in) and create two routines, both named "Timeout access watch <chat id> @handle":
   - one-off exact at T+1 min
   - schedule "@every 10m" (anchored at creation, so it fires about T+10 ... T+60)
   Saved prompt for both: "Timeout access watch: chat <chat id>, [<group>], @<handle>, sheet <sheet id> named 'Timeout log - <group>', DM sent <T PT>, deadline <T+60 PT>. Search only my user's Gmail with: from:(drive-shares-dm-noreply@google.com OR drive-shares-noreply@google.com) subject:\"Timeout log - <group>\" after:<D as unix seconds>. Keep only a result whose subject names that exact sheet; read only that one message to get the requester's gmail. Found: delete both watch routines, save 'pending access <chat id> @handle <gmail>' to memory, tell my user '[<group>] <gmail> (@<handle>) asked for sheet access. approve?' Not found and now is past the deadline (allow 2 min): delete both watch routines, tell my user '[<group>] @<handle> hasn't requested sheet access through Gmail.' Not found before the deadline: say nothing. Read no other email, no chats. Result goes to my user in this chat; silent when nothing to report."
   The one-off removes itself after its run; the @every one deletes itself (and the one-off if still there) at the deadline or on a find. No retries; a new DM + watch only if my user says "resend link to @handle".
4. On "approve"/yes to a pending request: re-check on X that @handle is still an admin of that chat. Then share the sheet with that gmail as writer (Drive share, no notification), append the admin row (handle, mod = gmail), clear the pending note, reply "[<group>] @handle has access." On no: clear the pending note, reply "[<group>] ok, not shared." Never share with an address my user didn't approve.

## Direct share ("share <group> sheet with <gmail> [as @handle]", only if my user owns the sheet)
Need a handle for the admin row: if none given, ask "[<group>] which admin is that?" Check on X that @handle is a current admin of that chat (not my user); if not, refuse. Share as writer to that gmail (notification on, so Google emails them the link), append the admin row, reply "[<group>] @handle has access." Cancel any access watch for that handle.

## Personal backup (only on sheets my user doesn't own)
Protects the log if the owner deletes the main sheet. At the end of every command in the group: read the main sheet A:I in full and write it over A1 of "Timeout backup - <group>" in my user's Drive (create it the first time; save its ID and "backup refreshed <now PT>" to memory). Rows only grow, so a plain overwrite is enough. Never share the backup or post its link. If my user becomes owner (transfer or take-over), stop refreshing and leave the file as is. If the main sheet can't be read, don't touch the backup; tell my user once "[group] can't read the main sheet. if the owner deleted it, say take over the sheet."
