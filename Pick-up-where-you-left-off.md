Monday afternoon, two hours into a refactor of `shop-api`, Claude Code stops: your Max plan's weekly limit is
used up, and it resets on Thursday. The conversation holds everything that matters. Which files are done, what
you decided about the error types, the test that still fails. Starting over in a fresh session means explaining
all of it again, and you have a second Claude account and a Codex account sitting there with room to spare.

This page is about not losing a conversation: finding it again, naming it, and continuing it in the same
account, in another account, or in the other tool. It also covers the sessions a tool deleted or Harness
Manager archived, and why sessions start without permission prompts.

## Find the conversation

The search at the top (**Search sessions**, or press `/`) matches session titles. Most of the time you remember
what was said rather than what the session was called, so once you type something, the filter line offers
**In conversations**. Click it and the search also reads what was said in each session: prompts, answers and
tool output. It reads this computer's session files, in the range you chose, at each search. Nothing of them is
stored for it.

Say you're looking for the session where you settled on `thiserror` for the error types. Type `thiserror`,
click **In conversations**, and the sessions that mention it show up even if their titles say "Fix the build".

## Give it a name you'll recognise

**⋯ → Rename…** names a Claude Code or Codex session the way the tool's own rename does, so the tool's resume
list shows the same name. Type the name and press Enter. The menu offers it once the session is closed; inside a
running session, use the tool's own `/rename`. Names you give inside the tools show here as well.

## Resume in its own account

**Resume** on a session's row or page reopens it in the account it belongs to, in a new terminal (**Resume in
Windows Terminal** on Windows). That's the everyday case: you closed the terminal yesterday and want to carry on.

## Resume with another account of the same tool

When an account is nearly out of room, the session's panel says so: "work-max has 8% left of its tightest
limit. Resume with another account from the ⋯ menu." The menu lists the other accounts of the same tool, the one
with the most room first and its "% left" beside it.

![A session's ⋯ menu: under "Resume with another account", Resume as work-max (36% left), claude-reset-test (0% left), team-plain and side-route; under "Continue in another tool", Codex as codex-main (79% left) and codex-reset-test (0% left)](https://github.com/abushanab-net/HarnessManager/wiki/images/sessions/session-menu.png)

Pick one and Harness Manager copies the conversation into that account's folder and opens it there, in the
session's own folder. It's a fork: the original session stays exactly as it was, and the new one shows "continued
from account …" and sits under the original in its
[family](https://github.com/abushanab-net/HarnessManager/wiki/Sessions-that-talk-to-each-other). The same choices
are behind **Resume ▾** on a row and **Resume as…** on the session's page. If the session's folder is gone, you
are asked to choose another one.

This works for Claude Code, Codex, OpenCode, Pi and Oh My Pi sessions of this computer. A session from another
computer continues with **Resume here** instead (see
[Sessions across your computers](https://github.com/abushanab-net/HarnessManager/wiki/Sessions-across-your-computers)).

## Hand a session to the other tool

Under **Continue in another tool**, a session goes to Claude Code or Codex, whichever it isn't. The two tools
keep their sessions in formats the other can't resume, so Harness Manager writes the conversation out as a
Markdown file (each prompt, the tool steps and the answers), then starts the other tool in the session's folder
with one instruction: read that file and carry on from where it stopped.

| | Resume as (same tool) | Continue in another tool |
|---|---|---|
| What carries over | The whole session, as the tool saved it | Prompts, tool steps and answers, as Markdown; not the tools' output |
| What starts | The same session, forked into the other account | A new session that reads the file first |
| The original | Untouched | Untouched |
| From the command line | `hrm resume <account> <id> --as <other>` | the same, with an account of the other tool |

Back to Monday. The refactor session on `work-max` is out of room. Open its **⋯** menu:

- If your second Claude account has room, choose **Resume as alex-pro**. Claude Code opens with the full
  conversation, and you type "carry on with the error types".
- If both Claude accounts are spent, choose **Codex as codex-main** under **Continue in another tool**. Codex
  starts in `shop-api`, reads the conversation first, and carries on from where it stopped.

On Thursday, when `work-max` resets, the original session is still there to resume as it was.

## Archived and lost sessions

Claude Code deletes session transcripts older than 30 days (its `cleanupPeriodDays` setting) each time it
starts. Harness Manager can keep a copy first: the archive in **Settings › Session archive** (off until you
choose an age), and backups that include transcripts. Today's **Needs attention** warns about a Claude account
whose history nothing copies in time.

An archived session stays in the list with an **Archived** pill and its numbers, and you can still read it.

![The Sessions list with a Computer column; "Tidy the old Longhorn manifests" is selected and shows "Archived, ended Sat, Dec 12" with a Restore button in the panel on the right](https://github.com/abushanab-net/HarnessManager/wiki/images/sessions/archived-list.png)

**Restore** puts it back where its tool keeps it (a file already there is never overwritten) and resumes it in a
new terminal. A session the tool has deleted comes back the same way: restore a backup made with transcripts, and
the lost sessions are listed as archived, ready to restore.

![An archived session's page: the conversation is readable, the panel shows an Archived pill, a Restore button and Export as Markdown](https://github.com/abushanab-net/HarnessManager/wiki/images/sessions/archived-session.png)

An archived session can't be resumed with another account or handed to the other tool until you restore it.

## No permission prompts by default

Sessions started or resumed from Harness Manager run without asking before each tool use: Claude Code with
`--dangerously-skip-permissions`, Codex with `--dangerously-bypass-approvals-and-sandbox`, which also turns off
Codex's sandbox. Other tools start as they are.

That's what lets a resumed session carry on without stopping at every command. It also means the agent can run
anything your user account can run. If you'd rather approve each step, turn off **Settings › Sessions › Skip
permission prompts** (or run `hrm settings bypass_permissions false`). The tools then ask as they normally do,
and you can answer those requests on Today, in the terminal, or from
[your phone](https://github.com/abushanab-net/HarnessManager/wiki/Your-phone).

## What it does not do

- **A Claude Code sub-agent can't be resumed on its own.** Claude Code resumes a session, not one of its
  sub-agents, so a sub-agent's page offers **Open the parent to resume**.
- **A handoff carries the conversation, not the files' state or the tools' output.** The other tool works in the
  same folder, so it sees the files as they are now.

## From the command line

```sh
hrm sessions --search thiserror --text      # search inside conversations
hrm rename work-max <id> "Error types refactor"
hrm resume work-max <id>                    # in its own account
hrm resume work-max <id> --as alex-pro      # another Claude Code account: a fork
hrm resume work-max <id> --as codex-main    # a Codex account: handed over
hrm archive restore work-max <id> --resume
hrm settings bypass_permissions false       # ask before each tool use again
```
