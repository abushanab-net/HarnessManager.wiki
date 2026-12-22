A coding tool keeps one login per settings folder. Let's take a simple case: you have a work Max plan, a
personal Pro plan, and an API key the team pays for. With the tool alone, switching means logging out and in
again, two of them cannot run at the same time, and after a week nobody remembers which terminal runs on which
login, or whose limit is about to run out.

Harness Manager gives every account a folder of its own. The accounts run side by side, nothing global
changes, and each one keeps its own login, its own history and its own usage numbers. The **Accounts** page
then answers the question you actually have before you start work: which of them has room, and until when.

![The Accounts page ordered by Soonest: eight sample accounts, each with its limit meters, a countdown to its weekly reset, a state word such as Has room, Used up, Login expired, No plan limits or Pay per use, and a Start or Log in button](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/accounts.png)

## Read the Accounts page

Each row is one account: its name, plan and login, its limits as small meters (week, a model's own limit,
5 hours), the time to its weekly reset, a word for its state with one sentence of **What to expect** under it,
and one button for what it needs now (**Start**, or **Log in**). Everything else is in the **⋯** menu.

Two orders at the top right:

- **By tool** groups the accounts under Claude Code, Codex, OpenCode, Antigravity, Pi and Oh My Pi, with each
  group's next reset and its tokens and cost for the last 7 days.
- **Soonest** puts every account in one list, the next weekly reset first. That is the order to work in: an
  allowance that resets tomorrow is worth spending today, because unused room does not carry over.

The state word tells you what to expect:

| Word | What it means |
|---|---|
| **Has room** | Every limit has a quarter or more left, and at this pace it lasts until its reset. |
| **Running low** | A limit has less than 25% left. |
| **Running out** | At the pace of this window it runs out before its reset. The sentence says when, with ≈ because it is an estimate. |
| **Used up** (or **Sonnet used up**) | Nothing left until the reset, and the sentence says when it is back. A model's own limit can be used up while the other models still answer. |
| **Login expired** / **Not logged in** | Log in again; until then the limits cannot be read. |
| **Pay per use** | An API-key or routed account: billed per token, no plan limit. The row shows today's spend at list prices. |
| **No plan limits** | The tool has no plan limits to read (OpenCode, Pi, Oh My Pi): tokens and cost only. |
| **Not read** | The limits show up after the account runs on this computer, or after **Refresh limits** in the ⋯ menu. |

In the example, the work Max plan reads **Has room** with 41% of its week left and a reset on Thursday, the
personal Pro plan reads **Running low**, and the team key reads **Pay per use** with "≈ $4.20 today". You
start the work account, and keep the key for the day both plans are full.

The page title counts how many accounts are ready and how many need a login, and the badge on **Accounts** in
the rail counts the accounts that need attention.

## Add an account

1. Open **Accounts** and press **Add account**.
2. Pick the tool.
3. Choose how it connects:
   - **Sign in** with the plan you pay for, such as "Sign in with your Claude plan". You can type the **Expected
     email**: when the browser signs in as someone else, Harness Manager asks whether to keep that one or sign in
     again.
   - **Use an API key**: pay per use, with a key you saved before or a new one. The key is kept in the system's
     credential store.
   - **Use my own server**: a model running on your computer or network. Type its address; Harness Manager asks it
     for its models, and for a key only when the server wants one.

   Antigravity works with its sign-in only, so it shows just that choice.
4. Keep the **Account name** that is filled in, or type your own. It becomes the folder: `work-max` creates
   `~\.claude-work-max`.
5. Press **Continue to sign-in**, or **Test and add** for a key or a server. Claude Code signs in inside the app;
   the other tools open their own sign-in in a terminal. A key or server that fails its test adds nothing.

![Step 2 of Add account for Claude Code: Sign in with your Claude plan is chosen, with the expected email typed, above Use an API key and Use my own server, and the account name work-max](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/add-account.png)

