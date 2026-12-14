Most of the time you never start the router yourself. The first routed account you start brings it up in the
background, and it keeps running for the others. This page covers the times you do look at it: to check that
it runs, to read what it did, to put a ceiling on a day's spend, to stop it, or to move it to another port.
Everything here is in **Library › API keys & routing** (or the **API keys & routing** button on **Accounts**).

A typical morning: you start `deepseek-claude` for `shop-api`, a teammate pings you that DeepSeek is slow
today, and you want to know whether your requests failed over, what they cost so far, and whether your $5 cap
will hold until the evening. The router card, the request log and the account's cap meter answer all three.

## Start and stop

![The router process: stopped until an account starts or it is started by hand, running until stopped; a port held by another program keeps it from starting until the port is changed; a router from another build is replaced](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/router-states.png)

| To | Command | In the app |
|---|---|---|
| See whether it runs | `hrm router status` | The **Local router** card says **running** or **stopped** |
| Start it in the background | Start a routed account (`hrm run`, `hrm start`, **Start**) | **Start router** on the card, or "Start router" in the command palette (Ctrl+K) |
| Run it in this console, to watch it | `hrm router serve` (Ctrl+C ends it) | |
| Stop the background router | `hrm router stop` | **Stop router** on the card, or "Stop router" in the command palette |

```text
$ hrm router status
router stopped on 127.0.0.1:15731

$ hrm router serve
router listening on 127.0.0.1:15731

$ hrm router status
router running on 127.0.0.1:15731

$ hrm router stop
router stopped
```

`hrm router stop` says "router was not running" when there was nothing to stop. It only ends a process that is
still an `hrm` process, so a process id that Windows gave to another program after a reboot is left alone.
`hrm router serve --port <n>` listens on another port for that run only; the tools are always given the port
from the settings, so use it for testing only.

When Harness Manager starts the router and finds one from another build on the port (an older install, a
development build), it stops that one and starts its own.

![The API keys & routing tab on a fresh install: the line The local router is running on 127.0.0.1:15731; 0 requests in 24 h., the Local router card running with Requests 24 h, Failovers, Errors and Paused providers all at 0, 0 routes, no account uses one, a Stop router button, and empty Routes, Providers and Recent requests cards](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/router-card.png)

The line under the page title says where the router listens and how many requests it handled in 24 hours. The
four numbers on the card count the last 24 hours: requests, failovers, requests that did not end with status
200, and providers paused right now. A failover is drawn in amber, errors and paused providers in red, each with
its word beside the number, so a quiet day reads as four zeros. To the right the card counts the routes and the
accounts that use one.

## The port

The router listens on `127.0.0.1:15731`, on this computer only. Change the port when another program uses it:
open **Settings › Connections**, type the new number in **Router port** and press **Change**, or

```text
$ hrm settings router_port 15799
router_port = 15799
```

Routed accounts use the new port the next time they start, so restart the ones that run.

## The router token

