Work rarely stays on one computer. A session starts on the workstation, continues on the laptop, and a week later
you look for "that conversation about the migration" without knowing which computer or which tool holds it. Every
tool keeps its history on the computer it ran on, in its own format.

Harness Manager already lists every tool's sessions in one place. With sync on, it does the same across your
computers: one list of sessions, one set of usage numbers, what's running where, and a session from another computer
that you can read, and often resume, on the one in front of you.

## Three ways to connect your computers

Everything starts on the **Computers** page: **Settings › Computers and sync**, or the computer name at the top left
› **Computers and sync…**.

![The menu under the computer name at the top left: Your computers, with this computer listed, then Pair a computer… and Computers and sync…](https://github.com/abushanab-net/HarnessManager/wiki/images/computers/computer-switcher.png)

| Way | Good for | How |
|---|---|---|
| **A shared folder** | Computers that already sync the same OneDrive, Google Drive, SMB share or NAS | **Choose a folder…** on each computer |
| **A hub you host** | Computers on different networks, without a VPN | A small service on a server of yours; everything reaches it sealed. See [Host your own hub](https://github.com/abushanab-net/HarnessManager/wiki/Host-your-own-hub) |
| **Directly** | Computers on one network or a VPN; changes arrive within seconds | **Pair a computer…** once, with a six-digit code |

**One way at a time, and every computer uses the same one.** Once you choose, the page shows only the way in use.
**Change how you sync…** offers the other two and says what stops. Nothing is lost when you switch: each computer's
history is the same journal on every transport. (Before 1.29.0 the direct connection could run beside a folder or a hub.)

![The Computers page on a hub: under How your computers sync only A hub you host, In use, with Change how you sync…, then the switches Carry transcripts, Share what runs here, Take messages from your other computers, and Sync API keys](https://github.com/abushanab-net/HarnessManager/wiki/images/computers/sync-card.png)

### The shared folder is encrypted

From 1.31.0 everything in a shared folder is sealed with your **recovery key**: sessions, usage, messages, backups and
archived sessions.

- **A new folder** is encrypted from the start.
- **A folder already in use** is encrypted by itself once every computer in it runs 1.31.0 or later. The Computers page
  names the ones still to update. What is there already is encrypted too, a file at a time.

Then, once:

1. On the computer that encrypted the folder, open **Computers** and press **Show the recovery key…**. Save it in your
   password manager. Without it, and without a computer that has it, nobody can read the folder.
2. On each of your other computers, open **Computers**, press **Enter the recovery key…** and paste it. Until then that
   computer stops syncing through the folder. It never writes readable files there instead.

Names of files and folders stay readable, an archived session's project among them. A folder can't be made readable
again, and your cloud service may keep earlier, readable versions of the files: delete those in its version history and
recycle bin. From the command line: `hrm computers encrypt`, `hrm ring show` and `hrm ring enter`.

### What travels

These switches decide it:

| Switch | What it does | Default |
|---|---|---|
| **Carry transcripts** | Shares this computer's session transcripts, so the others can read and resume them. A transcript over 20 MB is not carried, and this computer keeps at most 200 MB of them there, the oldest going first | On |
| **Share what runs here** | Tells the others every minute which sessions run here | On |
| **Take messages from your other computers** | Lets your other computers tell this computer's sessions something. A message never approves a permission | Off |
| **Sync API keys** | Sends API keys to your other computers, sealed with a vault key: see [Sync API keys between your computers](https://github.com/abushanab-net/HarnessManager/wiki/Sync-API-keys-between-your-computers) | Off |

### Pairing for the direct connection

Say WORKSTATION and LAPTOP are on the same home network, and neither uses a hub or a folder. On WORKSTATION press
**Pair a computer…**: a six-digit code shows, good for two minutes. On LAPTOP press **Pair a computer… › Enter a code**,
type it, and press **Pair**. For a computer on a VPN instead, also type the address shown under the code.

![The Pair a computer dialog on Show a code: the code 060 862, good for 1:59, the address to use from another network, and a notice that Windows Firewall blocks Harness Manager on this network, with Allow on this network…](https://github.com/abushanab-net/HarnessManager/wiki/images/computers/pair-code.png)

If Windows Firewall would block the other computer, the dialog says so. On a private network, **Allow on this
network…** adds a rule for Harness Manager after one Windows prompt.

## How it works underneath

Each computer publishes its usage, sessions, limit readings and tags as an append-only journal, and the others merge it
into their own database. Every request keeps its id and the cost it was valued at, so nothing is counted twice, and
logins never go in the journal.

![One journal per computer, merged everywhere: each computer appends to its own journal, publishes it through the transport (folder, direct connection or hub), and merges the others' into its database](https://github.com/abushanab-net/HarnessManager/wiki/images/computers/journal.png)

The Computers page lists every computer with its system, app version, when it was last seen, how it's reached
(**Through the folder**, **Through the hub**, **Direct connection**) and how many sessions run there. The **⋯** of a
computer has **Details…**, and **Forget…** for one you no longer use.

## What changes with sync on

- **Today** gets a switch at the top right: **All computers**, **This computer**, or one other computer by name.
  **Running now** says how many run here and how many elsewhere.
- **Sessions** gets a **Computer** filter and column. A session running on another computer says so: **Running on
  LAPTOP**.
- The computer name at the top left gets a dot per computer, dimmed when one hasn't been heard from for a few minutes.

![The Sessions page filtered to LAPTOP: one session, Rotate the staging certificates, Running on LAPTOP, with Follow and Open transcript in the pane beside it](https://github.com/abushanab-net/HarnessManager/wiki/images/computers/sessions-computer.png)

![Today with All computers chosen at the top right: Running now says 0 here and 1 on LAPTOP, and lists the session running on LAPTOP](https://github.com/abushanab-net/HarnessManager/wiki/images/computers/today-all-computers.png)

## Bring your accounts to a new computer

Sessions are half the story. A fresh laptop also needs your accounts. You don't have to add them again one by one:
on the computer that has them, **Accounts** asks you to **Choose which accounts your other computers may bring**.
Nothing is shared until you pick.

On the new computer, a banner on **Accounts** says how many accounts on your other computers are not here yet. Press
**Bring accounts…**, tick the ones you want, and press **Bring the ticked ones**.

![The Bring your accounts dialog: notebook-work from NOTEBOOK, a Claude Code account not logged in there, and an MCP server whose keys stay empty here because key sync is off](https://github.com/abushanab-net/HarnessManager/wiki/images/computers/bring-accounts.png)

A brought account arrives without its login. Logins are tokens the tools refresh and can tie to one machine, so they
never travel. **Log in to each** follows, with a **Log in** button for every account that needs one:

![The Log in to each dialog: one account brought, notebook-work with its Log in button, and a note that the MCP server notebook-fs needs its keys filled in under Library › MCP servers because they did not travel](https://github.com/abushanab-net/HarnessManager/wiki/images/computers/log-in-to-each.png)

An account's API key comes along only with **Sync API keys** on, on both computers. A hub carries accounts from
release 1.18 on.

## Resume here

A session from another computer can be read here, and continued with **Resume here**, when **Carry transcripts** is
on where it ran. Say you ran a Claude Code session on LAPTOP on the train, and now you're at WORKSTATION: open the session, press
**Resume here**, and it continues in a new terminal on this computer.

![The Sessions page with a LAPTOP session selected, A project only the laptop has, and Resume here and Open transcript at the top of its pane](https://github.com/abushanab-net/HarnessManager/wiki/images/computers/resume-here.png)

The dialog shows where it last ran and the folder it opens in: this computer's clone of the same repository, or one
you choose with **Change…**. It opens as a new session that continues from the other computer's transcript; the copy
there stays as it is. Only the conversation comes across. Files changed since, attachments and running shells do not,
so pull the branch first.

When a session can't be resumed here, the row says why: the project is **not cloned here**, there is **no account**
of that name for that tool on this computer, it's still **running on** the other computer, or the tool can't resume
elsewhere.

## What leaves your computer

There's no service of ours in the middle; there is none. A shared folder holds files encrypted with your
recovery key; only their names can be read. A direct connection is mutual TLS between paired computers. A hub stores what it cannot read: it sees the computers'
names, the folders of their projects, and how much each sent, never a request, a prompt or a transcript. The details,
and how to run one, are on [Host your own hub](https://github.com/abushanab-net/HarnessManager/wiki/Host-your-own-hub).

API keys stay on each computer unless you turn on **Sync API keys**. Then they travel sealed with a vault key. A computer
you approve on your hub gets it with the approval; on any other you type it.

One limit to know: a message to a session on another computer (Tell, or a session of the same family) arrives within
seconds through the hub or a direct connection, but through a folder it takes up to a minute. The app has to run on both
computers. More on messages in
[Sessions that talk to each other](https://github.com/abushanab-net/HarnessManager/wiki/Sessions-that-talk-to-each-other).

## From the command line

```sh
hrm sessions --group project --search migration
hrm computers status                      # this computer, the last round and the others
hrm computers now                         # publish and merge now
hrm computers pair                        # show a code; on the other computer: hrm computers join <code>
hrm computers accounts offered            # what your other computers share that isn't here
hrm computers accounts bring work-max     # bring it; then log in to it here
hrm resume-here LAPTOP/claude/work-max/<session id>
```
