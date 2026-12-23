If you live in a terminal, opening a window to choose an account is one step too many. The `hrm` command runs
the same operations as the app, from the same core, so choosing an account, checking the limits, resuming a
session or nudging an agent fit into the shell you already have open.

The point is simple: a plan you pay for is worth most when its limits are used and not hit by surprise. That
needs two facts before every session, which account has room and when the others reset, and `hrm` gives both
in one line.

## See where the room is

```sh
hrm list --refresh
```

```text
ACCOUNT                  TOOL         PLAN             5-HOUR     WEEK TOKENS 7D  OPEN  CREDITS / RESETS
work-max                 Claude Code  Max 20x             36%      59%    322.9k     1  credits on, resets none reported at check
personal-pro             Claude Code  Pro                 12%      81%    230.3k     0  credits off, resets not reported
codex-main               Codex        ChatGPT Pro          8%      21%     5.08M     0  credits not reported, resets not reported
team-ci                  Claude Code  API key               -        -    244.0k     0
```

One line per account: its tool, its plan, how much of the 5-hour and the weekly limit is **used**, the tokens
of the last seven days, how many consoles it has open, and for a Claude or Codex subscription what the vendor
reported about usage credits and saved resets. `--refresh` imports new usage first. The output above is from
sample accounts.

| You want | Command |
|---|---|
| One account in detail: folder, login, plan, each limit and its reset | `hrm show work-max` |
| One account's limits, asked now (Claude and Antigravity subscriptions) | `hrm quota work-max --live` |
| Tokens per account and day | `hrm usage --days 7` |
| Cost at list prices, requests, tokens, cache hit rate | `hrm overview --days 30` |
| Every model response, newest first | `hrm requests --days 1 --limit 20` |

## Start and resume

```sh
hrm run work-max                               # the tool as that account, here, in this console
hrm run work-max -- --model opus               # everything after -- goes to the tool
hrm start personal-pro --cwd D:\Projects\shop-api   # in a new terminal, in that folder
hrm code D:\Projects\shop-api --claude work-max   # the folder in VS Code, its Claude extension on that account
hrm resume work-max <id>                       # reopen a session in a new terminal, in its own account
hrm resume work-max <id> --as personal-pro     # carry on with another account; the original stays as it is
hrm open                                       # the desktop app
```

`--as` copies the session into the other account's folder and continues it there. With an account of the
other tool, a Claude Code session goes to Codex (or a Codex one to Claude Code) as the conversation in
Markdown, and the tool is told to read it and carry on. That is the move for the afternoon the work account
fills its 5-hour window in the middle of a refactor: `hrm resume work-max <id> --as codex-main`, and Codex
picks up where Claude Code stopped.

**Start the account with the most room**, in PowerShell:

```powershell
$a = hrm list --refresh --json | ConvertFrom-Json |
  Where-Object { $_.harness -eq 'claude' -and ($_.quota.tiers | Where-Object id -eq 'week') } |
  Sort-Object { ($_.quota.tiers | Where-Object id -eq 'week').used } | Select-Object -First 1
hrm start $a.name --cwd D:\Projects\shop-api
```

or in a POSIX shell with `jq`:

```sh
hrm start "$(hrm list --refresh --json | jq -r '[.[] | select(.harness=="claude")
  | {name, week: (.quota.tiers[]? | select(.id=="week") | .used)}] | sort_by(.week) | .[0].name')" --cwd ~/code/shop-api
```

Both pick the Claude account with the lowest weekly use. They do not look at the 5-hour window, and an
account whose limits were never read is left out (no reading is unknown, not free).

## Find a session

```sh
hrm sessions                                   # every tool's sessions, grouped by project
hrm sessions --group account --days 7          # or by date, account, tool or tag
hrm sessions --open                            # only the ones a console is working in now
hrm sessions --search "flaky build" --text     # also look inside what was said
hrm session work-max <id>                      # print one as a transcript
hrm rename work-max <id> "Invoice export fix"  # renamed as the tool's own rename does
```

