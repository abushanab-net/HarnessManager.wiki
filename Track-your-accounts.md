A coding tool keeps one login per settings folder. With a work subscription, a personal one and an API key,
switching means logging out and in again, and two accounts cannot run at the same time. After a week of
that, nobody remembers which login a terminal is using.

Harness Manager gives every account a folder of its own. The accounts run side by side, nothing global
changes, and each one keeps its own login, history and usage numbers.

![The Accounts page: every account grouped by tool, with its plan, its limits and a Start button](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/accounts.png)

## What you get

- **Every account on one page**, grouped by tool, with its plan, its limits and what runs in it now.
- **Parallel work.** A work account in one terminal and a personal one in another, with no logout between.
- **Three kinds of account.** A subscription login, an API key, or a routed account that goes through the
  local router to a provider of your choice.
- **A wrong login is noticed.** Give an account its expected email and it is checked after every sign-in.

## Add an account

1. Open **Accounts** and press **Add account**.
2. Choose the tool, then the kind of account. The cards say what each tool supports.
3. Name it. The name becomes its folder, for example `~\.claude-work`.
4. Press **Create and log in**. Claude Code signs in inside the app; the other tools open their own sign-in
   in a terminal.

![The Add account dialog: the tool, the account kind, a name and the expected email](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/add-account.png)

## Work as an account

- **Start** opens a terminal as that account. **Start in a folder...** picks the project first.
- Double-click an account to open its page: an overview, its sessions, its projects and its settings.
- `Ctrl K` opens the command palette. Type a few letters of an account's name and press Enter to start it.

![An account's page with its limits, its recent sessions and the Start buttons](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/account-detail.png)

## Good to know

- Antigravity keeps one login per computer. Starting another Antigravity account swaps the saved login, on
  Windows only.
- An API key is kept in the system's credential store. Only the process you start receives it.
- Removing an account keeps its folder unless you choose to delete it.

## From the command line

```sh
hrm list                                  # every account with plan, limits and open consoles
hrm add work --email you@company.com      # a Claude Code account, signs in
hrm add codex-personal --harness codex
hrm run work                              # the tool as that account, in this console
```
