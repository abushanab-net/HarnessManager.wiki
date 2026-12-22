Codex talks to its models through OpenAI's Responses API (`/v1/responses`). A routed Codex account sends that
format to the router, and the router passes it on unchanged to a provider that serves `/responses` itself. It
does not convert Responses into Chat Completions or into Anthropic Messages. That makes Codex routing narrower
than Claude Code routing, and it decides which providers belong on a Codex route.

Why route Codex at all, when an API-key account can point it at an endpoint directly? Two reasons: a routed
account can have a daily spend cap, and a route can fail over to a second Responses endpoint when the first one
is down.

**When it is the wrong choice.** For a provider that only serves Chat Completions (`/chat/completions`), a routed
Codex account cannot work: every request fails with the provider's error, a 404 in our tests. Check that the provider
documents a Responses endpoint before you build a Codex route on it. For one endpoint of your own, an
[API-key account with a base URL](https://github.com/abushanab-net/HarnessManager/wiki/Routing-API-key-accounts)
is simpler: it goes through the router by itself, with no provider or route.

## How a Codex request moves

![Codex through the router: the router skips Anthropic-format providers and passes the Responses request unchanged to an OpenAI-format provider that serves /responses](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/seq-codex.png)

- At launch Codex gets the router as a provider named `hrm`, through `-c` overrides on its command line:
  `model_provider=hrm`, `model_providers.hrm.base_url=http://127.0.0.1:15731/r/<route>/<account>/v1`,
  `model_providers.hrm.wire_api=responses`, and the router token in the variable `HRM_CODEX_KEY`. Nothing is
  written to Codex's `config.toml`.
- On a failover route the router skips every provider in the Anthropic format and tries the OpenAI-format ones
  in order, with the same breaker and failover rules as for Claude Code
  ([Failover routes](https://github.com/abushanab-net/HarnessManager/wiki/Routing-failover-routes)).
- An aggregate route works too, as long as the provider the model id names is in the OpenAI format.
- Token counts come from the Responses `usage`, where cached input is part of `input_tokens`; the router logs
  it apart as cache reads.

## Before you start

- An [OpenAI-format provider](https://github.com/abushanab-net/HarnessManager/wiki/Routing-providers) whose
  base URL serves `<base>/responses`, with its key saved. The provider's own documentation says whether it has
  a Responses endpoint; the OpenAI API (`https://api.openai.com/v1`) has one.
- Codex installed.

## Set it up from the command line

Here the company gateway at `gateway.lan` serves the Responses API, and you want Codex on it behind a route,
so the account can carry a daily cap or fail over to a second gateway:

```text
$ hrm provider add team-gw --base-url http://gateway.lan:8080/v1 --format openai --models qwen3-coder --name "Team gateway"
Key for team-gw:
Added provider team-gw

$ hrm route add codex-gw --providers team-gw
Added route codex-gw

$ hrm add codex-router --harness codex --route codex-gw --model qwen3-coder
Added codex-router (Codex) at C:\Users\you\.codex-codex-router

$ hrm run codex-router
```

A route shared with Claude Code accounts works as well: on a route `deepseek-anthropic → team-gw` a Codex
account skips the Anthropic-format provider and goes straight to `team-gw`.

## Set it up in the app

1. Add the provider under **Library › Connections › Add connection**. The test the dialog runs also asks
   `/responses`, and its answer ends with whether Codex can use the provider. "it does not serve /responses, so
   Codex cannot use it" means this provider is for Claude Code only.
2. Add the route there with **Add route**, with OpenAI-format providers ticked.
3. **Accounts › Add account**, pick **Codex**, choose **Use an API key** and pick the route in the list. Type the
   **Model** (or leave it empty for the first model of the route's first provider) and an **Account name**, and press
   **Test and add**.

For a single provider you can skip steps 1 and 2: **Add account** saves the key or the server for you, and its test
asks `/responses`.

**Opening line**, under **Advanced**, removes or replaces the line Codex names itself with ("You are Codex, ..."), and
then also removes Codex's `client_metadata` from each request.

## Check that it works

Start the account, ask something, and look for the account in `hrm router log` or under **Recent requests
through the router**. A row with status 200 and the provider's id means the provider served `/responses`. The
provider test already asked `/responses` once; this first real request shows it working for your account.

## Undo it

`hrm remove codex-router`, then `hrm route remove codex-gw` if no other account uses the route.

## If it does not work

| What you see | Cause and fix |
|---|---|
| Codex reports a 404 from the provider (for example `noresp answered 404: ...`) | The provider does not serve `/responses`. Use another provider |
| Codex reports "deepseek-anthropic takes the Anthropic format; Codex needs an OpenAI-format provider that serves /responses" | The route has no OpenAI-format provider. Add one to the route |
| Codex reports "deepseek-anthropic is paused after repeated failures" on a route with only Anthropic-format providers | The same cause: while that provider is paused, the router reports the pause before the format. Add an OpenAI-format provider |
| `error: no route named 'codex-gw'` | `hrm add --route` names a route that does not exist |
| "Model not found" from the provider | The `--model` is not one the provider serves under that name |
