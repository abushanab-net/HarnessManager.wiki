You start a long Claude Code session, go to make coffee, and come back twenty minutes later to find it stopped
after two minutes, waiting for you to pick between two options. A paired phone fixes that: it shows your accounts
and sessions, tells you a request is waiting, and, if you allow it, lets you answer from wherever you are.

The phone is a companion to the Harness Manager app on your computer. It is never a full peer like your other
computers: it gets no recovery key and no admin token, it sees only what you grant it, and you can take its access
away at any time. The phone app itself lives in its own repository; Android builds come with each
[release](https://github.com/abushanab-net/HarnessManager/releases). This page covers what the computer side
shows and does.

## Pair a phone

The phone has to reach the computer: the same network, or a VPN both are on. The Harness Manager app has to be
running on the computer (in the tray is fine).

1. On the computer, open **Computers** (from **Settings › Computers and sync**, or the top bar) and click **Pair a
   phone…**.
2. A QR code and a six-digit code appear, with the address to type. The code is open for 2 minutes and allows 3
   tries.
3. On the phone, open Harness Manager › **Pair with a computer**, and scan the code, or type the six digits and
   the address.
4. Back on the computer, the dialog shows the phone's name and three words. Check that the phone shows **the same
   three words**. That's how you know you are pairing with your phone and not someone else's.
5. Tick what the phone may do (below) and click **Approve**. **Refuse** sends it away with nothing.

![The Pair a phone dialog: on the left the QR code marked "Code used", the code 481 920 and the address; on the right "iPhone 17 wants access", the three words amber, otter, nine, and the Summaries, Transcripts and Control boxes with Refuse and Approve buttons](https://github.com/abushanab-net/HarnessManager/wiki/images/phone/pair-approve.png)

If the two minutes run out, the dialog says "The code expired. Nothing was paired." Click **Show a new code**.

On Windows, the firewall may block the phone from reaching the app. The dialog says so under the code: "Windows
Firewall blocks Harness Manager on this network". Click **Allow on this network…**, accept the one Windows prompt,
and it adds a rule for Harness Manager on Private networks only. If Windows treats your home network as Public,
the dialog asks you to set it to Private in Windows Settings › Network & internet first, then show a new code.

![The Pair a phone dialog with a yellow note under the code: "Windows Firewall blocks Harness Manager on this network, so a phone or another computer cannot reach it", and an "Allow on this network…" button](https://github.com/abushanab-net/HarnessManager/wiki/images/phone/pair-firewall.png)

## What the phone may see and do

Each phone has three grants. You set them when you approve it and can change them later in the **Phones** list;
a change reaches the phone at its next request.

| Grant | The phone sees or does | Default |
|---|---|---|
| **Summaries** | Your accounts' limits and usage, your sessions, and that a request is waiting. Not what the request asks, and not a session's title. | On |
| **Transcripts** | What each session said and did, and what a request asks. | On |
| **Control** | Answers requests. It needs **Transcripts** too, because a phone answers only what it can read. | Off unless you tick it |

![The Computers page with the Phones list: iPhone 17, direct, last seen now, with Summaries, Transcripts and Control all on; Pixel 9, through your hub, last seen 3 days ago, with only Summaries on; each with a Revoke… link](https://github.com/abushanab-net/HarnessManager/wiki/images/phone/phones-list.png)

The list shows how each phone is reached (**direct** while it is connected), when it was last seen, and when it
was paired. A reasonable setup for a phone you carry everywhere: Summaries and Transcripts on, Control on only if
you actually want to approve things from it.

## Answer a request from the phone

A request is a Claude Code session, started from Harness Manager, stopping to ask you something: permission to
run a command, or a question with options. On the computer it leads Today and shows on the session's row.

![Today with a request at the top: "Waiting for you, 1 m", "Wants to use Bash", the command npm test, and the buttons Approve once and Deny](https://github.com/abushanab-net/HarnessManager/wiki/images/phone/request-on-today.png)

A phone with Control and Transcripts gets the same request: approve or deny a permission, or answer a question,
including your own words where the question allows them. It can answer while the request is open, up to five
minutes after it opened. After that only the terminal on the computer answers it. While such a phone is paired, a
session's question also waits 60 seconds (instead of 15) for an answer from the app or the phone before the
terminal shows it, which gives you time to unlock the phone.

Whoever answers first wins. If you answered in the terminal a second before you tapped on the phone, the phone is
told the request was already handled, and nothing happens twice.

Sessions start with **Skip permission prompts** on by default (see
[Pick up where you left off](https://github.com/abushanab-net/HarnessManager/wiki/Pick-up-where-you-left-off)), so
Claude Code doesn't ask before each command and what reaches the phone is mostly questions. If you want to approve
commands from the phone, turn that setting off.

The Control grant's description says "reply and Stop" too, but the computer refuses both from a phone for now:
"Reply and Stop from a phone are not available yet". Today a phone answers requests only.

## Revoke a phone

Lost the phone, or replaced it? Click **Revoke…** on its row. Harness Manager cuts its open connections, refuses
its certificate from then on, deletes its token and mailbox on your hub if it used one, and removes its push handle.
A dialog says which of those were confirmed.

![The "Pixel 9 is revoked" dialog: its open connections cut, confirmed; its hub token and mailbox deleted, not confirmed; its push handle removed from the relay, not used yet](https://github.com/abushanab-net/HarnessManager/wiki/images/phone/revoked.png)

"Not confirmed" means that part hasn't answered yet, and Harness Manager keeps trying. The revoked phone stays in
the list for a week, marked **Revoked**, with the same three lines as they stand now. To use the phone again, pair
it again.

## What it does not do

- **The phone does not group sessions into families yet.** Every session is its own row on the phone, sub-agents
  included. The computer already sends what the phone needs; the phone app has yet to use it
  ([KL-10](https://github.com/abushanab-net/HarnessManager/wiki/Known-limits)).
- **Pairing through your hub is experimental and off by default,** even though the dialog mentions it. Pair over your
  network or VPN, or turn it on with `hrm settings phones_via_hub true`.

## From the command line

```sh
hrm phones pair                             # a QR code and six digits, then the three words to approve
hrm phones pair --host WORKSTATION.vpn      # put a VPN name or address in the code
hrm phones list                             # platform, route, last seen, grants
hrm phones grants "Pixel 9" --control off
hrm phones revoke "Pixel 9"
```
