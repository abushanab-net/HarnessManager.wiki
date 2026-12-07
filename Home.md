# Harness Manager

**One window, and one command line, for every AI coding tool and every account you run.**

Most of us no longer use one coding agent with one login. There is a work subscription and a personal one,
an API key for the heavy days, Codex next to Claude Code, and a second computer. Each tool keeps its own
login, its own usage numbers and its own history, so simple questions get hard to answer. Which account
still has room? When does the weekly limit free up? Where did last week's tokens go, and on which project?

Harness Manager answers those questions from the files your tools already write. It runs Claude Code, Codex,
OpenCode, Antigravity, Pi and Oh My Pi under several accounts side by side, each in its own folder, and
reads their limits, usage and sessions into one place. Nothing is uploaded: the data stays on your
computers.

![The Overview page with sample data: which account to use next, the accounts that need attention, the sessions running now, and every account's limits on one line](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/overview.png)

## What you can do with it

| You want to | Guide |
|---|---|
| Keep work, personal and API-key accounts apart, and run them at the same time | [Track your accounts](https://github.com/abushanab-net/HarnessManager/wiki/Track-your-accounts) |
| See how much of each limit is used and when it frees up | [Monitor utilization](https://github.com/abushanab-net/HarnessManager/wiki/Monitor-utilization) |
| Start the right account from a terminal, before a limit stops you | [Work from the command line](https://github.com/abushanab-net/HarnessManager/wiki/Work-from-the-command-line) |
| Run Claude Code or Codex against models you host yourself | [Claude Code and Codex on your own model gateway](https://github.com/abushanab-net/HarnessManager/wiki/Claude-Code-and-Codex-on-your-own-model-gateway) |
| Send pay-per-use accounts to other providers, with a fallback when one fails or one model list across them | [Routing: the local router](https://github.com/abushanab-net/HarnessManager/wiki/Routing) |
| Read and resume sessions from every computer you work on | [Sessions across your computers](https://github.com/abushanab-net/HarnessManager/wiki/Sessions-across-your-computers) |
| Save an API key once and have it on your other computers | [Sync API keys between your computers](https://github.com/abushanab-net/HarnessManager/wiki/Sync-API-keys-between-your-computers) |
| Know which tool is outdated, and update it | [Keep your tools up to date](https://github.com/abushanab-net/HarnessManager/wiki/Keep-your-tools-up-to-date) |
| Know what each project cost | [Project cost breakdown](https://github.com/abushanab-net/HarnessManager/wiki/Project-cost-breakdown) |

## Get started

1. Download the installer from the [latest release](https://github.com/abushanab-net/HarnessManager/releases/latest). Windows 10/11 is the primary
   platform; macOS and Linux builds exist and are less tested.
2. Start Harness Manager. It adds a main account for each tool it finds installed.
3. Open **Accounts** and press **Add account** for every other login you use.

The app updates itself, and installs only updates signed by the release key.

The screenshots in these guides show sample data: made-up accounts, projects and numbers.

## What it does not do

- It does not raise or work around any plan limit. It shows where the room is and starts the account you
  choose.
- Costs are valued at API list prices. For a subscription that is the value of what you used, not a bill.
- What each tool supports differs. The [table in the README](https://github.com/abushanab-net/HarnessManager#supported-tools) says which tool has limits
  and API-key accounts; [Routing](https://github.com/abushanab-net/HarnessManager/wiki/Routing#which-tools-can-be-routed) says which can be routed.
- What it does not do yet, or cannot do, is listed with the reason and a workaround in [Known limits](https://github.com/abushanab-net/HarnessManager/wiki/Known-limits).
