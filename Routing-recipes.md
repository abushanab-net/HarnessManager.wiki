The other routing pages explain each part on its own: providers, routes, routed accounts, the cap, the log. This
page puts them together into six setups people actually ask for, start to finish. Each one has the situation,
the steps in the app, the same with `hrm`, what you will see when it works, and what can go wrong.

The people, accounts and projects are made up: Alex (alex@example.com) works on `shop-api` on a computer called
WORKSTATION. The providers are real public services; the keys you type are your own. Every app step happens in
**Library › API keys & routing** (from **Accounts**, the **API keys & routing** button opens it) or on
**Accounts**.

| Recipe | What it gives you |
|---|---|
| [A company API key for Claude Code with a daily cap of $20](#a-company-api-key-for-claude-code-with-a-daily-cap-of-20) | A vendor key that cannot run away with the budget |
| [Codex on an OpenAI-format provider](#codex-on-an-openai-format-provider) | Codex on a pay-per-use key, with its own cap |
| [Claude Code keeps working when Anthropic's API is down](#claude-code-keeps-working-when-anthropics-api-is-down) | A failover route to a second provider |
| [One model list from two providers](#one-model-list-from-two-providers) | An aggregate route: pick the model, and so the provider, per job |
| [Spread the work over two providers](#spread-the-work-over-two-providers) | Two accounts on two routes, since the router does not balance load |
| [Watch what each route spent today](#watch-what-each-route-spent-today) | Where the numbers are, per account, provider and project |

## A company API key for Claude Code with a daily cap of $20

**The situation.** Alex's company gives him an Anthropic API key for `shop-api` and one rule: no more than $20 a
day. His personal Max plan stays as it is, in its own account.

A plain API-key account would work, but it cannot have a cap. Only routed accounts can, because the cap is
enforced by the router. So the key becomes a provider, the provider goes on a one-provider route, and the
account goes on the route.

**In the app**

1. Press **Add provider**. In **Provider** choose **Anthropic API**: Id `anthropic`, Name "Anthropic API",
   Format "Anthropic Messages" and Base URL `https://api.anthropic.com` fill in by themselves.
2. Leave **Models** empty. Claude Code then asks for the models it normally uses, and they go to Anthropic as
   asked.
3. Paste the company key in **Key**, keep **Test the connection before adding** on, and press **Add
   provider**. With no models listed, the test asks Anthropic for its model list.
4. Press **Add route**. Id `company`, Mode "Failover: try providers in order", tick **Anthropic API**, press
   **Add route**.
5. On **Accounts** press **Add account**: **Claude Code**, **Routed**, Name `work-api`, Route `company`, Model
   empty. Press **Create**.
6. On the `work-api` row open **⋯ › Daily spend cap…**, type `20` in **Cap in USD** and save.
7. Press **Start** on the row.

**With `hrm`**

```text
$ hrm provider add anthropic --base-url https://api.anthropic.com --format anthropic --name "Anthropic API"
Key for anthropic:
Added provider anthropic

$ hrm provider test anthropic
The endpoint answered; no model was tried, since none is listed

$ hrm route add company --providers anthropic
Added route company

$ hrm add work-api --route company
Added work-api (Claude Code) at C:\Users\you\.claude-work-api

$ hrm start work-api
```

The cap itself has no command: set it in the app (step 6).

**What you will see.** The `work-api` row says "Routed · company" under its name, **Daily cap** as its state, a
meter of what is left, and "≈ $3.10 of $20.00 today, the cap resets in 8 h 40 m". When the cap is reached,
Claude Code gets a 429 with "work-api reached its daily cap of $20.00 ($20.04 spent today); it resets at
midnight", and the app records "work-api reached its $20.00 daily cap. The router stops for it until midnight."

**What can go wrong**

- The cap counts API list prices from the public models.dev catalog, not the company's invoice. If this
  computer never downloaded the catalog (no internet when Harness Manager refreshed it), there is nothing to
  count with and the cap never triggers.
- The cap is checked before each request, so the request that crosses $20 still finishes.
- The cap is one budget for the account, not one per computer: each computer's router adds what the account's
  sessions on your other computers spent, as their usage syncs in (within minutes). Spend from the last few
  minutes on another computer may not be counted yet.
- On that second computer the key is **Missing** until you add it there or turn on
  [key sync](https://github.com/abushanab-net/HarnessManager/wiki/Sync-API-keys-between-your-computers).

## Codex on an OpenAI-format provider

**The situation.** Alex wants Codex on a pay-per-use OpenAI API key for the evenings his ChatGPT plan runs out,
with a ceiling of $10 a day.

Codex speaks the OpenAI Responses API, and the router passes it on unchanged, so the provider must serve
`/responses`. The OpenAI API does.

**In the app**

1. **Add provider**, Provider **OpenAI API**: Id `openai`, Format "OpenAI Chat Completions", Base URL
   `https://api.openai.com/v1`. Leave **Models** empty so Codex's own model goes through as asked. Paste the
   key and press **Add provider**.
2. **Add route**: Id `codex-pay`, Failover, tick **OpenAI API**.
3. **Accounts › Add account**: **Codex**, **Routed**, Name `codex-api`, Route `codex-pay`, Model empty,
   **Create**.
4. **⋯ › Daily spend cap…** on its row: `10`.

**With `hrm`**

```text
$ hrm provider add openai --base-url https://api.openai.com/v1 --format openai --name "OpenAI API"
Key for openai:
Added provider openai

$ hrm route add codex-pay --providers openai
Added route codex-pay

$ hrm add codex-api --harness codex --route codex-pay
Added codex-api (Codex) at C:\Users\you\.codex-codex-api

$ hrm run codex-api
```

**What you will see.** The first question in Codex appears under **Recent requests through the router** as
`codex-api`, `codex-pay, openai`, status 200. The row on Accounts shows the cap meter.

**What can go wrong**

- A provider that serves only Chat Completions makes every Codex request fail, often with a 404. The provider
  test does not catch it, because it asks Chat Completions; the first real request does.
- A route whose providers are all in the Anthropic format gives Codex "… takes the Anthropic format; Codex
  needs an OpenAI-format provider that serves /responses".
- For the same key with no cap and no failover, an
  [API-key account](https://github.com/abushanab-net/HarnessManager/wiki/Routing-API-key-accounts) is simpler.
  Details: [Codex through the router](https://github.com/abushanab-net/HarnessManager/wiki/Routing-Codex-through-the-router).

## Claude Code keeps working when Anthropic's API is down

**The situation.** Alex is mid-refactor on `shop-api` with `work-api` when Anthropic's API starts answering 529
("overloaded"). He would rather continue on DeepSeek for twenty minutes than stop.

A failover route of `anthropic → deepseek-anthropic` does it. Every request goes to Anthropic first; only when
Anthropic fails does the same request go to DeepSeek's Anthropic-format endpoint, so nothing needs converting.

**In the app**

1. The provider `anthropic` from the first recipe stays. **Add provider**, Provider **Custom endpoint**: Id
   `deepseek-anthropic`, Name "DeepSeek (Anthropic format)", Format "Anthropic Messages", Base URL
   `https://api.deepseek.com/anthropic`, Models `deepseek-v4-pro, deepseek-flash`, the DeepSeek key. **Add
   provider**.
2. **Add route**: Id `steady`, Failover, tick **Anthropic API** and **DeepSeek (Anthropic format)**. The dialog
   tries them in the order it lists them, which is the order you added the providers, so Anthropic comes first
   here.
3. **Accounts › Add account**: **Claude Code**, **Routed**, Name `work-steady`, Route `steady`, Model empty.

**With `hrm`**

```text
$ hrm provider add deepseek-anthropic --base-url https://api.deepseek.com/anthropic --format anthropic --models deepseek-v4-pro,deepseek-flash --name "DeepSeek (Anthropic format)"
Key for deepseek-anthropic:
Added provider deepseek-anthropic

$ hrm route add steady --providers anthropic,deepseek-anthropic
Added route steady

$ hrm add work-steady --route steady
```

On the command line the order on `--providers` is the order they are tried, whatever order you added them in.

**What you will see.** On a normal day every row in the log names `anthropic`. During the outage you see a 529
from `anthropic` followed by a 200 from `deepseek-anthropic` for the same moment, the **Failovers** number on the
Local router card goes up, and the app records "work-steady failed over from anthropic to deepseek-anthropic. No
request lost." After three failures in a row Anthropic is paused for 60 seconds, its chain on the Routes card
says "paused", and requests go to DeepSeek directly until a probe gets an answer from Anthropic again.

**What can go wrong**

- DeepSeek does not serve Claude Code's Claude models, so a request after the failover gets DeepSeek's first
  listed model. That is why `deepseek-v4-pro` comes first in **Models**: put the model you want to fall back to
  first. Your session continues on a different model, at a different price.
- A 400, 413 or 422 ("prompt is too long") is not failed over: DeepSeek would refuse the same request.
- An answer that was already streaming when Anthropic broke off ends with "anthropic stopped mid-answer: …";
  ask again and the new request fails over.
- A 429 from Anthropic counts as a failure too, so hitting a rate limit also moves you to DeepSeek.

More in [Failover routes](https://github.com/abushanab-net/HarnessManager/wiki/Routing-failover-routes).

## One model list from two providers

**The situation.** Alex likes GLM from OpenRouter for long refactors and DeepSeek's own `deepseek-flash` for
small fixes, because it is cheap. He wants both in one Claude Code account and to switch with `/model`.

That is an aggregate route: one model list, where each model id carries its provider's name. It picks the
provider by the model; it does not fall back and it does not share the load.

**In the app**

1. **Add provider** twice: **OpenRouter** (Models `z-ai/glm-5, deepseek/deepseek-v4-pro`) and **DeepSeek**
   (Models `deepseek-flash, deepseek-v4-pro`), each with its key.
2. **Add route**: Id `mix`, Mode **One model list across providers**, tick both. The first ticked provider is
   the default.
3. **Accounts › Add account**: **Claude Code**, **Routed**, Name `mix-claude`, Route `mix`, Model
   `hm-openrouter--z-ai/glm-5`.

**With `hrm`**

```text
$ hrm route add mix --mode aggregate --providers openrouter,deepseek --default deepseek
Added route mix

$ hrm router models mix
hm-openrouter--z-ai/glm-5
hm-openrouter--deepseek/deepseek-v4-pro
hm-deepseek--deepseek-flash
hm-deepseek--deepseek-v4-pro

$ hrm add mix-claude --route mix --model hm-openrouter--z-ai/glm-5
```

**What you will see.** The session starts on GLM through OpenRouter. In Claude Code, `/model
hm-deepseek--deepseek-flash` moves the next requests to DeepSeek. The log's provider column follows the model.
On the Routes card, the route carries the **aggregate** tag, the default provider says "default" and the other
"hm-…--… models".

**What can go wrong**

- OpenRouter has an outage: every request for an `hm-openrouter--` model fails with OpenRouter's error. Switch
  to a DeepSeek model by hand, or use a failover route when staying up matters more.
- A model id that names a provider outside the route gets 404 "provider … is not in route mix".
- A plain model id (without `hm-`) goes to the default provider and, if that provider does not list it, gets
  the default provider's first model.

More in [Aggregate routes](https://github.com/abushanab-net/HarnessManager/wiki/Routing-aggregate-routes).

## Spread the work over two providers

**The situation.** Alex and a teammate share one computer for a sprint and run four Claude Code sessions in
parallel on `shop-api`. With everything on DeepSeek they hit its rate limit by noon. They want half the work
on DeepSeek and half on OpenRouter.

The router has no setting for this: a failover route always starts with its first provider, and an aggregate
route sends each model to its one provider. What works is two routed accounts, each on a route that starts with
a different provider, and starting half the sessions on each. As a bonus each route falls back to the other
provider.

**With `hrm`** (the app cannot put the providers in the reverse order, see below)

```text
$ hrm route add lane-a --providers deepseek-anthropic,openrouter
Added route lane-a
$ hrm route add lane-b --providers openrouter,deepseek-anthropic
Added route lane-b

$ hrm add claude-a --route lane-a --model deepseek-v4-pro
$ hrm add claude-b --route lane-b --model deepseek-v4-pro
```

With `deepseek/deepseek-v4-pro` first in OpenRouter's **Models**, both lanes serve the same model: OpenRouter
does not list the name `deepseek-v4-pro`, so it gets its own first model.

**In the app.** **Add route** lists the providers in the order you added them and cannot reorder them, so the
app can make `lane-a` (DeepSeek first) but not the reversed `lane-b`. Make `lane-b` with OpenRouter ticked
alone, accepting that it has no fallback, or use the command above. Then add the routed accounts `claude-a` and
`claude-b` on **Accounts**, and start two sessions on each.

**What you will see.** The log's provider column shows both providers through the day. On the **Usage** page,
**By account** shows `claude-a` and `claude-b` side by side, which is each provider's share as long as nobody
failed over.

**What can go wrong**

- The split is yours to keep: if everyone starts `claude-a`, DeepSeek carries everything again.
- When one provider is down, both lanes end up on the other one, through failover. That is the point, but the
  rate limit you were avoiding comes back for that time.
- Each account can carry its own **Daily spend cap**, so you can also cap each provider's share.

## Watch what each route spent today

**The situation.** It is 4 p.m. and Alex wants to know what `company`, `steady` and `mix` cost today, and which
project the money went to.

The router adds up spend per account, not per route. With one account per route, as in the recipes above, an
account's figure is its route's figure.

**In the app**

1. **Accounts**: each routed row shows "≈ $… today" at list prices, or its cap meter and "≈ $… of $… today" when
   it has a cap.
2. Click an account: the **Overview** tab shows **At list prices** for the last 7 days, tokens per day for 30
   days and **By model · 30 days** with a cost per model.
3. **Library › API keys & routing**: the **Local router** card counts requests, failovers and errors in 24
   hours; the **Providers** table shows each provider's requests in 24 hours and its time to the first chunk;
   **Recent requests through the router** shows the latest requests with account, route and provider.
4. **Usage**: **By account**, **By project** and **By model** for 7, 14 or 30 days or all time, and **Export
   CSV**. See [Monitor utilization](https://github.com/abushanab-net/HarnessManager/wiki/Monitor-utilization).
5. **Projects**: what each project cost, routed accounts included. See
   [Project cost breakdown](https://github.com/abushanab-net/HarnessManager/wiki/Project-cost-breakdown).

**With `hrm`**

```text
$ hrm router log --limit 50
$ hrm usage --profile work-api --days 1
$ hrm overview --days 1
```

`hrm router log` prints one row per attempt with route, account, provider, model, status and tokens.
`hrm usage` prints an account's tokens per day, `hrm overview` the cost at list prices for the period.

**What can go wrong**

- Several accounts on one route: add their figures yourself; there is no per-route total.
- The router log keeps 30 days and lives on this computer; the Usage page, read from the tools' own records,
  can show every computer that syncs.
- All of these are list prices, an estimate of the bill, not the bill.
