Once you run more than one session at a time, they start depending on each other. A lead session plans the
work, a helper reviews the diff, a long job runs on the other computer. Until now the only way to pass
something between them was you: copy the review out of one terminal, paste it into another, check back every
ten minutes to see whether the job is done. Claude Code has its own agent messaging, but it only sees the
sessions of one account, and Codex can't hear it at all.

Harness Manager keeps track of which session started which (a **family**), shows you how the whole family is
doing, and carries messages between sessions: under different accounts, in different tools, and on different
computers. You can send a message yourself, and an agent can send one to another agent.

## Families: sessions under the session that started them

A session that another session started shows under it, on Sessions, Today and a project's page. That covers
three cases:

- **A Claude Code sub-agent.** Claude Code keeps each sub-agent's log in its session's folder, and Harness
  Manager lists it under its session with its task and its tokens.
- **A fork Harness Manager made,** for example when you resume a session with another account (see
  [Pick up where you left off](https://github.com/abushanab-net/HarnessManager/wiki/Pick-up-where-you-left-off)).
- **A tool started from inside a session,** like a Claude Code session that runs `codex exec`. Harness Manager
  ties the two by the mark `hrm run` gives every session it starts, or by the parent process while it runs.

On Sessions, the **Sub-agents** switch next to **Range** chooses how they show: **Nested** under their session,
**Flat** as rows of their own, or **Hidden**.

![The Sessions page grouped by date: "Plan the family test" with a "2 sub-agents" badge, and its two Explore sub-agents, "Find the config" and "Review the change", indented under it](https://github.com/abushanab-net/HarnessManager/wiki/images/sessions/families-list.png)

Open the parent and its page starts with a **Family** panel: each member on a timeline, its tokens, and
whether it ended. The sub-agents also appear in the conversation at the step that started them, with an
**Open** button.

![A session's page with the Family panel at the top: the parent and its two sub-agents on a timeline with their tokens, and below it the conversation with each sub-agent as a card](https://github.com/abushanab-net/HarnessManager/wiki/images/sessions/family-page.png)

Sometimes Harness Manager can't see the link: a child that started and finished between two looks, or a fork
you made with Claude Code's own `--fork-session` in a plain terminal. Fix it by hand:

1. Open the child session's **⋯** menu and choose **Move under a session…**.
2. Pick the session that started it. The sessions of the same project come first, and **Search these
   sessions** finds any other.
3. Click **Move under it**. The child now shows under that session, marked as linked by you.

**Detach from its parent** in the same menu undoes it. Three switches in **Settings › Sessions** turn the
grouping off if you prefer one row per session: **Group sub-agents and forks**, **Claude Code sub-agents** and
**Sessions started inside another**.

## See how the family is doing

**⋯ → Family status** opens one view of the whole family. Each member shows:

- its tool, account and, when it runs elsewhere, the computer ("on LAPTOP");
- its state: **Working**, **Waiting for you**, **Done**, **Open** or **Closed**;
- what it last reported (an agent can report its own progress, more on that below);
- what it was last asked and what it last answered;
- how many of its messages are still unread, and a **Tell…** button.

Under the members, **Messages in the last day** lists what went between them and how each was carried. The same
digest is `hrm family <session>` in a terminal.

![A session's ⋯ menu open: Resume with another account, Continue in another tool, then Rename…, Tell…, Family status, Tags…, Move under a session… and the terminal choices](https://github.com/abushanab-net/HarnessManager/wiki/images/sessions/session-menu.png)

## Tell a session something

**⋯ → Tell…** sends a session a message. Type it in **Message** (up to 8,000 characters) and click **Send**, or
press Ctrl+Enter. A note at the bottom says **Delivered**, **Queued** (it waits for the session to be ready) or
**Not sent** with the reason.

Each tool takes a message the way it can:

| Tool | When the message arrives |
|---|---|
| Claude Code, started from Harness Manager | At its next step (a tool call or the end of a turn). If it is waiting at its prompt, it wakes up with the message. |
| Codex | At its next turn, through `codex queue`. |
| Any other tool | Typed in only while the session waits at its prompt, in a terminal Harness Manager owns (**Settings › Window and terminal › Own terminal**). |

Take a real one. A Claude Code session has been refactoring `shop-api` for forty minutes and you can see it
heading the wrong way. You don't want to kill it and lose the context. Open **Tell…** and write: "Stop here.
Don't start new edits. Summarise what you changed, what is half done and what you would do next." The session
reads it at its next tool call and answers in its own conversation. If you need a hard stop instead, that is
Ctrl+C in its terminal, or **Stop** on the session's page when it runs in Harness Manager's own terminal.

Messages are kept for a day. `hrm mail` lists them as queued, delivered, acknowledged, expired or failed.

## The mailbox your agents get

Every Claude Code and Codex session Harness Manager starts also gets an MCP server named `harness-manager`,
added to that launch only: no account's files change, and sessions you start elsewhere don't get it. MCP (Model
Context Protocol) is the standard way a tool gives its model extra tools, so the agent sees these five next to
its own:

| Tool | What the agent does with it |
|---|---|
| `family` | Sees how each related session is doing: tool, account, computer, state, what it last asked and answered, its last report and its unread messages. |
| `send` | Sends a message to a session of its family: `parent`, or a session as `family` lists it, with the computer's name in front for another computer (without it, the message still goes to the computer the session lives on). |
| `inbox` | Lists the messages of the last day it has not acknowledged. New ones arrive by themselves, so it never needs to poll. |
| `ack` | Marks a message handled. |
| `report` | Tells the family how far it got: a short status and, if it wants, the milestone reached. |

An agent can message its own family only. To let it reach any session, run
`hrm settings messages_any_session true`. The server needs the hooks that also power "needs you" (on by
default; `hrm settings session_hooks false` turns both off).

### Example: a review from the other tool

You have a work Max plan (`work-max`, Claude Code) and a ChatGPT plan (`codex-main`, Codex). The Claude Code
session leads a change in `shop-api` and you want a second opinion from a different model before you merge. So
you tell the lead:

> When the change is ready, start a reviewer with `hrm run codex-main -- exec "Review the diff on this branch
> against main. List real problems only. Send the result to parent."` and carry on with the docs while it works.

The Codex run starts through `hrm run`, so it joins the lead's family and gets the same five tools. When it
finishes, it calls `send` with `to: parent`. The lead gets the review at its next step, or wakes up with it if
it was waiting, and the message says which session sent it and how to reply. Meanwhile **Family status** on
the lead shows the reviewer as **Working**, then **Done**, with its report.

## Messages between your computers

A session on another computer can be told too: by you with **Tell…** on its row, or by a session of the same
family. Before that, the receiving computer has to agree. On that computer, open **Computers** and turn on
**Take messages from your other computers**. It is off by default because a message can ask a session to do
work.

Then the message goes the fastest way there is:

- **Over the direct connection,** at once, when the two computers can reach each other.
- **Through your hub or the sync folder** otherwise. Each computer posts its waiting messages there once a
  minute and reads the others', so a message and its receipt each take up to a minute, and only while the
  Harness Manager app runs on both computers (or `hrm computers now` is run). On a hub the message is sealed
  with the ring key, so the hub can't read it.

Until it is taken, the message waits on the sending computer and is offered again, for up to a day.

![Who can talk to whom: on WORKSTATION a Claude Code session and a Codex session send through Harness Manager's mailbox, which hands messages back by hook or codex queue; the mailbox reaches LAPTOP's mailbox directly within seconds, or through your hub or the sync folder within a minute, and LAPTOP's mailbox hands the message to its Claude Code session](https://github.com/abushanab-net/HarnessManager/wiki/images/sessions/who-talks.png)

### Example: a milestone from the workstation

A migration of the `shop-api` database runs for hours in a Codex session on WORKSTATION. You are at a café with
LAPTOP, where a Claude Code session (`alex-pro`) is writing the release notes and needs to know when the data
copy is done.

1. On LAPTOP, turn on **Take messages from your other computers**.
2. On WORKSTATION, open the migration session's **⋯ → Move under a session…** and pick the LAPTOP session, so
   the two are one family. (Or allow any session with `hrm settings messages_any_session true`.)
3. Tell the migration session: "When the data copy finishes, look at `family` and send the LAPTOP session a
   one-line message with the row counts. Address it with the computer's name in front."

When the copy finishes, the message reaches LAPTOP within seconds over a direct connection, or within about a
minute through the hub. The release-notes session wakes up with it.

## A message never approves anything

A message always reads as coming from a session, or from "you, through Harness Manager", and the agent is told
it is not its user's prompt. It can ask a session to do work, but it can never answer a permission prompt.
Permissions stay with you, at the terminal, on Today, or on
[your phone](https://github.com/abushanab-net/HarnessManager/wiki/Your-phone).

## If you write CLAUDE.md or AGENTS.md

You don't need to add anything. The `harness-manager` server hands the agent its own instructions when it
starts: that messages arrive by themselves at its next step (so it should not poll `inbox` or wait in a loop),
to `report` at a milestone, when it finishes or when it is blocked, to `send` the result to `parent` when it
finishes work its parent gave it, and to look at `family` before messaging a session. It also tells a Claude
Code agent that a sub-agent it starts with its own agent tool can't be messaged, and that these tools reach
other accounts, tools and computers where Claude Code's own agent messaging does not.

What you may want in your own prompt is the *how*: which account to start a helper with, as in the review
example above.

## What it does not do

- **An idle Codex session is not woken.** Codex takes a message at its next turn, and a session waiting at its
  prompt doesn't start one by itself. Type anything in it, or resume it, and it takes the message
  ([KL-23](https://github.com/abushanab-net/HarnessManager/wiki/Known-limits)).
- **A Claude Code sub-agent can't be told directly.** It runs inside the session that started it, so
  **Tell…** isn't offered on it and `hrm tell` refuses it. Tell the parent; it can pass the message on
  ([KL-24](https://github.com/abushanab-net/HarnessManager/wiki/Known-limits)).
- **Through a hub or the folder it takes up to a minute,** and both apps have to be running. For delivery in
  seconds, turn on **Connect directly** on both computers
  ([KL-22](https://github.com/abushanab-net/HarnessManager/wiki/Known-limits)).
- **Sessions started outside Harness Manager** have no hook and no mailbox. A message for such a Claude Code
  session goes in when Harness Manager next runs it.

## From the command line

```sh
hrm family claude-main/<id>                 # the family digest
hrm tell work-max/<id> "Stop and summarise where you are"
hrm tell LAPTOP/claude/alex-pro/<id> "The data copy is done"
hrm mail --session work-max/<id>            # the day's messages and how each went
hrm link <child> <parent>                   # the same as Move under a session…
hrm settings messages_any_session true      # let agents message any session
```
