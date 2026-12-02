Sometimes the question is not which provider is up, but which model fits the task. You may want GLM through
OpenRouter for one job and DeepSeek's own API for the next, without a separate account for each. An
**aggregate route** merges its providers' models into one list. Every model id names its provider, so the model
you pick in the tool decides where the request goes.

**When it is the wrong choice.** An aggregate route never falls back. When the provider a model belongs to
fails, the tool gets that provider's error. If staying up matters more than choosing the model, use a
[failover route](https://github.com/abushanab-net/HarnessManager/wiki/Routing-failover-routes).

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

The router also serves this list at `/r/mix/<account>/v1/models`. It takes the provider from
the id and sends the provider the part after `--`. A model id without the `hm-` prefix goes to the route's
**default provider**: the one set with `--default`, or else the first one. That provider gets the model as
asked when it lists it, and otherwise its own first model.

![How an aggregate route picks a provider: an hm-provider--model id goes to that provider, a provider outside the route is a 404, and a plain model id goes to the default provider](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/aggregate-flow.png)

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

## Set it up in the app

1. Open **Setup › API keys & routing** and press **Add route**.
2. Type an **Id**, choose **One model list across providers** as the **Mode**, and check the providers.
3. Press **Add route**.

![The Add route dialog: id mix, mode One model list across providers, OpenRouter and DeepSeek checked](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/add-route-aggregate.png)

The dialog has no field for the default provider: the first checked provider is the default. To choose another
one, use `hrm route add ... --default <id>`.

Then add a **Routed** account on the route, as for a failover route, with a model id from the list. On the
Routes card the default provider says "default", and each other one shows the prefix its models carry:

![The Routes card: mix as an aggregate route, OpenRouter marked default and DeepSeek with its hm-deepseek-- models](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/routes.png)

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
