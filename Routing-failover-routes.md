A provider that answers 503 in the middle of a task costs more than the request. The tool stops, you notice
minutes later, and you restart the work on another account by hand. A **failover route** lists providers in
order. The router sends each request to the first one; when it fails, the same request goes to the next one,
and the tool only sees the answer. A provider that keeps failing is skipped for a minute, so later requests
don't wait for it first.

Let's take a real case. You run Claude Code on DeepSeek's Anthropic-format endpoint because it is cheap, and
you keep an OpenRouter key for the day DeepSeek is overloaded. With a failover route `everyday` of
`deepseek-anthropic → openrouter`, a 503 from DeepSeek sends the request to OpenRouter, and your session goes on.

**What failover is not.** It is not load balancing. On a normal day every request goes to the first provider
and the second one sees nothing. If you want work shared between two providers, see
[Spread the work over two providers](https://github.com/abushanab-net/HarnessManager/wiki/Routing-recipes#spread-the-work-over-two-providers).

**When it is the wrong choice.** Failover helps when providers fail for their own reasons: an outage, a rate
limit, a refused key. It does not help when the request itself is the problem. A 400, 413 or 422 ("prompt is
too long", a bad parameter) comes back to the tool at once, because the next provider would refuse the same
request. And the providers on one route should serve comparable models: after a failover your session continues
on a different model, possibly at a different price.

## Before you start

- At least two [providers](https://github.com/abushanab-net/HarnessManager/wiki/Routing-providers), each with
  its key saved on this computer.
- Claude Code, Codex or Pi installed. Codex skips providers in the Anthropic format (see
  [Codex through the router](https://github.com/abushanab-net/HarnessManager/wiki/Routing-Codex-through-the-router)).

## How a request moves

![A request on a failover route: provider 1 answers 503, so the router sends the same request, converted, to provider 2, an OpenAI-format provider; the answer goes back converted, and a failover event is recorded](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/seq-failover.png)

1. The router checks the router token and, if the account has one, its daily spend cap.
2. It tries the providers in the route's order. Each gets the model the account asked for when it lists that
   model (or lists none), and otherwise its own first model.
3. A provider that cannot be reached, answers with an error status other than 400, 413 or 422, or answers 200
   with no usable answer counts as a failure, and the next provider gets the request.
4. A provider without a key on this computer is skipped.
5. When a provider answers after others failed, the router records an event: "deepseek-claude failed over from
   deepseek-anthropic to openrouter. No request lost."
6. When every provider failed, the tool gets the last refusal a provider sent, with its status and
   `retry-after`, or a 502 that names the last reason when no provider sent one.

### When a provider keeps failing

Each provider has a breaker, a safety switch like the one in your fuse box. Three failures in a row pause the
provider for 60 seconds, and the router records "deepseek-anthropic paused after 3 failures in a row." While it
is paused, failover routes skip it. The first request after the 60 seconds is a probe: an answer closes the
breaker ("deepseek-anthropic answers again; the router uses it once more."), another failure pauses it again.

![A provider on a failover route: serving until three failures in a row pause it for 60 seconds; the first request after that is a probe that closes the breaker when it answers](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/breaker-states.png)

## Give one account a backup

Since version 1.27.0 an account can have backups without a route:

1. On **Accounts** press **Add account**, pick the tool and choose **Use an API key**.
2. Pick a saved key, or **A new key**.
3. Under **Backup** choose the one to use if the first fails. You can add more, and move them up or down.
4. Press **Test and add**. The first connection is tested.

![Step 2 of Add account for Claude Code: Use an API key with two connections under Tried in this order, Anthropic used first and OpenRouter if the one above fails](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/add-account-backup.png)

On the command line, name the connections in order:

```text
$ hrm add work-steady --connection anthropic --connection openrouter
```

It works the same as the failover route described on this page. Make a route yourself when several accounts should
share one list.

## Set up a shared route in the app

1. Open **Library › Connections** and press **Add route**.
2. Type an **Id**, keep **Mode** on "Failover: try them in order", and tick the connections. They are tried
   top to bottom, in the order the list shows ("Checked in this order; failover tries them top to bottom.");
   the dialog cannot reorder them. For another order, use the command line.
3. Press **Add route**.
4. Open **Accounts**, press **Add account**, pick the tool and choose **Use an API key**. The route is in the list
   under your saved keys: pick it.
5. **Model** is optional: left empty, the account starts with the first model of the route's first provider, and the
   tool is told that model's context window when the provider reports it. A first provider with no models listed
   leaves the tool on its own default model.
6. Type an **Account name** and press **Test and add**. A route is not tested again here, because its connections were
   tested when you added them.

The account shows on the Accounts page with "Routed · everyday" under its name. A routed account has no plan
limits to read; until you give it a [daily spend cap](https://github.com/abushanab-net/HarnessManager/wiki/Routing-run-and-watch-the-router#cap-a-days-spend)
its row says so. Here the routed account `capped`, on the route `cheap`, with a cap of $5:

![The Accounts page with sample data: under Claude Code, the API-key account team-plain paying per use and the routed account capped, marked Routed · cheap, with a full $5.00 daily cap meter and the text about $0.00 of $5.00 today, the cap resets in 23 h 58 m](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/accounts-cap.png)

## Set it up from the command line

The route, then an account on it. The providers' order on `--providers` is the order they are tried.

```text
$ hrm route add everyday --providers deepseek-anthropic,openrouter
Added route everyday

$ hrm route list
everyday         failover   deepseek-anthropic → openrouter

$ hrm add deepseek-claude --route everyday --model deepseek-v4-pro
Added deepseek-claude (Claude Code) at C:\Users\you\.claude-deepseek-claude

$ hrm run deepseek-claude
```

`--mode failover` is the default. `--model` is the model the tool starts with; without it the account starts
with the first model of the route's first provider. A provider that doesn't list the model gets its own first
model instead. `hrm route list --json` prints the routes as JSON. For Codex add `--harness codex`, for Pi
`--harness pi` (Pi needs `--model`).

## Check that it works

Start the account and ask something. The route's chain on the Connections tab shows which provider
serves: while the router runs, the first provider says "serving" and the others "standby". A paused provider
says "paused" with the time until it is tried again, the next one takes over as "serving", and the Connections
table shows its breaker as **Open** with the number of failures. The **Failovers** and **Paused providers**
numbers on the Local router card count them.

The log has one row per attempt. Here the first provider was down: three requests each show its 503 followed
by the answer from OpenRouter, and the fourth goes to OpenRouter directly, because the first provider is paused:

```text
$ hrm router log --limit 7
1796239750083 everyday     deepseek-claude  openrouter   deepseek/deepseek-v4-pro      200      5ms    5000/40
1796239749743 everyday     deepseek-claude  openrouter   deepseek/deepseek-v4-pro      200      3ms    5000/40
1796239749737 everyday     deepseek-claude  deepseek-anthropic deepseek-v4-pro               503      2ms       0/0
1796239749371 everyday     deepseek-claude  openrouter   deepseek/deepseek-v4-pro      200      5ms    5000/40
1796239749363 everyday     deepseek-claude  deepseek-anthropic deepseek-v4-pro               503      2ms       0/0
1796239748980 everyday     deepseek-claude  openrouter   deepseek/deepseek-v4-pro      200      8ms    5000/40
1796239748967 everyday     deepseek-claude  deepseek-anthropic deepseek-v4-pro               503      6ms       0/0
```

(Requests in this log went to a local test server, hence the short times.)

## Undo it

```text
$ hrm route remove everyday
error: account deepseek-claude still uses route everyday

$ hrm remove deepseek-claude
Removed deepseek-claude

$ hrm route remove everyday
Removed route everyday
```

A route that an account uses cannot be removed, and an account's route cannot be changed after it is created.
Remove the account first (its folder stays unless you add `--delete-home`), then the route. In the app,
**Remove…** on the route asks for confirmation and then shows the same refusal in the notice bar.

To change the order or the providers of a route, add it again with the same id: `hrm route add` replaces a
route with the same id.

## If it does not work

| What you see | Cause and fix |
|---|---|
| `error: no provider named 'nope'` | A provider in `--providers` does not exist. `hrm provider list` shows the ids |
| `error: choose at least one provider` | `--providers` is empty, or no provider was ticked |
| `error: mode must be failover or aggregate` | `--mode` takes only those two |
| `error: no route named 'nope'` | `hrm add --route` names a route that does not exist |
| `error: OpenCode cannot be routed` | Only Claude Code, Codex and Pi can be routed |
| The tool reports "no key for openrouter is saved on this computer; add it in Library › Connections" | Every provider was skipped or failed, the last one for lack of a key. Add the key on this computer, or turn on key sync |
| The tool gets the first provider's error (a 503, say) although the next provider works | The next provider was skipped, most often for a missing key on this computer. The tool gets the last refusal a provider sent. Check the Key column on the Connections table |
| The tool reports "deepseek-anthropic is paused after repeated failures" | Every provider of the route is paused or failed. Wait for the probe, or fix the provider |
| The tool reports a 400 at once, with no failover | The request itself was refused ("prompt is too long" and the like). The next provider would refuse it too |
| The tool reports "&lt;provider&gt; stopped mid-answer: ..." | The provider broke off a streamed answer. A stream that has started cannot move to another provider; ask again |
| A provider stays "paused" on the page after it recovered | The page shows the last state the router wrote. It changes with the next request that reaches the provider |
