A provider is what the router sends requests to: a base URL, the wire format it speaks, the models it serves,
and a key. Your company's Anthropic API key is a provider, so is your OpenRouter account, so is DeepSeek.
Routes are built from providers, so adding one is the first step for a
[failover](https://github.com/abushanab-net/HarnessManager/wiki/Routing-failover-routes) or an
[aggregate](https://github.com/abushanab-net/HarnessManager/wiki/Routing-aggregate-routes) route. The key goes
to the system's credential store, never into the account list, so an account list shared through a synced
folder carries the provider but not its key.

Since 1.19 the app tries a provider before it adds it: it asks the first model for a few tokens with the key
you typed, and a provider that fails is not added. A typo in the address or a wrong key shows up right there,
not an hour later in the middle of a session.

**When you don't need one.** An account with one endpoint of its own needs no provider: it goes through the
router by itself (see [API-key accounts](https://github.com/abushanab-net/HarnessManager/wiki/Routing-API-key-accounts)).

## The two formats

| Format | Speaks | Base URL | The router calls |
|---|---|---|---|
| `anthropic` (**Anthropic Messages** in the app) | Anthropic Messages | The root, without `/v1` | `<base>/v1/messages` |
| `openai` (**OpenAI Chat Completions** in the app) | OpenAI Chat Completions, and Responses for Codex | Up to and including `/v1` | `<base>/chat/completions`, `<base>/responses` |

Claude Code and Pi send Anthropic Messages. To an `anthropic` provider the request goes as it came; to an
`openai` provider the router converts it (see [Claude Code on an OpenAI-format provider](https://github.com/abushanab-net/HarnessManager/wiki/Routing-Claude-Code-on-OpenAI-format-providers)).
Codex only works with `openai` providers that serve `/responses`.

**Models.** List the models the provider serves, comma separated. A request for a model the provider lists
goes out as asked; a request for any other model gets the provider's first model. A provider with no models
listed gets every request as asked. The first model is also the one the test asks, and the one a routed
account starts with when it has no model of its own.

## Add a provider in the app

1. Open **Library › API keys & routing** (or press **API keys & routing** on **Accounts**) and press **Add
   provider**.
2. Choose a **Provider** from the menu: **Custom endpoint**, **Anthropic API**, **OpenAI API**, **OpenRouter**
   or **DeepSeek**. A named entry fills **Id**, **Name**, **Format** and **Base URL** for you.
3. Check those four fields, and type the **Models** it serves, comma separated. The menu never fills Models.
4. Paste the **Key**.
5. Leave **Test the connection before adding** on and press **Add provider**. The button reads **Testing…**
   while the provider is asked.

When the test passes, the dialog closes, "Provider added" appears at the bottom, and the provider is in the
**Providers** table. When it fails, the dialog stays open and the notice bar shows the provider's answer, for
example `https://openrouter.ai/api/v1/chat/completions
answered 401: ...` or `could not reach ...: the connection failed`, and nothing is saved. Fix the field and
press **Add provider** again. Turn the test off only for an endpoint you know is down right now and want to add
anyway.

The menu's entries:

| Entry | Format | Base URL |
|---|---|---|
| Anthropic API | Anthropic Messages | `https://api.anthropic.com` |
| OpenAI API | OpenAI Chat Completions | `https://api.openai.com/v1` |
| OpenRouter | OpenAI Chat Completions | `https://openrouter.ai/api/v1` |
| DeepSeek | OpenAI Chat Completions | `https://api.deepseek.com/v1` |

There is no entry for DeepSeek's Anthropic-format endpoint: for that one choose **Custom endpoint**, or use the
command below.

## Add a provider from the command line

The command line knows two DeepSeek providers. Until you add them, `hrm provider list` prints them with the
command that adds them:

```text
$ hrm provider list
deepseek         openai     https://api.deepseek.com  [deepseek-flash, deepseek-v4-pro]  preset: hrm provider add deepseek --base-url https://api.deepseek.com --format openai --models deepseek-flash,deepseek-v4-pro
deepseek-anthropic anthropic  https://api.deepseek.com/anthropic  [deepseek-flash, deepseek-v4-pro]  preset: hrm provider add deepseek-anthropic --base-url https://api.deepseek.com/anthropic --format anthropic --models deepseek-flash,deepseek-v4-pro
```

Both use the same DeepSeek key. `deepseek-anthropic` lets Claude Code talk to DeepSeek with no conversion at
all; `deepseek` is the one Codex can use.

```text
$ hrm provider add openrouter --base-url https://openrouter.ai/api/v1 --format openai --models deepseek/deepseek-v4-pro,z-ai/glm-5 --name OpenRouter
Key for openrouter:
Added provider openrouter

$ hrm provider test openrouter
deepseek/deepseek-v4-pro answered in 1.4 s
```

`--format` is `anthropic` when left out. `--name` is how the app shows the provider; the id is used everywhere
else. The key is asked for after the other values are checked; in a script set `HRM_API_KEY` instead.
`hrm provider list --json` prints the list as JSON.

Like the app, `hrm provider add` tries the provider before it saves it, and saves nothing when the test fails
(`--no-test` saves it anyway, for a provider that is offline right now). `hrm provider test <id>` runs the same test
later, with the saved key: it asks the first model for a few tokens with the saved key, the way the router would. With no models
listed it asks the model list instead and says "The endpoint answered; no model was tried, since none is
listed".

## Check it

The provider shows in the **Providers** table with its format and endpoint, whether its key is saved on this
computer (**Saved** or **Missing**), its breaker (**Closed**, or **Open** with the number of failures), its
requests in the last 24 hours, and the 95th percentile of its time to the first chunk. **Test** on its row
asks it again with the saved key and says what answered and how fast, for example "openrouter:
deepseek/deepseek-v4-pro answered in 1.4 s". A **Missing** key means requests skip this provider on this
computer.

![The API keys & routing tab with sample data: below the route cheap, the Providers table lists openrouter in the OpenAI Chat Completions format at https://openrouter.ai/api/v1, its key Saved, its breaker Closed, no requests yet, and the Test and Remove buttons](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/routing-page.png)

A provider receives nothing until a route uses it and an account on that route sends a request.

## Change it

Add it again with the same id: the new values replace the old ones. On the command line the key is asked for
every time, so type the same key or a new one. In the app, leave **Key** empty to keep the saved key; the test
then uses the saved key too.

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
it. In the app, press **Remove…** on the provider's row and confirm. Removing a provider deletes its key from
this computer's credential store, and with key sync on, from your other computers too.

## On your other computers

Providers and routes are part of the account list. Share the account list (a folder both computers sync) and
the other computer has the same providers and routes. Their keys don't travel with the list. Either add each
key there with `hrm provider add <id> ...`, or turn on
[Sync API keys](https://github.com/abushanab-net/HarnessManager/wiki/Sync-API-keys-between-your-computers):
provider keys travel sealed in the vault, and a key lands only on a computer that has a provider with the same
id. Until then it waits in the vault.

## If it does not work

| What you see | Cause and fix |
|---|---|
| `error: 'Bad.Id' is not a valid id: use letters, digits, - and _` | Ids take letters, digits, `-` and `_` only |
| `error: format must be anthropic or openai` | `--format` takes only those two |
| `error: the base URL must start with http:// or https://` | Include the scheme |
| "enter the provider's key" (in the app) | The dialog had no key, and none was saved before |
| `error: no key entered` | The command line got an empty key |
| The test says `... answered 401` | The key is wrong, or it belongs to another provider |
| The test says `... answered 404` | The base URL: an `anthropic` provider without `/v1`, an `openai` provider with it. Or the first model's name is not one the provider knows |
| The test says `could not reach ...: no answer in time` | The address is wrong, or the server is down. A local model server gets 60 seconds to load the model |
| Key **Missing** on the Providers table | The key is not on this computer. Add the provider again with the key, or turn on key sync |
| Requests fail with "no key for openrouter is saved on this computer; add it under API keys & routing" | The same, seen by the tool |

For an OpenAI-format provider the test also asks `/responses` and adds what it found: "it also serves /responses,
so Codex can use it", or "it does not serve /responses, so Codex cannot use it (Claude Code can)". The second is not
a failure: the provider is still added, for Claude Code (see [Codex through the router](https://github.com/abushanab-net/HarnessManager/wiki/Routing-Codex-through-the-router)).
