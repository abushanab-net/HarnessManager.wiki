You start a long refactor on `work-max`, go to lunch, and come back to a terminal that says "You've hit your
limit". The 5-hour window filled up forty minutes ago, and the session has been waiting for you ever since. Your
second Claude account had room the whole time.

**Switch account at a limit** handles that for you. When a session that Harness Manager started stops at its
account's limit, Harness Manager opens it again in a new terminal under the next account of the same tool that
has room. That's the account **Use next** recommends. The session opens there with its whole conversation, ready
for your next message.
[Pick up where you left off](https://github.com/abushanab-net/HarnessManager/wiki/Pick-up-where-you-left-off)
covers doing the same thing by hand.

## Turn it on

In the app: **Settings › Sessions › Switch account at a limit**. From the command line:

```sh
hrm settings switch_at_limit true
```

It's off by default. It applies to sessions **started after** you turn it on, because the watching starts with
the session. It's read again just before each switch, so turning it off stops any switch that hasn't happened yet.

Two settings help Harness Manager choose well:

- **Settings › Limits › Live Claude limits.** With it on, Harness Manager asks Anthropic for every Claude account's limits
  just before it chooses. With it off, it uses the numbers Claude Code saved on each account's last run.
  Codex limits are read from the Codex logs either way.
- **5h first** (the toggle beside **New session** on Today). Without it, the next account is the one with the
  most room left this week. With it, the next account is the one whose 5-hour window resets soonest and still
  has half or more left, so allowance that would expire anyway gets used first.

## Start the session through Harness Manager

Only sessions that Harness Manager started are watched:

```sh
hrm run work-max                       # in this terminal
hrm start work-max --cwd ~/code/shop-api   # in a new terminal
```

**New session**, **Start** and **Resume** in the app go through the same path. A `claude` or `codex` you start
yourself, a session in an editor, and a session started on another computer are never touched.

## A walkthrough

Three Claude Code accounts: `work-max` (Max 20x), `alex-pro` (Pro) and `team-ci` (an API key). The switch is on.

**10:05.** You start the session:

```sh
cd ~/code/shop-api
hrm run work-max
```

Claude Code opens as usual. Next to it, `hrm run` checks the session's log every 5 seconds. It only reads.

**12:40.** `work-max` fills its 5-hour window in the middle of a turn. Claude Code writes the refusal into the
session's log ("You've hit your limit", with the reset time) and waits. Claude Code keeps running at a limit,
so the log is the only sign.

**12:40 + about 10 seconds.** Harness Manager waits until the log has stayed quiet for two checks in a row. That
way, a turn that's still retrying or falling back to another model isn't cut short. Then it reads the refusal
and:

1. Marks `work-max` as full until its reset time, so nothing switches back to it before then.
2. Refreshes the other accounts' limits and picks the next account, the way **Use next** does. Only
   **subscriptions of the same tool** that are signed in, have measured limits, and have no window used up
   are considered. `team-ci` is never chosen, because an API key or routed account costs per token.
3. `alex-pro` has 64% of its week left, so `alex-pro` is chosen.
4. It copies the conversation into `alex-pro`'s folder and opens it in a **new terminal**, in `~/code/shop-api`,
   as a fork. The original session stays exactly as it was.

**What you see.** The new terminal starts with:

```text
Harness Manager: Continued from work-max, which reached its limit. This session now runs as alex-pro.
```

Claude Code opens with the full conversation, waiting for your next message. Type `carry on` and it picks up
where `work-max` stopped. The app shows the same news as a message, and the session's page says
"continued from account work-max". The new session sits under the original in its
[family](https://github.com/abushanab-net/HarnessManager/wiki/Sessions-that-talk-to-each-other).

The first terminal is left as it was. When you close its Claude Code, `hrm run` says what happened there:

```text
Harness Manager: work-max reached its limit (resets today 15:00). Session 3f2a… continues as alex-pro in a new terminal. Most room: 64% of its week left.
```

**The new session is watched too.** It was started with `hrm run alex-pro`, so if `alex-pro` fills up later, it
can switch again.

## In the app

The same walkthrough, with only the window:

1. **Settings › Sessions › Switch account at a limit**: flip the switch. It saves at once.
2. **Today › New session**: pick the folder with **Change**, turn on **5h first** if you want it, and press
   **Start Claude in …**. The card already recommends the account with the most room. **Start** on Accounts
   and **Resume** on Sessions work the same way.
3. Work in the terminal as usual.
4. When the account runs out, these show it:
   - A message in the app: "Continued from work-max … now runs as alex-pro". If it can't switch, the message
     says why instead.
   - A new terminal in the same folder under `alex-pro`, waiting for your next message.
   - On **Sessions**, the new session has a **continued from work-max** tag beside its title.
   - On **Today** and **Accounts**, `work-max` shows as used up until its reset, and its Start button reads
     "Used up, back" with the reset time.

## When it doesn't switch

Harness Manager always says so, in the terminal and in the app:

| What happened | What Harness Manager says | What to do |
|---|---|---|
| No other account of the tool has room | "No other Claude Code account has room, so session … stays with work-max." | Wait for the reset, or resume it by hand with an API-key account (⋯ › Resume as…) |
| The account took a session over less than 15 minutes ago | "… Harness Manager does not switch again within 15 minutes …" | Its limit reading was wrong, so the next one may be too: choose by hand |
| The copy or the new terminal failed | "The switch of session … to alex-pro failed: …" | Resume as by hand. The original session is untouched |

Some cases never switch at all:

- **Another tool.** A Claude Code session moves only to a Claude Code account. To continue a Claude Code
  session in Codex, use **Continue in another tool** by hand.
- **Headless runs.** `claude -p` and `codex exec` have no terminal to continue in. Their caller gets the exit
  code and decides what to do next.
- **Other tools.** Only Claude Code and Codex record their limits in the session's log.
- **One switch per start.** One `hrm run` switches at most once. The switch is done by the new terminal's own run.

## How Codex differs

Codex writes the account's limits into the session's rollout after each answer. Harness Manager treats the
session as stopped at its limit when the newest reading has a window at 100% that hasn't reset yet. The rest
works as it does for Claude Code: the copy resumes under the next Codex account in a new terminal, with the
same messages.

## Good to know

- You're responsible for using your own accounts within each provider's terms.
- Each account starts with its own options. The new terminal opens `alex-pro` the way `alex-pro` always starts,
  with its own login and its own Remote Control choice.
- The original session keeps its conversation up to the limit. When `work-max` resets, you can resume that one
  as well.
- Each switch and each refusal is also written to Harness Manager's log as a line that starts with `switch:`
  (**Settings › Log file › Open log**).