Every request to a route must carry the router token, as a bearer token or as `x-api-key`. Harness Manager makes
it once (64 hexadecimal characters from the system's random source), keeps it in its own database on this
computer, and gives it to each routed tool at launch: `ANTHROPIC_AUTH_TOKEN` for Claude Code, `HRM_CODEX_KEY`
for Codex, `HRM_PI_KEY` for Pi (its `models.json` names the variable, never the value). Backups leave it out, and neither the app nor `hrm`
prints it. A request without it gets 401 "missing or wrong router token", so another program on the computer
cannot spend your provider keys through the router.

## Read what it did

```text
$ hrm router log --limit 3
1796239750083 everyday     deepseek-claude  openrouter   deepseek/deepseek-v4-pro      200      5ms    5000/40
1796239749743 everyday     deepseek-claude  openrouter   deepseek/deepseek-v4-pro      200      3ms    5000/40
1796239749737 everyday     deepseek-claude  deepseek-anthropic deepseek-v4-pro               503      2ms       0/0
```

One row per attempt, newest first (20 by default): the time in epoch milliseconds, route, account, provider,
the model the provider received, status, duration, and input (cache included) and output tokens. Status 499
means the tool went away before the answer ended (Esc in Claude Code); 0 means the provider could not be
reached. The router keeps 30 days of rows.

The app shows the latest rows under **Recent requests through the router**, with the columns **Time**,
**Account**, **Route, provider**, **Model**, **Status** (green for 200, red otherwise, "failed" when the provider
could not be reached), **First chunk** (how long until the answer started), **Time** and **Tokens**.

The **Providers** table adds each provider's requests in 24 hours and the 95th percentile of its time to the
first chunk (see [Add and remove router providers](https://github.com/abushanab-net/HarnessManager/wiki/Routing-providers#check-it)).

## List a route's models

```text
$ hrm router models everyday
deepseek-flash
deepseek-v4-pro
deepseek/deepseek-v4-pro
z-ai/glm-5
```

A failover route lists its providers' models as they are; an aggregate route prefixes each with its provider
([Aggregate routes](https://github.com/abushanab-net/HarnessManager/wiki/Routing-aggregate-routes)).

## Cap a day's spend

A routed account can carry a daily spend cap in US dollars. Before each request the router adds up what the
account's requests through the router cost since local midnight, at API list prices (see
[Prices and cache hits](https://github.com/abushanab-net/HarnessManager/wiki/Routing-Claude-Code-on-OpenAI-format-providers#prices-and-cache-hits)),
and once the cap is reached it refuses the account's requests until midnight with a 429. With a test cap
of half a cent, the text read:

```text
cheap-claude reached its daily cap of $0.01 ($0.01 spent today); it resets at midnight
```

Set it in one of three places, all on the account:

- the **⋯** menu on its row, **Daily spend cap…**, a one-field dialog (**Cap in USD**);
- its **Settings** tab, section **Daily spend cap**, the field **Cap in USD** and **Save**;
- its **Overview** tab, where the **Limits** card of a routed account has a **Daily spend cap…** button that
  opens the Settings tab.

Empty or 0 removes it. From a terminal, `hrm router cap <account> 20` sets it, `hrm router cap <account>` shows the cap
and what was spent today, and `hrm router cap <account> 0` removes it.

Once set, the account's row on **Accounts** shows a **Daily cap** state and a meter of what is left, with "≈ $1.20
of $5.00 today, the cap resets in 9 h 12 m" under it. Without a cap a routed row says "no daily cap" instead.

![The Accounts page with sample data: the routed account capped, marked Routed · cheap, with the Daily cap state, a full $5.00 daily cap meter at 100% left and the text about $0.00 of $5.00 today, the cap resets in 23 h 58 m](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/accounts-cap.png)

The cap is a ceiling for runaway sessions, not a bill: it counts list prices, not your provider's invoice, and
a model the price table does not know counts as free. The check runs before each request, so the request that
crosses the cap still finishes and the day can end a little above it. Only routed accounts can have a cap: to
cap a plain vendor key, put it on a provider and a route (see the recipe
[A company API key for Claude Code with a daily cap of $20](https://github.com/abushanab-net/HarnessManager/wiki/Routing-recipes#a-company-api-key-for-claude-code-with-a-daily-cap-of-20)).

## What the tool sees when a provider fails

| Case | The tool receives |
|---|---|
| A provider refuses (401, 403, 404, 429, 5xx) and it is the last one to try | That status, with the matching Anthropic error type (`authentication_error`, `rate_limit_error`, ...) and the provider's `retry-after`, so a rate limit is waited out and a refused key is not retried |
| 400, 413 or 422 | That status at once, without trying another provider |
| Every provider skipped or unreachable | 502 with the last reason, for example "no key for openrouter is saved on this computer; add it under API keys & routing" |
| The stream breaks off | An error event, "&lt;provider&gt; stopped mid-answer: ...", and the answer is not marked complete |
| The daily cap is reached | 429 with the cap message above |

## If it does not work

| What you see | Cause and fix |
|---|---|
| `error: another program is using port 15731; choose another router port in Settings` | Something that is not a router listens on the port. Change the router port |
| `error: a router from another build runs on port 15731 and could not be stopped; end it in Task Manager` | An `hrm.exe` from another install holds the port. End it, then start again |
| `error: the router did not start on port 15731` | The router process started but did not answer within 15 seconds. Run `hrm router serve` to see its error |
| `router stopped on 127.0.0.1:15731` while another app's router seems to run | `hrm router status` asks the port in this computer's settings; the other router may use another data folder or port |
| A provider shows as paused although it works | The page shows the last state the router wrote; it updates with the next request to that provider |
| The daily cap never triggers | The price catalog has not been downloaded yet on this computer (no internet when Harness Manager refreshed), so the router has no prices to count with |
