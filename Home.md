# Harness Manager

**One window, and one command line, for every AI coding tool and every account you run.**

Most of us stopped using one coding agent with one login a while ago. There is a work subscription and a
personal one, an API key for the heavy days, Codex next to Claude Code, and a second computer. Each tool keeps
its own login, its own usage numbers and its own history, so simple questions get surprisingly hard. Which
account still has room this week? When does the limit free up? Where did last week's tokens go, and on which
project? And the session from Tuesday, was it on the laptop or the workstation?

Harness Manager answers those questions from the files your tools already write. It runs Claude Code, Codex,
OpenCode, Antigravity, Pi and Oh My Pi under several accounts side by side, each in its own folder, and reads
their limits, usage and sessions into one place. Nothing goes to a service of ours, because there isn't one:
the data stays on your computers, and on a hub only if you host one yourself.

![The Today page with sample data: what waits for you, the sessions running now, the resets of the week and, on the right, which account to start next with the reason](https://github.com/abushanab-net/HarnessManager/wiki/images/home/today.png)

## Find your way around

The window has six places on the left, and two more on the top bar:

| Place | What it is for |
|---|---|
| **Today** | What waits for you (a permission, a question), what runs now, what resets this week, and which account to start next |
| **Usage** | Tokens and list-price cost over 7, 14 or 30 days or all time, per account, model, project or computer |
| **Sessions** | Every tool's sessions in one list: read them, search inside them, resume them, tell them something |
| **Projects** | Each repository you work in, with its sessions and what it used, across accounts and computers |
| **Accounts** | Every login with its limits, when it resets, and what to expect before then |
| **Library** | Apps (your tools and their versions), Connections (API keys, your own servers and routing), MCP servers, skills and system prompts |
| **Computers** (top bar) | Your other computers: a shared folder, a direct connection or a hub of your own |
| **Settings** (bottom left) | How it looks, what it checks, backups, the CLI reference |

## Real-life setups

Most people arrive with one of these situations. Each row points to the guide that walks through it.

| Your situation | Start here |
|---|---|
| A work Max plan and a personal Pro plan, and you never know which one has room | [Track your accounts](https://github.com/abushanab-net/HarnessManager/wiki/Track-your-accounts), then [Monitor utilization](https://github.com/abushanab-net/HarnessManager/wiki/Monitor-utilization) |
| Your week runs out in the middle of a refactor and you want to carry on with the other plan, or in Codex | [Pick up where you left off](https://github.com/abushanab-net/HarnessManager/wiki/Pick-up-where-you-left-off) |
| A session that hits its account's limit should reopen under your next account by itself | [Switch account at a limit](https://github.com/abushanab-net/HarnessManager/wiki/Switch-account-at-a-limit) |
| Two VS Code windows should use two different accounts | [Open in VS Code](https://github.com/abushanab-net/HarnessManager/wiki/Open-in-VS-Code) |
| Your manager asks what `shop-api` cost this month, and on which accounts | [Project cost breakdown](https://github.com/abushanab-net/HarnessManager/wiki/Project-cost-breakdown) and the per-project part of [Monitor utilization](https://github.com/abushanab-net/HarnessManager/wiki/Monitor-utilization#utilization-per-project) |
| The company gives you an API key with a daily budget, for Claude Code or Codex | [Routing recipes](https://github.com/abushanab-net/HarnessManager/wiki/Routing-recipes) |
| Claude Code should keep working when one provider has an outage | [Failover routes](https://github.com/abushanab-net/HarnessManager/wiki/Routing-failover-routes) |
| You want the models of two providers in one list | [Aggregate routes](https://github.com/abushanab-net/HarnessManager/wiki/Routing-aggregate-routes) |
| You run your own model gateway and want Claude Code and Codex on it | [Your own model gateway](https://github.com/abushanab-net/HarnessManager/wiki/Claude-Code-and-Codex-on-your-own-model-gateway) |
| A workstation at home and a laptop on the road, and you want one history | [Sessions across your computers](https://github.com/abushanab-net/HarnessManager/wiki/Sessions-across-your-computers) |
| Your computers are on different networks and there is no VPN between them | [Host your own hub](https://github.com/abushanab-net/HarnessManager/wiki/Host-your-own-hub) |
| A lead session should hand a review to a Codex session and get the answer back | [Sessions that talk to each other](https://github.com/abushanab-net/HarnessManager/wiki/Sessions-that-talk-to-each-other) |
| You want to answer a tool's permission request from your phone | [Your phone](https://github.com/abushanab-net/HarnessManager/wiki/Your-phone) |
| The same MCP servers and skills in every tool, without copying config files | [Share MCP servers, skills and prompts](https://github.com/abushanab-net/HarnessManager/wiki/Share-MCP-servers-skills-and-prompts) |
| You live in the terminal | [Work from the command line](https://github.com/abushanab-net/HarnessManager/wiki/Work-from-the-command-line) |

## Get started

1. Download the installer from the [latest release](https://github.com/abushanab-net/HarnessManager/releases/latest).
   Windows 10/11 is the primary platform; macOS and Linux builds exist and are less tested.
2. Start Harness Manager. It adds a main account for each tool it finds installed.
3. Open **Accounts** and press **Add account** for every other login you use. Each account gets its own folder,
   so two logins of the same tool can run at the same time.
4. Start a session from **Today** or with **New session** at the top right. The app shows which account it
   recommends and why; you can always pick another.

The app updates itself, and installs only updates signed by the release key. The screenshots in these guides
show sample data: made-up accounts, projects, computers and numbers.

## What it does not do

- It does not raise or work around any plan limit. It shows where the room is and starts the account you
  choose.
- Costs are valued at API list prices. For a subscription that is the value of what you used, not a bill.
- What each tool supports differs. The [table in the README](https://github.com/abushanab-net/HarnessManager#supported-tools)
  says which tool has limits and API-key accounts; [Routing](https://github.com/abushanab-net/HarnessManager/wiki/Routing)
  says which can be routed.
- What it does not do yet, or cannot do, is listed with the reason and a workaround in
  [Known limits](https://github.com/abushanab-net/HarnessManager/wiki/Known-limits).
