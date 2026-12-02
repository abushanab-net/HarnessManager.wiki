A provider is what the router sends requests to: a base URL, the wire format it speaks, the models it serves,
and a key. Routes are built from providers, so this is the first step for a
[failover](https://github.com/abushanab-net/HarnessManager/wiki/Routing-failover-routes) or an
[aggregate](https://github.com/abushanab-net/HarnessManager/wiki/Routing-aggregate-routes) route. The key goes
to the system's credential store, never into the account list, so an account list shared through a synced
folder carries the provider but not its key.

**When you don't need one.** An account with one endpoint of its own needs no provider: it goes through the
router by itself (see [API-key accounts](https://github.com/abushanab-net/HarnessManager/wiki/Routing-API-key-accounts)).

## The two formats

| Format | Speaks | Base URL | The router calls |
|---|---|---|---|
| `anthropic` | Anthropic Messages | The root, without `/v1` | `<base>/v1/messages` |
| `openai` | OpenAI Chat Completions, and Responses for Codex | Up to and including `/v1` | `<base>/chat/completions`, `<base>/responses` |

Claude Code and Pi send Anthropic Messages. To an `anthropic` provider the request goes as it came; to an
`openai` provider the router converts it (see [Claude Code on an OpenAI-format provider](https://github.com/abushanab-net/HarnessManager/wiki/Routing-Claude-Code-on-OpenAI-format-providers)).
Codex only works with `openai` providers that serve `/responses`.

**Models.** List the models the provider serves, comma separated. A request for a model the provider lists
goes out as asked; a request for any other model gets the provider's first model. A provider with no models
listed gets every request as asked.

## Ready-made providers

The command line knows two DeepSeek providers. Until you add them, `hrm provider list` prints them with the
command that adds them:

```text
$ hrm provider list
deepseek         openai     https://api.deepseek.com  [deepseek-flash, deepseek-v4-pro]  preset: hrm provider add deepseek --base-url https://api.deepseek.com --format openai --models deepseek-flash,deepseek-v4-pro
deepseek-anthropic anthropic  https://api.deepseek.com/anthropic  [deepseek-flash, deepseek-v4-pro]  preset: hrm provider add deepseek-anthropic --base-url https://api.deepseek.com/anthropic --format anthropic --models deepseek-flash,deepseek-v4-pro
```

Both use the same DeepSeek key. `deepseek-anthropic` lets Claude Code talk to DeepSeek with no conversion at
all; `deepseek` is the one Codex can use.

The app's **Provider** menu fills the fields for the Anthropic API (`https://api.anthropic.com`), the OpenAI
API (`https://api.openai.com/v1`), OpenRouter (`https://openrouter.ai/api/v1`) and DeepSeek
(`https://api.deepseek.com/v1`, OpenAI format). It leaves **Models** empty, and it has no entry for DeepSeek's
Anthropic format: for that one choose **Custom endpoint**, or use the command above.

## Add a provider from the command line

```text
$ hrm provider add openrouter --base-url https://openrouter.ai/api/v1 --format openai --models deepseek/deepseek-v4-pro,z-ai/glm-5 --name OpenRouter
Key for openrouter:
Added provider openrouter

$ hrm provider list
openrouter       openai     https://openrouter.ai/api/v1  [deepseek/deepseek-v4-pro, z-ai/glm-5]
deepseek         openai     https://api.deepseek.com  [deepseek-flash, deepseek-v4-pro]
deepseek-anthropic anthropic  https://api.deepseek.com/anthropic  [deepseek-flash, deepseek-v4-pro]
```

`--format` is `anthropic` when left out. `--name` is how the app shows the provider; the id is used everywhere
else. The key is asked for after the other values are checked; in a script set `HRM_API_KEY` instead.
`hrm provider list --json` prints the same list as JSON.

## Add a provider in the app

1. Open **Setup › API keys & routing** and press **Add provider**.
2. Choose a **Provider** from the menu, or **Custom endpoint**.
3. Check **Id**, **Name**, **Format** and **Base URL**, and type the **Models** it serves.
4. Paste the **Key** and press **Add provider**.

![The Add provider dialog filled in for OpenRouter: OpenAI Chat Completions, base URL up to /v1, three models and the key](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/add-provider.png)

The DeepSeek entry, with the models typed in:

![The Add provider dialog with the DeepSeek entry chosen: OpenAI format, https://api.deepseek.com/v1, two models](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/add-provider-deepseek.png)

## Check it

The provider shows in the **Providers** table with its format, endpoint, whether its key is saved on this
computer, its breaker, and its requests in the last 24 hours. A **Missing** key means requests skip this
provider on this computer.

![The Providers table: three providers, each with its key Saved and its breaker Closed](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/providers.png)

A provider receives nothing until a route uses it and an account on that route sends a request.

## Change it

Add it again with the same id: the new values replace the old ones. On the command line the key is asked for
every time, so type the same key or a new one. In the app, leave **Key** empty to keep the saved key.

## Remove it

```text
$ hrm provider remove openrouter
error: route everyday still uses openrouter; remove it from the route first

$ hrm route remove everyday
Removed route everyday
$ hrm provider remove openrouter
Removed provider openrouter
```

A provider that a route still uses cannot be removed: remove the route first, or add the route again without
it. In the app, press **Remove…** on the provider's row. Removing a provider deletes its key from this
computer's credential store, and with key sync on, from your other computers too.

## On your other computers

Providers and routes are part of the account list. Share the account list (Settings › Account list, a folder
both computers sync) and the other computer has the same providers and routes. Their keys don't travel with the
list. Either add each key there with `hrm provider add <id> ...`, or turn on
[Sync API keys](https://github.com/abushanab-net/HarnessManager/wiki/Sync-API-keys-between-your-computers)
(1.15.0 and newer): provider keys travel sealed in the vault, and a key lands only on a computer that has a
provider with the same id. Until then it waits in the vault.

## If it does not work

| What you see | Cause and fix |
|---|---|
| `error: 'Bad.Id' is not a valid id: use letters, digits, - and _` | Ids take letters, digits, `-` and `_` only |
| `error: format must be anthropic or openai` | `--format` takes only those two |
| `error: the base URL must start with http:// or https://` | Include the scheme |
| "enter the provider's key" (in the app) | The dialog had no key, and none was saved before |
| `error: no key entered` | The command line got an empty key |
| Key **Missing** on the Providers table | The key is not on this computer. Add the provider again with the key, or turn on key sync |
| Requests fail with "no key for openrouter is saved on this computer; add it under API keys & routing" | The same, seen by the tool |
| 404 from the provider on every request | The base URL: an `anthropic` provider without `/v1`, an `openai` provider with it |
