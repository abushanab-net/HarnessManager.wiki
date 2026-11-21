If you live in a terminal, opening a window to choose an account is one step too many. The `hrm` command
runs the same operations as the app, from the same core, so the choice of account and the look at the
limits fit into the shell you already have open.

The point is simple: a plan you pay for is worth most when its limits are used and not hit by surprise.
That needs two facts before every session, which account has room and when the others reset.

## See where the room is

```sh
hrm list --refresh
```

```text
ACCOUNT                  TOOL         PLAN             5-HOUR     WEEK TOKENS 7D  OPEN
claude-main              Claude Code  Max 5x              12%      22%    230.3k     0
codex-main               Codex        ChatGPT Pro           -      38%     5.08M     0
work-max                 Claude Code  Max 20x             64%      59%    322.9k     0
client-acme              Claude Code  Max 5x               0%      91%    321.9k     0
team-ci                  Claude Code  API key               -        -    244.0k     0
```

One line per account: its tool, its plan, how much of the 5-hour and the weekly limit is **used**, the
tokens of the last seven days and how many consoles it has open. The output above is from sample accounts. `hrm quota <account>` shows one account's limits
in detail; `--live` asks the vendor now (Claude Code and Antigravity).

## Start the account you chose

```sh
hrm run work                          # here, in this console
hrm run work -- --resume              # everything after -- goes to the tool
hrm start personal --cwd ~/code/api   # in a new terminal, in that folder
```

The tool starts with that account's folder and login. Your other consoles keep the account they were
started with.

## A working rhythm

1. Before a long task, run `hrm list`. Start the account whose weekly limit resets soonest and still has
   room; unused allowance does not carry over.
2. When the 5-hour window of one account fills, start the next one in the same folder and continue there.
3. Keep the API-key account for the days when every subscription is full. A routed account can carry a
   daily spend cap, so that fallback has a ceiling.

## Scripts

Commands that print data take `--json`:

```sh
hrm list --json
hrm quota work --json
```

That is enough for a prompt segment that shows the weekly use of the current account, or for a script that
picks the account with the most room.

## Let the agent know

A switch on **System prompts** (or `hrm settings agent_hint true`) adds a short block to every account's
prompt file. It tells the agent how to read `hrm list`, and that it may use another account only when you
allow it. The block sits between Harness Manager's own marks, and switching it off removes it again. Your
own text is never changed.

This is the whole block:

```markdown
<!-- hrm:accounts:start -->
<!-- Written by Harness Manager; `hrm settings agent_hint false` removes it. -->
## Accounts (Harness Manager)
- When asked which account has room, run `hrm list --refresh --json` and compare the limit windows for the requested tool. The percentages are the share used, not left, and a missing limit means unknown, not free.
- Run work under another account only when the user has authorized that account for the task. See `hrm help run` for how to invoke it.
<!-- hrm:accounts:end -->
```

## More

`hrm help <command>` shows each command's options. The full list is in the [README](https://github.com/abushanab-net/HarnessManager#command-line), and in
the app under **CLI reference**.