A sign-in you cancel can be tried again, finished later, or the new account removed. The
[routing recipes](https://github.com/abushanab-net/HarnessManager/wiki/Routing-recipes) show common setups with keys. This dialog is new in version 1.27.0.

A new Claude Code account follows the main profile for CLAUDE.md, rules, skills, plugins and MCP servers, and
keeps its own login, history and usage. **Advanced** in the dialog shows the `hrm add` command that does the same.

## Rename an account

**⋯ → Rename** changes how the account is shown everywhere in the app. Its folder and the name the command
line uses stay as they were, so `hrm run work-max` keeps working after you call it "Work (Max)".

## Start an account

- **Start** opens a terminal as that account. In the example, Start on the work row opens Claude Code signed
  in as the work login, while the personal one keeps running in another window.
- **Start in a folder...** (at the top of the page, on an account's page, or in its ⋯ menu) picks the
  project first. You choose the account, a recent folder or **Choose folder...**, and optionally **Skip
  permission prompts** (Claude Code then runs commands and edits files without asking, so only for folders you
  trust) and **Extra arguments** for this terminal only, such as `--model opus`.
- `Ctrl K` opens the command palette. Type a few letters of an account's name and press Enter to start it.

![The Start in a folder dialog for claude-main: the account, the project folder platform-gitops, Skip permission prompts ticked, extra arguments, and Open terminal](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/start-in-folder.png)

## One account up close

A click on a row opens it in a pane on the right: why it is the one to use next (when it is), Start and
Start in folder, its limits with their reset times, its reset runway, its last 7 days and its recent sessions.
The name opens the account's own page with four tabs (**Overview**, **Sessions**, **Projects**, **Settings**).

![The Accounts page with codex-main selected: the pane on the right says Use next, most room among your Codex accounts, and shows its week limit at 79% left, the reset runway to Thursday 23:56, 980 tokens in the last 7 days and its recent sessions](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/account-detail.png)

The Overview of the account page opens with the week: how long until it resets, the day of the window you
are on, and a runway per weekly limit from now to seven days ahead with the forecast drawn on it. Below that:
tokens and cost for 7 days, the busiest project, the **Limits** card, the login and folder, tokens per day for
30 days and the split by model.

For a Claude or Codex subscription the Limits card also says what the vendor reported about saved or banked
resets, the grant's expiry and usage credits, each with where it was read and how old it is, and links to the
vendor's usage page.

![The Limits card of a Claude account: Week 88% left, resets Friday 00:06, and below it Saved resets, Grant expiry, Usage credits and Prepaid balance, each read from Claude's cache just now, with Open Usage page and Manage usage credits](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/account-limits.png)

Usage credits can cost money: the card says so, and any charge is confirmed with the vendor, not in Harness
Manager.

## When each account resets

The **Week resets** column shows, for every account, the time left until its weekly limit resets, the day and
hour, and a small lane of the week with a tick at the reset. The same countdown is on **Today**, in **Resets
this week**, and on the account's page. An account that resets in less than a day is marked, so "use this one
first" is visible without reading numbers.

## Claude limits that stay fresh

By default the Claude limits are the numbers Claude Code saved on its last run, so they are as fresh as that
run. A Claude subscription whose limits were read more than an hour ago gets a tag such as **limits 3 h old**:
use on claude.ai or on another computer is not in them yet.

Turn on **Settings → Limits → Live Claude limits** to keep them current. When the saved numbers are more than
10 minutes old, Harness Manager asks Anthropic for current ones with the login Claude Code saved. When that
login has expired, it runs Claude Code's local `/usage` once, which spends nothing and keeps no session, and
Claude Code renews the login itself. It never copies the login and never reads conversations. **⋯ → Refresh
limits** reads one account now.

## The same name on two computers

Your WORKSTATION and your LAPTOP both have a Claude account called `main`. On the workstation it is the work
login; on the laptop it is your personal one. With sync on, both computers' limit readings arrive under the
same name.

Since 1.22.1 the running-out forecast reads one login only: the one this computer read last. Before, a
personal plan used up on the laptop could make the work account on the workstation say **Running out**. Now
each computer's forecast follows the login it actually has. To avoid the confusion altogether, give the two
accounts different names.

## Good to know

- Logins never travel with an account. An account brought from another computer starts "not logged in here",
  and you log in on each computer. Tokens a tool refreshes can be tied to one machine, and copying them can
  sign one of the two computers out
  ([KL-16](https://github.com/abushanab-net/HarnessManager/wiki/Known-limits)).
- Antigravity keeps one login per computer. Starting another Antigravity account swaps the saved login, on
  Windows only.
- An API key is kept in the system's credential store. Only the process you start receives it.
- **⋯ → Remove account…** removes it from Harness Manager. Its folder stays unless you choose to delete it.

## From the command line

```sh
hrm list                                       # every account: plan, 5-hour and weekly use, tokens, open consoles
hrm add work-max --email alex@example.com      # a Claude Code subscription; signs in
hrm add personal-codex --harness codex
hrm add team-ci --api-key                      # asks for the key
hrm show work-max                              # one account: folder, login, plan, each limit and its reset
hrm run work-max                               # the tool as that account, in this console
hrm start work-max --cwd D:\Projects\shop-api  # in a new terminal, in that folder
```
