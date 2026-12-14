A subscription has two limits that matter while you work: a 5-hour window and a weekly one, and some plans add
a weekly limit of their own for one model. Each tool shows its own, for the account signed in at that moment.
With three accounts on two tools, that is six or more numbers in as many places, and you usually learn about a
limit when a session stops in the middle of a task.

Harness Manager reads the limits of every account, says which one runs out before its reset, and counts where
the tokens went: per day, per account, per model and per project. This page walks through where each of those
answers lives.

## Today: what needs you now

**Today** is the first page in the rail. It answers three things in one sentence at the top, in this order:
a session waiting for your answer, an account that will run out before its reset, or, when neither, what is
running.

![Today on WORKSTATION: one session is waiting for an answer in billing-api with four answer buttons; the totals say 1 waiting, 4 running, 48.20M tokens today at about $61.40 list price; Resets this week shows a lane per account, work-max in orange because it runs out before Thursday; the New session panel recommends agy-main](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/today.png)

- **Waiting for you.** A session that stopped for a permission or a question shows here, with the answers it
  offers. You answer from here or from its terminal; the first answer wins.
- **The totals** beside the greeting: how many sessions wait for you, how many run now, and the tokens of the
  range with their cost at list prices and the share read from cache. **Today ▾** switches the range to 7 days,
  30 days or all time; with sync on, **All computers ▾** narrows it to one computer.
- **Needs attention.** One entry per account with a limit used up or on pace to run out, or a login to renew,
  then a paused provider or a tool with an update. Each entry has the one button that deals with it.
- **Resets this week.** One lane per account from now to seven days ahead, ending at its weekly reset. Green
  is room until the tick, orange is the forecast to run out first, striped is nothing left until the reset. The
  header names the next reset ("Next: codex-main in 1 h 02 m").
- **Running now** and **Pick up where you left off**: the open sessions, here and on your other computers,
  and the recent ones to resume.
- **New session** on the right: every account with its meters, and the recommended one (the most room, or
  with **5h first** the 5-hour window that resets soonest) with the reason in a sentence.

In the screenshot, the work Max account has 41% of its week left, but at the pace of the last days it runs
out more than a day before Thursday's reset. That is what the orange lane says, and why the recommendation is
another account.

## Limits on the Accounts page

