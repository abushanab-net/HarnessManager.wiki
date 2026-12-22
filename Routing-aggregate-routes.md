Sometimes the question is not which provider is up, but which model fits the task. You want GLM through
OpenRouter for a refactor in `shop-api` and DeepSeek's own API for the quick fixes after it, and you don't want
a separate account for each. An **aggregate route** merges its providers' models into one list. Every model id
in that list names its provider, so the model you pick in the tool decides where the request goes.

## What it does, and what it does not

Let's be exact, because the word "aggregate" suggests more than it does.

- **One model list.** The route offers every model of every provider on it, each with its provider's name in
  front: `hm-openrouter--z-ai/glm-5`, `hm-deepseek--deepseek-flash`.
- **One provider per request.** Each request goes to exactly one provider: the one its model id names. A model
  id without that prefix goes to the route's default provider.
- **No fallback.** When that provider fails, the tool gets its error. The router does not try another provider
  on the route, even one that serves a similar model.
- **No load balancing.** The router never shares requests between the providers to spread the load. If all
  your sessions use `hm-openrouter--z-ai/glm-5`, OpenRouter gets every request and DeepSeek gets none, however
  busy OpenRouter is.

Load balancing would mean that the router itself decides, request by request, to send some to one provider and
some to another, so no single one carries everything or hits its rate limit. Harness Manager has no such mode.
What it supports instead:

| You want | What works |
|---|---|
| Stay up when a provider fails | A [failover route](https://github.com/abushanab-net/HarnessManager/wiki/Routing-failover-routes): the same request moves to the next provider |
| Share the work between two providers | Two routed accounts on two routes, and some sessions on each: see [Spread the work over two providers](https://github.com/abushanab-net/HarnessManager/wiki/Routing-recipes#spread-the-work-over-two-providers) |
| Keep each provider's spend in check | One routed account per provider, each with its own **Daily spend cap** |
| Choose the model per job, from several providers | This page: an aggregate route |

![Three panels comparing the modes: failover sends every request to its first provider and to the second only after a failure; aggregate sends each model to its own provider; load balancing, greyed out, is not offered by the router](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/modes-compared.png)

## Before you start

- Two or more [providers](https://github.com/abushanab-net/HarnessManager/wiki/Routing-providers), each with
  the models it serves listed. A provider with no models listed adds nothing to the list.
- Claude Code, Codex or Pi installed. For Codex every provider on the route must be in the OpenAI format.

## How the model id picks the provider

In an aggregate route each model id is `hm-<provider id>--<model>`:

```text
$ hrm router models mix
hm-openrouter--deepseek/deepseek-v4-pro
hm-openrouter--z-ai/glm-5
hm-deepseek--deepseek-flash
hm-deepseek--deepseek-v4-pro
```

The router also serves this list to the tool at `/r/mix/<account>/v1/models`. It takes the provider from the id
and sends the provider the part after `--`. A model id without the `hm-` prefix goes to the route's **default
provider**: the one set with `--default`, or else the first one. That provider gets the model as asked when it
lists it, and otherwise its own first model.

![How an aggregate route picks a provider: an hm-provider--model id goes to that provider, a provider outside the route is a 404, and a plain model id goes to the default provider](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/aggregate-flow.png)

A provider's breaker is not consulted on an aggregate route: a provider paused after failures elsewhere still
gets the requests its models name here. Its failures here don't count toward the breaker either, so trouble on an
aggregate route never pauses a provider for the failover routes that share it.

## Set it up in the app

1. Open **Library › Connections** and press **Add route**.
2. Type an **Id**, choose **One model list across them** as the **Mode**, and tick the connections.
3. Press **Add route**.

The dialog has no field for the default provider: the first ticked provider is the default. To choose another
one, use `hrm route add ... --default <id>`.

On the Routes card the route carries the **aggregate** tag and the line "One model list from all its
providers, converted between the Anthropic and OpenAI formats." The default provider says "default", and each
other one shows the prefix its models carry ("hm-deepseek--… models"):

![The Connections tab with the route cheap: the aggregate tag, OpenRouter marked default, Home server with the prefix its models carry, no account yet, and the line One model list from all its providers, converted between the Anthropic and OpenAI formats](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/routing-page.png)

Then add an account on the route: **Accounts › Add account**, the tool, **Use an API key**, and pick the route in the
list. In **Model** type an id from the route's list, such as `hm-openrouter--z-ai/glm-5`. Left empty, the account
starts with the default provider's first model.

## Set it up from the command line

```text
$ hrm route add mix --mode aggregate --providers openrouter,deepseek --default deepseek
Added route mix

$ hrm route list --json
[
  {
    "id": "mix",
    "mode": "aggregate",
    "providers": [
      "openrouter",
      "deepseek"
    ],
    "default_provider": "deepseek"
  }
]

$ hrm add mix-claude --route mix --model hm-openrouter--z-ai/glm-5
Added mix-claude (Claude Code) at C:\Users\you\.claude-mix-claude
```

`hrm route list` without `--json` does not show the default provider. The value of `--default` is not checked
when the route is added; a wrong one shows up only when a request needs it (see below).

The account's `--model` is the model the tool starts with. In Claude Code, `/model <id>` with an id from the list
switches the session to another provider's model.

## Check that it works

Start the account and ask something; the log names the provider and the model it received:

```text
$ hrm router log --limit 3
1796234487943 mix          mix-claude       deepseek     deepseek-flash                200      3ms    5000/40
1796234487556 mix          mix-claude       deepseek     deepseek-flash                200      5ms    5000/40
1796234487149 mix          mix-claude       openrouter   z-ai/glm-5                    200      5ms    5000/40
```

(These requests went to a local test server.) The second row is a request for a plain model id, which went to
the default provider `deepseek` and got its first model, `deepseek-flash`.

## Undo it

As with any route: remove the accounts on it (`hrm remove <account>`), then `hrm route remove mix`. Adding the
route again with the same id replaces its providers, mode and default.

## If it does not work

| What you see | Cause and fix |
|---|---|
| The tool reports 404 "provider deepseek-anthropic is not in route mix" | The model id names a provider that is not on this route. Pick an id from `hrm router models mix` |
| The tool reports 404 "unknown model hm-bad" | An id that starts with `hm-` but has no `--` |
| The tool reports 404 "route has no default provider" | A plain model id, and the default provider set with `--default` does not exist |
| The provider's own error (401, 429, 503) | No fallback on aggregate routes. Fix the provider, or pick a model of another provider |
| `hrm router models mix` prints nothing | None of the route's providers lists its models. Add them again with `--models` |
