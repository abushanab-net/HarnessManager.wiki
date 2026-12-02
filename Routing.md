![Coding tools on the left send their requests through one local router in the middle, which passes them to several servers on the right, one of them on a dashed backup line](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/hero.png)

A subscription login is simple: Claude Code talks to Anthropic, Codex talks to OpenAI, and the plan sets the
limits. Things get harder once you pay per token. You might want Claude Code on DeepSeek because it costs a
fraction of the price, a second provider for the evening the first one is down, or one model list that mixes
OpenRouter and DeepSeek. Each tool expects its own vendor's API format, and each provider wants its own key.
Pointing the tools at every provider yourself means editing environment variables and config files for each
account, and pasting keys where any process can read them.

Harness Manager's **local router** sits between the tools and the providers. It is a small HTTP server on
`127.0.0.1` that a tool started as one of your accounts talks to. The router keeps the providers' keys, picks a
provider for each request, converts between the Anthropic and OpenAI formats when it has to, moves on to the
next provider when one fails, and writes down every request. This page explains when you need it; the pages
linked below walk through each setup.

![The local router on one computer: the tools talk to it with a local token, it reads routes from the account list and keys from the credential store, logs every request, and forwards to Anthropic-format, OpenAI-format or own-endpoint providers; subscription logins go to the vendor directly](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/router-architecture.png)

## When you need it, and when you don't

You don't need the router for a subscription account. A Pro, Max or ChatGPT login never passes through it, and
nothing on these pages applies to it. You don't need it either for an API key that goes straight to Anthropic
or OpenAI: the tool gets the key and calls the vendor, as it would without Harness Manager.

The router comes in in three cases:

- **An endpoint of your own** for one account: a gateway, a local model server, or the vendor with the tool's
  opening line removed. The account goes through the router by itself; there is nothing to set up.
- **Several providers behind one account**, tried in order: a *failover route*.
- **One model list across providers**, where the model you choose decides the provider: an *aggregate route*.

![Failover on the left: the router's request fails at the first server and goes on to the second, which answers. Aggregate on the right: one router connected to two servers at once, with one model list whose entries each belong to one of them](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/failover-vs-aggregate.png)

![Which setup an account needs: a subscription needs no router; one endpoint with one key is an API-key account, direct or through the router by itself; several providers make a failover or an aggregate route](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/which-setup.png)

## The scenarios

| You want to | Guide |
|---|---|
| Use an API key directly, or one endpoint of your own through the router | [API-key accounts, direct or through the router](https://github.com/abushanab-net/HarnessManager/wiki/Routing-API-key-accounts) |
| Add OpenRouter, DeepSeek, the Anthropic or OpenAI API, or any compatible endpoint as a provider | [Add and remove router providers](https://github.com/abushanab-net/HarnessManager/wiki/Routing-providers) |
| Keep working when a provider fails, by trying the next one | [Failover routes](https://github.com/abushanab-net/HarnessManager/wiki/Routing-failover-routes) |
| Pick from one model list that spans several providers | [Aggregate routes](https://github.com/abushanab-net/HarnessManager/wiki/Routing-aggregate-routes) |
| Run Claude Code (or Pi) on a provider that speaks the OpenAI format, such as DeepSeek | [Claude Code on an OpenAI-format provider](https://github.com/abushanab-net/HarnessManager/wiki/Routing-Claude-Code-on-OpenAI-format-providers) |
| Route Codex | [Codex through the router](https://github.com/abushanab-net/HarnessManager/wiki/Routing-Codex-through-the-router) |
| Check that the router runs, read its log, cap a day's spend, change its port | [Run and watch the router](https://github.com/abushanab-net/HarnessManager/wiki/Routing-run-and-watch-the-router) |

Two related pages already exist: [Claude Code and Codex on your own model gateway](https://github.com/abushanab-net/HarnessManager/wiki/Claude-Code-and-Codex-on-your-own-model-gateway)
walks through one gateway with screenshots, and [Sync API keys between your computers](https://github.com/abushanab-net/HarnessManager/wiki/Sync-API-keys-between-your-computers)
explains how keys, router providers' keys included, reach your other computers.

## Which tools can be routed

| | Claude Code | Codex | Pi | OpenCode, Antigravity, Oh My Pi |
|---|:---:|:---:|:---:|:---:|
| API-key account | ✓ | ✓ | ✓ (needs an endpoint and a model; never through the router) | |
| Routed account | ✓ | ✓ (OpenAI-format providers that serve `/responses`) | ✓ (needs a model) | |
| Opening line removed or replaced | ✓ | ✓ | | |

For OpenCode, `hrm add` says "OpenCode cannot be routed" and "OpenCode does not take API keys".

## Words used on these pages

| Word | Meaning |
|---|---|
| **Provider** | An endpoint and its key: a base URL, a wire format (`anthropic` for the Messages API, `openai` for Chat Completions), and the models it serves |
| **Route** | A list of providers with a mode, `failover` or `aggregate` |
| **Routed account** | An account created with a route (`hrm add <name> --route <id>`). Its tool talks to the router only |
| **Router token** | A random local secret the router asks of every caller. The tools get it at launch, never a provider key |
| **Route `~`** | The route an API-key account with an endpoint of its own gets by itself. You never create it |

## In the app

Everything about the router lives under **Setup › API keys & routing**: the router's state, the routes as
chains of providers, the providers with their keys and breakers, and the latest requests. The screenshots show
sample data.

![The API keys & routing page with sample data: the local router running, its four numbers, and three routes as chains of providers](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/routing-page.png)

The same page in the dark theme:

![The API keys & routing page in the dark theme](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/routing-page-dark.png)

## What the router does not do

- It does not carry subscription logins, and it cannot raise a plan's limits.
- It does not balance load or retry the same provider. A failover route moves to the next provider; an
  aggregate route sends each request to the one provider its model names.
- It listens on `127.0.0.1` only. Other computers on your network cannot use it.
- It does not convert Codex's requests. Codex needs a provider that serves the OpenAI Responses API.