The [Accounts](https://github.com/abushanab-net/HarnessManager/wiki/Track-your-accounts) page draws each limit
as a row of cells that fill with what is left. Striped cells mean under half left, outlined ones mean used up.
Under **What to expect** one sentence says what happens at this pace:

- "Lasts until its reset, Thu 18:56" (hover for about how much will be left then),
- "≈ On pace to run out today 21:40, 1 d 6 h before its reset",
- "Back today 01:04" for a limit used up,
- "Sonnet is back today 03:01; the other models have room" when only a model's own limit is used up.

The **% left ▾** switch on Today shows the share used instead of the share left, everywhere.

![The Accounts page ordered by Soonest, with each account's week, model and 5-hour meters, the countdown to its weekly reset and its state word](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/accounts.png)

## How the forecast works

"On pace to run out" is not a guess about your habits. It is a straight line through the readings of the
current window.

![A flow from a limit reading to the warning: each reading gives the bar what is left; the readings of the same login in the current window give a pace; when that pace passes 100% before the reset the account shows Running out, in Needs attention and on Today, otherwise it lasts until its reset](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/limit-reading-flow.png)

1. Every time Harness Manager reads a limit, it keeps the reading: the share used, the reset time and the login.
2. For each limit it takes the readings of the window that is open now (the ones with the same reset time)
   from the same login, and compares the first with the latest.
3. If they are at least 10 minutes apart and the use went up, that gives a pace in percent per hour. The pace
   carried forward to the reset gives the level at the reset.
4. If that level passes 100%, the moment it crosses is the "runs out" time, and the account shows **Running
   out** with that time, enters **Needs attention**, and gets an orange lane on Today. If not, it "lasts until
   its reset", and the hover says about how much will be left.

A few consequences worth knowing. A window with one reading, or readings minutes apart, has no forecast yet.
A quiet hour after a busy morning lowers the pace, because the line runs from the window's first reading.
And since 1.22.1 the readings of another login under the same account name (another computer's account
called `main`, for example) are left out, so a used-up account elsewhere no longer makes this one look like it
is running out.

## Usage: where the tokens went

**Usage** is the second page in the rail. It shows the tokens of a period with their cost at API list prices,
the share read from cache and the busiest day, a bar per day (per week or month for long periods), and three
breakdowns side by side: **By project**, **By account** and **By model**.

![The Usage page for 7 days: 3.2k tokens from Tuesday 8 to Monday 14 December, about $0.02 at list prices, 15% read from cache, a bar per day, and the shares by project, by account and by model](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/usage.png)

- **7 d**, **14 d**, **30 d** or **All**: all time is every day collected, drawn by week or month.
- With sync on, a computer menu shows the usage of every computer that syncs here, this computer only, or one
  other computer: "how much did the laptop use this month" is one click.
- A project in **By project** opens its sessions; an account in **By account** opens its page.
- **Export CSV** saves one line per account for the period.

A subscription is not billed per token, so the dollar figure is what the same use would cost at API list
prices: the number to hold against the plan's price. For an API key it is close to the bill.

## Utilization per project

Here is the question a team lead asks on Friday: how much did `shop-api` use this week, on which accounts and
models, and what would it cost at list prices? The work spread across a work Max plan, a personal Pro plan
and the team's API key, and across your WORKSTATION and LAPTOP.

1. **The total.** Open **Projects → All projects**, choose **7 d**, and sort by **Cost**. The `shop-api` row
   gives its share of all tokens, its cost at list prices, its tokens, its sessions with how many accounts
   ran them, a line of its days, and when it was last active. "94% priced" under the cost means some
   requests used a model without a list price, so the real figure is a little higher.
2. **Which accounts.** Open the project. Its head repeats the cost, tokens, sessions and accounts for the
   range, and the **Accounts** box lists each account with its number of sessions and their share. **Group by
   → Account** lists the sessions under each account, and the **Accounts** filter keeps only one.
3. **Which models.** Click a session: the inspector beside the list shows its account, tool, model, computer,
   tokens and the share read from cache.
4. **Tokens per account in this project.** Open an account's page, tab **Projects**: the tokens of each
   project that account worked on in the last 7 days.
5. **For a report**, the command line gives the same in JSON (below).

![Projects, All projects, all time on two computers: platform-gitops with 100% of the tokens, $0.03 at list prices, 94% priced, 5.3k tokens, 3 sessions on 2 accounts, and one session live](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/projects.png)

What it does not give you is one table of a project's cost split by account and model. The cost is per
project (and, on Usage, per account and per model across all projects); a session shows its model and tokens
but not its cost. The [Project cost breakdown](https://github.com/abushanab-net/HarnessManager/wiki/Project-cost-breakdown)
page has more on the Projects page itself.

## Without opening the window

Harness Manager closes to the tray. A click on the tray icon shows every account with its weekly meter or the
reason there is none, when its week resets, and the account to use next. A click on an account opens the
window at its page.

![The tray popup: Limits, 8 accounts; use next codex-main, week resets Thursday 23:56; codex-main with its week meter at 79% left, and the accounts that need a sign-in to read their limits](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/tray-popup.png)

## Where the numbers come from

| Tool | Limits |
|---|---|
| Claude Code | The numbers Claude Code saves on each run. With **Live Claude limits** on (Settings → Limits), they are asked from Anthropic with the saved login when they are more than 10 minutes old. |
| Codex | Its session logs. |
| Antigravity | Its own usage command, for the account signed in now. The other accounts keep their last reading. |
| OpenCode, Pi, Oh My Pi | No plan limits to read. Tokens and cost are counted. |

Usage and cached limits are read in the background every 5 minutes by default (**Settings → Limits →
Refresh**), and the ↻ at the top reads them at once. A reading is only as fresh as the last time the tool
wrote it: an account that has not run for a day shows its last known state, and a window whose reset has
passed shows as empty.

## From the command line

```sh
hrm list --refresh                          # every account with its 5-hour and weekly use (the share used)
hrm quota work-max --live                   # one account's limits, asked now (Claude and Antigravity)
hrm usage --days 7                          # tokens per account and day
hrm overview --days 7                       # cost at list prices, requests, tokens, cache hit rate
hrm projects list --days 7                  # each project: sessions, tokens, list-price cost, key
hrm sessions --project <key> --days 7 --group account --json   # its sessions per account, each with model and tokens
```
