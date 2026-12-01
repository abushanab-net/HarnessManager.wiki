Work rarely stays on one computer. A session starts on the workstation, continues on the laptop, and a week
later you look for "that conversation about the migration" without knowing which computer or which tool
holds it. Every tool keeps its history locally, in its own format.

Harness Manager lists every tool's sessions in one place, and with sync on it does the same across your
computers: one list, one set of usage numbers, and a session that can be read, and often resumed, where you
are now.

![The Sessions page: sessions of every tool with one filter line, the running ones on top](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/sessions.png)

## Sessions on one computer

- Every tool's sessions together, grouped by project, date, account, tool or tag.
- A reading view with the steps, failed commands, answers and changed files. A running session is followed
  live.
- **Resume** reopens a session in the account it belongs to.
- Your own tags on sessions and projects.

![A session in the reading view: the steps, the commands and the files it changed](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/session.png)

## Connect your computers

The **Computers** page offers three ways, and they can be combined:

| Way | Good for | How |
|---|---|---|
| **A shared folder** | Computers that already share OneDrive, Google Drive, SMB or a NAS | Choose the folder on each computer. |
| **Direct connection** | Two computers on one network or VPN; changes arrive within seconds | Pair them once with a six-digit code. |
| **A hub you host** | Computers on different networks, without a VPN | A small service on a server of yours. Everything reaches it encrypted. |

![The Computers page with three computers: how each is reached and when it was last heard from](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/computers.png)

Each computer publishes its usage, sessions, limit readings and tags as an append-only journal, and the
others merge it into their own database. Every request keeps its id and the cost it was valued at, so
nothing is counted twice.

![One journal per computer, merged everywhere: each computer appends to its own journal and merges the others'](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/journal.png)

## What changes with sync on

- **Overview** adds every computer up, with an "All computers · This computer" switch.
- **Sessions** gain a Computer filter. A session open elsewhere says "running on" with that computer's name.
- A chip in the top bar shows which computers were heard from recently.

![The Sessions page with a Computer column: sessions from this computer and from LAPTOP in one list, the remote ones with a Resume here button](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/sessions-computer.png)

## Resume here

With **Carry transcripts** on, a session from another computer can be read here and resumed with **Resume
here**, when this computer has the same repository and an account of that name for that tool. Otherwise the
row says why not.

Resuming is a fork: the conversation is copied, and the original on the other computer is never written.
Only the conversation comes across. Files changed since then do not, so pull the branch first.

## What leaves your computer

Nothing goes to a service of ours; there is none. A shared folder holds what you put there. A direct
connection is mutual TLS between paired computers. A hub stores ciphertext: it sees who the computers are
and how much each sent, never a request, a prompt or a transcript.

API keys stay on each computer unless you turn on **Sync API keys**. Then they travel sealed with a vault key
that you type on each computer: see [Sync API keys between your computers](https://github.com/abushanab-net/HarnessManager/wiki/Sync-API-keys-between-your-computers).

## From the command line

```sh
hrm sessions --group project --search migration
hrm computers status
hrm resume-here <computer>/<tool>/<account>/<id>
```
