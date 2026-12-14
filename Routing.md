![Coding tools on the left send their requests through one local router in the middle, which passes them to several servers on the right, one of them on a dashed backup line](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/hero.png)

A subscription login is simple: Claude Code talks to Anthropic, Codex talks to OpenAI, and the plan sets the
limits. Things get harder the day you pay per token. Your company hands you an Anthropic API key and asks you
not to spend more than $20 a day with it. You want Claude Code on DeepSeek because it costs a fraction of the
price. You want a second provider for the afternoon the first one is down. Each tool expects its own vendor's
API format, each provider wants its own key, and doing it by hand means editing environment variables and
config files for every account, with keys pasted where any program can read them.

Harness Manager's **local router** sits between the tools and the providers. It is a small server that runs on
your computer only (`127.0.0.1`), and a tool started as one of your accounts talks to it instead of the
vendor. The router keeps the providers' keys, picks a provider for each request, converts between the
Anthropic and OpenAI formats when it has to, moves on to the next provider when one fails, stops an account
that reached its daily cap, and writes down every request. This page explains when you need it; the pages
linked below walk through each setup, and [Routing recipes](https://github.com/abushanab-net/HarnessManager/wiki/Routing-recipes)
has complete real-life setups from start to finish.

![The local router on one computer: the tools talk to it with a local token, it reads routes from the account list and keys from the credential store, logs every request, and forwards to Anthropic-format, OpenAI-format or own-endpoint providers; subscription logins go to the vendor directly](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/router-architecture.png)

## When you need it, and when you don't

You don't need the router for a subscription account. A Pro, Max or ChatGPT login never passes through it, and
nothing on these pages applies to it. You don't need it either for an API key that goes straight to Anthropic
or OpenAI: the tool gets the key and calls the vendor, as it would without Harness Manager.

The router comes in in four cases:

- **An endpoint of your own** for one account: a company gateway, a model server on your network, or the
  vendor with the tool's opening line removed. The account goes through the router by itself; there is
  nothing to set up.
- **A daily spending ceiling** for an account. Only accounts that go through a route can have one, so even a
  single vendor key goes on a route when you want a cap.
- **Several providers behind one account**, tried in order: a *failover route*.
- **One model list across providers**, where the model you choose decides the provider: an *aggregate route*.

![Which setup an account needs: a subscription needs no router; one endpoint with one key is an API-key account, direct or through the router by itself; several providers make a failover or an aggregate route](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/which-setup.png)

## Failover and aggregate, in plain words

A route has one of two modes, and people mix them up because both list several providers. They answer
different questions.

- **Failover** answers "what if my provider is down?". Every request goes to the first provider on the list.
  Only when that one fails does the router send the same request to the second one. On a normal day the
  second provider sees nothing at all.
- **Aggregate** answers "which model do I want for this job?". The route offers one model list built from all
  its providers, and each model belongs to one provider. The model you pick in the tool decides where the
  request goes. If that provider fails, the request fails: there is no fallback.

Neither mode is **load balancing**, which would mean sharing requests between providers, a few here and a few
there, so that no single one carries everything. The router never does that by itself. If you want to spread
work over two providers, make two routed accounts and run some sessions on each (the recipe
[Spread the work over two providers](https://github.com/abushanab-net/HarnessManager/wiki/Routing-recipes#spread-the-work-over-two-providers)
shows how).

![Three panels. Failover: the route sends every request to the Anthropic API first and to OpenRouter only after the first fails. Aggregate: the route sends models named hm-openrouter-- to OpenRouter and models named hm-deepseek-- to DeepSeek. Load balancing, drawn greyed out: requests 1 and 3 to provider A and 2 and 4 to provider B, marked as not offered by the router](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/modes-compared.png)

| You want | Use |
|---|---|
| Keep working when a provider has an outage | A failover route |
| Pick a model from two or more providers in one account | An aggregate route |
| A spending ceiling per day | A routed account with a **Daily spend cap**, on either kind of route |
| Work spread over two providers | Two routed accounts, each on its own route |

## The scenarios

| You want to | Guide |
|---|---|
| Set up complete real-life cases, step by step, in the app and with `hrm` | [Routing recipes](https://github.com/abushanab-net/HarnessManager/wiki/Routing-recipes) |
| Use an API key directly, or one endpoint of your own through the router | [API-key accounts, direct or through the router](https://github.com/abushanab-net/HarnessManager/wiki/Routing-API-key-accounts) |
| Add OpenRouter, DeepSeek, the Anthropic or OpenAI API, or any compatible endpoint as a provider | [Add and remove router providers](https://github.com/abushanab-net/HarnessManager/wiki/Routing-providers) |
| Keep working when a provider fails, by trying the next one | [Failover routes](https://github.com/abushanab-net/HarnessManager/wiki/Routing-failover-routes) |
| Pick from one model list that spans several providers | [Aggregate routes](https://github.com/abushanab-net/HarnessManager/wiki/Routing-aggregate-routes) |
| Run Claude Code (or Pi) on a provider that speaks the OpenAI format, such as DeepSeek | [Claude Code on an OpenAI-format provider](https://github.com/abushanab-net/HarnessManager/wiki/Routing-Claude-Code-on-OpenAI-format-providers) |
| Route Codex | [Codex through the router](https://github.com/abushanab-net/HarnessManager/wiki/Routing-Codex-through-the-router) |
| Check that the router runs, read its log, cap a day's spend, change its port | [Run and watch the router](https://github.com/abushanab-net/HarnessManager/wiki/Routing-run-and-watch-the-router) |

Two related pages: [Claude Code and Codex on your own model gateway](https://github.com/abushanab-net/HarnessManager/wiki/Claude-Code-and-Codex-on-your-own-model-gateway)
walks through one gateway in the app, and [Sync API keys between your computers](https://github.com/abushanab-net/HarnessManager/wiki/Sync-API-keys-between-your-computers)
explains how keys, router providers' keys included, reach your other computers.

## Which tools can be routed

| | Claude Code | Codex | Pi | OpenCode, Antigravity, Oh My Pi |
|---|:---:|:---:|:---:|:---:|
| API-key account | ✓ | ✓ | ✓ (needs an endpoint and a model; never through the router) | |
| Routed account | ✓ | ✓ (OpenAI-format providers that serve `/responses`) | ✓ (needs a model) | |
| Opening line removed or replaced | ✓ | ✓ | | |

The **Add account** dialog says which kinds each tool supports on its card ("Supports: Subscription · API key ·
Routed"). For OpenCode, `hrm add` says "OpenCode cannot be routed" and "OpenCode does not take API keys".

## Words used on these pages

| Word | Meaning |
|---|---|
| **Provider** | An endpoint and its key: a base URL, a wire format (`anthropic` for the Messages API, `openai` for Chat Completions), and the models it serves |
| **Route** | A list of providers with a mode, `failover` or `aggregate` |
| **Routed account** | An account created with a route (**Routed** in the Add account dialog, `hrm add <name> --route <id>`). Its tool talks to the router only |
| **Daily spend cap** | The most a routed account may spend in a day, in US dollars at list prices. At the cap the router stops answering for it until midnight |
| **Breaker** | The router's per-provider safety switch: after three failures in a row it pauses that provider for 60 seconds |
| **Router token** | A random local secret the router asks of every caller. The tools get it at launch, never a provider key |
| **Route `~`** | The route an API-key account with an endpoint of its own gets by itself. You never create it |

## In the app

Everything about the router lives in **Library › API keys & routing**. You get there from the left rail
(**Library**, then the **API keys & routing** tab) or from **Accounts**, where the **API keys & routing**
button at the top of the page opens it. The **Add account** dialog links to it too when you pick **Routed**
and no route exists yet.

The page shows, top to bottom: the router's state and its numbers for the last 24 hours, the **Routes** as
chains of providers, the **Providers** with their keys and breakers, and **Recent requests through the
router**. **Add provider** and **Add route** sit at the top right; **Add route** stays disabled until there is
at least one provider. Here with one provider and one aggregate route, in sample data:

![Library, API keys & routing tab: the local router running on 127.0.0.1, its four numbers at zero, the route cheap as an aggregate route with openrouter as its default provider and no account yet, the Providers table with openrouter in the OpenAI Chat Completions format, its key Saved and its breaker Closed, and no requests yet](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/routing-page.png)

The same page in the dark theme, with the router stopped and an account on the route:

![The API keys & routing tab in the dark theme: the local router stopped with a Start router button, one route and one account using it, the route cheap used by side-route](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/routing-page-dark.png)

## Watch what routed work costs

The router adds up spend per account, not per route, so the simplest way to see what a route costs is to give
each route its own account. Each routed account's row on **Accounts** shows "≈ $… today" at list prices, or
its daily cap as a meter. For the longer view:

- [Monitor utilization](https://github.com/abushanab-net/HarnessManager/wiki/Monitor-utilization) covers the
  **Usage** page: tokens and cost by project, by account and by model, for 7, 14 or 30 days or all time.
- [Project cost breakdown](https://github.com/abushanab-net/HarnessManager/wiki/Project-cost-breakdown) shows
  what each project cost, routed accounts included.
- [Run and watch the router](https://github.com/abushanab-net/HarnessManager/wiki/Routing-run-and-watch-the-router)
  explains the request log, request by request and provider by provider.

## What the router does not do

- It does not carry subscription logins, and it cannot raise a plan's limits.
- It does not balance load. A failover route always starts with its first provider; an aggregate route sends
  each request to the one provider its model names. It never retries the same provider either.
- It listens on `127.0.0.1` only. Other computers on your network cannot use it.
- It does not convert Codex's requests. Codex needs a provider that serves the OpenAI Responses API.