`hrm tag session work-max/<id> client-acme` and `hrm tag project <key> client-acme` label work for later
filtering (`--tag client-acme`); `hrm tags` lists every tag.

## Talk to a running session

A session can be told something while it runs, and asked how its family (the session that started it and the
ones it started) is doing.

```sh
hrm family work-max/<id>                       # each member: state, what it asked, what it reported
hrm tell work-max/<id> "Stop after the tests pass; don't push"
hrm tell LAPTOP/claude/work-max/<id> "Rebase on main first"   # a session on another computer
hrm mail                                       # the day's messages: queued, delivered, acked, expired or failed
```

Claude Code takes a message at its next step, or wakes with it when it is idle; Codex at its next turn. A
message to another computer goes directly when the two can connect, or through the hub or the sync folder
within about a minute, and only when that computer has **Take messages from your other computers** on. More on
[Sessions across your computers](https://github.com/abushanab-net/HarnessManager/wiki/Sessions-across-your-computers).

## Projects

```sh
hrm projects list --days 7                     # sessions, tokens, list-price cost and key per project
hrm sessions --project <key> --days 7 --group account
hrm projects rename <key> "Shop API"
hrm projects merge <key> <into>                # two keys, one project
```

## Across computers

```sh
hrm computers status                           # this computer, the last round, the others
hrm computers now                              # publish and merge now instead of waiting for the next round
hrm hub status                                 # joined, the computers, the last push and pull, the events socket
hrm hub invite                                 # a one-time six-digit code for another computer, ten minutes
hrm resume-here LAPTOP/claude/work-max/<id>    # continue the laptop's session here, as a fork
```

`hrm computers pair` and `join` connect two computers directly, `hrm computers keys` and `accounts` handle key
and account sync, `hrm ring show` prints the recovery key, and `hrm phones` pairs and manages phones.

## Setup and upkeep

| Job | Commands |
|---|---|
| Accounts | `hrm add`, `hrm login`, `hrm remove` (`--delete-home` also deletes its folder), `hrm key set` / `delete`, `hrm init` |
| MCP servers, skills, prompts | `hrm mcp …`, `hrm skills …`, `hrm prompts …`, `hrm sync` ([Library](https://github.com/abushanab-net/HarnessManager/wiki/Share-MCP-servers-skills-and-prompts)) |
| Routing | `hrm provider …`, `hrm route …`, `hrm router status` / `log` / `models` / `cap` ([Routing](https://github.com/abushanab-net/HarnessManager/wiki/Routing)) |
| Settings | `hrm settings` lists them; `hrm settings <key> <value>` changes one |
| The tools | `hrm harnesses`: the supported tools and which are installed |
| Safety | `hrm backup`, `hrm restore`, `hrm archive`, `hrm secrets check`, `hrm cleanup`, `hrm index status` |

## Scripts

Commands that print data take `--json`:

```sh
hrm list --json
hrm quota work-max --json
hrm sessions --project <key> --json
```

That is enough for a prompt segment that shows the weekly use of the current account, or for a script that
picks the account with the most room. Remember that the percentages are the share **used**, and a missing
limit means unknown, not free.

## Let the agent know

The same facts can go to the agents themselves: **Library → System prompts → Tell agents how to use hrm** (or
`hrm settings agent_hint true`) adds a short block to every account's prompt file, telling the agent how to
read `hrm list`, to use another account only when you allow it, and how to reach its family of sessions. The
whole block is on
[Share MCP servers, skills and prompts](https://github.com/abushanab-net/HarnessManager/wiki/Share-MCP-servers-skills-and-prompts#tell-agents-about-harness-manager).

## More

`hrm help <command>` shows each command's options. In the app, **Settings → CLI reference** lists every
command by group, with examples to copy.

![Settings, CLI reference: 46 hrm commands in 8 groups, starting with hrm list, hrm start work-max with a folder, hrm quota work-max --live and hrm sessions --json, then the Accounts, Run, Usage and limits, and Sessions and projects groups](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/cli-reference.png)
