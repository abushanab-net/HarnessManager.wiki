A subscription has two limits that matter while you work: a 5-hour window and a weekly one. Each tool shows
its own, for the account signed in at that moment. With three accounts on two tools, that is six numbers in
six places, and you usually learn about a limit when a session stops in the middle of a task.

Harness Manager reads the limits of every account and puts them on one line of time, so you see the limit
coming and know which account to move to.

![The Overview page: the account to use next, the accounts that need attention, and every account's limits from now to seven days ahead](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/overview.png)

## What the Overview tells you

- **Which account to use next.** The one with the most room, named at the top.
- **Which accounts need attention.** A limit close to full, a login that expired.
- **When each limit frees up.** One lane per account from now to seven days ahead, so "wait two hours" and
  "switch now" are easy to tell apart.
- **What runs now**, in which account and project.

## Limits and usage per account

The **Accounts** page shows each account's limits beside its tokens and cost for the last 7, 14 or 30 days.
Below the list, a panel splits the tokens per day, by account and by model, and **Export CSV** takes the
numbers to a spreadsheet.

![The Accounts page with limits: what is left of each account's 5-hour and weekly limit, when it resets, and the tokens and cost of the last 7 days](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/accounts.png)

![Tokens per day, by account and by model](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/usage.png)

Open an account to see its limits one by one, with the time each resets, and its tokens per day for the last
30 days.

![The page of one account: its limits with their reset times, tokens per day and the split by model](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/account-detail.png)

## Without opening the window

Harness Manager closes to the tray. A click on the tray icon shows every account's limit rings and the
account to use next.

## Where the numbers come from

| Tool | Limits |
|---|---|
| Claude Code | The numbers Claude Code saves. With live limits on, they are asked from the vendor with the saved login. |
| Codex | Its session logs. |
| Antigravity | Its own usage command, for the account signed in now. The other accounts keep their last reading. |
| OpenCode, Pi, Oh My Pi | No plan limits to read. Tokens and cost are counted. |

A reading is only as fresh as the last time the tool wrote it. An account that has not run for a day shows
its last known state, with its reset time.

## From the command line

```sh
hrm list --refresh          # every account with its 5-hour and weekly use
hrm quota work --live       # one account's limits, asked now
hrm usage --days 7          # tokens per account and day
```
