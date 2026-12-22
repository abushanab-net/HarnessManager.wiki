Claude Code speaks one API, Anthropic's Messages. Most of the providers that sell open models cheaply speak
OpenAI's Chat Completions instead: OpenRouter, DeepSeek's main endpoint, vLLM and Ollama servers, many
gateways. The two formats carry the same ideas (a system prompt, turns, tool calls, streamed text) in different
shapes, so Claude Code cannot talk to such a provider by itself. The router converts in both directions: a
Claude Code account on a route with an `openai` provider works as it would on Anthropic's API.

A typical case: you have an OpenRouter account with credit on it, and you want Claude Code to work on
`shop-api` with an open model from OpenRouter's list. OpenRouter speaks Chat Completions, Claude Code speaks
Messages, and the router stands in the middle translating, so you put OpenRouter on a route, add a routed
Claude Code account, and start it like any other.

Pi's routed accounts send the same Messages format to the router, so everything here applies to Pi as well.

**When it is the wrong choice.** When the provider also offers an Anthropic-format endpoint, use that one.
DeepSeek does (`deepseek-anthropic`, `https://api.deepseek.com/anthropic`): the request then goes as it came,
with nothing converted. The conversion covers what Claude Code uses in practice, but it is a translation:
features that exist only in Anthropic's API, such as server-side tools, are dropped on the way.

## What the router converts

![Claude Code on an OpenAI-format provider: the router turns the Messages request into Chat Completions, and the streamed chunks back into Messages events, with cache hits reported as cache reads](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/seq-conversion.png)

| Claude Code sends (Messages) | The provider receives (Chat Completions) |
|---|---|
| `system` | A first `system` message |
| Text turns | `user` and `assistant` messages |
| `tool_use` blocks | `tool_calls` on the assistant message |
| `tool_result` blocks | `tool` messages; "Error: " in front when the result is an error |
| Images (base64 or URL), also inside tool results | `image_url` parts on a user message |
| `tools` with an input schema | `tools` of type `function`; tools without a schema (server tools) are dropped |
| `tool_choice` auto, any, none, tool | `auto`, `required`, `none`, the named function |
| `max_tokens`, `temperature`, `top_p`, `stop_sequences` | The same, `stop` for the last |
| `stream: true` | `stream: true` with usage in the stream |

On the way back:

| The provider answers | Claude Code receives |
|---|---|
| `content` | Text blocks |
| `reasoning_content` (DeepSeek) or `reasoning` (OpenRouter, Ollama) | Thinking blocks |
| `tool_calls`, also when parallel calls arrive interleaved | `tool_use` blocks, each sent whole |
| `finish_reason` `length`, `tool_calls`, `content_filter`, other | `max_tokens`, `tool_use`, `refusal`, `end_turn` |
| `prompt_cache_hit_tokens` (DeepSeek) or `prompt_tokens_details.cached_tokens` | `cache_read_input_tokens`, counted apart from `input_tokens` |
| An `error` in the body, or no choice at all, even with status 200 | A failure: the next provider on a failover route, else an error |
| An error chunk in the middle of a stream | An error event, "&lt;provider&gt; stopped mid-answer: ...", never a cut answer marked complete |

## Set it up

1. Add the OpenAI-format provider, here DeepSeek's main endpoint from the ready-made list:

   ```text
   $ hrm provider add deepseek --base-url https://api.deepseek.com --format openai --models deepseek-flash,deepseek-v4-pro
   Key for deepseek:
   Added provider deepseek
   ```

   In the app: **Library › Connections › Add connection**, Service **DeepSeek**, type the models, paste
   the key, and leave **Test the connection before adding** on: DeepSeek is asked for a few tokens before the
   provider is saved (see [Add and remove router providers](https://github.com/abushanab-net/HarnessManager/wiki/Routing-providers)).

2. Put it on a route, alone or behind another provider:

   ```text
   $ hrm route add ds --providers deepseek
   Added route ds
   ```

3. Add a routed Claude Code account with one of the provider's models:

   ```text
   $ hrm add ds-claude --route ds --model deepseek-v4-pro
   Added ds-claude (Claude Code) at C:\Users\you\.claude-ds-claude
   ```

   In the app: **Accounts › Add account**, **Claude Code**, **Use an API key**, pick the route, type the model. Left
   empty, the account starts with the provider's first model, here `deepseek-flash`.

4. Start it with `hrm run ds-claude`, or **Start** on its row.

The short way in the app does all of this at once: **Accounts › Add account**, **Claude Code**, **Use an API key**, **A new key**, **DeepSeek**. It saves the connection and needs no route.

Nothing about the conversion needs a setting: the router converts whenever the provider's format is `openai`
and the caller is Claude Code or Pi. On a failover route mixing both formats, each provider gets its own shape,
so the same request can go out as Messages to the first provider and as Chat Completions to the second.

## Check that it works

Ask something in the tool, then look at `hrm router log` or at **Recent requests through the router** in
**Library › Connections**: a row with your account, the route, `deepseek`, status 200 and the tokens.

The token count in the log includes cache reads. A request that DeepSeek answered with 5,000 prompt tokens, 4,096
of them cache hits, is kept as 904 input tokens and 4,096 cache reads, and priced that way.

## Prices and cache hits

The router keeps each request's input, output, cache-read and cache-write tokens apart, because they are priced
apart. Prices come from the public models.dev catalog, downloaded at most once a day. DeepSeek's two models
have prices built in, from DeepSeek's own price page as read on 5 November 2026 (peak rates; DeepSeek's
off-peak discount is not applied), in US dollars per million tokens:

| Model | Input | Cache hit | Output |
|---|---:|---:|---:|
| `deepseek-flash` | 0.30 | 0.006 | 1.20 |
| `deepseek-v4-pro` | 1.32 | 0.044 | 3.96 |

These prices are what the [daily spend cap](https://github.com/abushanab-net/HarnessManager/wiki/Routing-run-and-watch-the-router#cap-a-days-spend)
counts with. A model id such as `deepseek/deepseek-v4-pro` (OpenRouter's) or `hm-deepseek--deepseek-v4-pro`
finds the same price.

## Undo it

Remove the account (`hrm remove ds-claude`), then the route and the provider if nothing else uses them
(`hrm route remove ds`, `hrm provider remove deepseek`).

## If it does not work

| What you see | Cause and fix |
|---|---|
| 404 on every request | The provider's base URL: an `openai` provider's URL ends where `/chat/completions` can be added, usually at `/v1` (DeepSeek's works with or without it) |
| "Model not found" from the provider | The model the request carried is not one the provider knows. List its models with `--models`; a request for an unlisted model then gets the first one |
| The tool reports "&lt;provider&gt; answered with an error: ..." | The provider answered 200 with an error inside. On a failover route the next provider gets the request |
| The tool reports "&lt;provider&gt; sent a reply that is not JSON: ..." | The base URL points at something that is not an API, such as a web page |
| The tool reports "&lt;provider&gt; stopped mid-answer: ..." | The provider broke off the stream. Ask again |
| Tool calls fail or come back empty | The model does not support tool calling at this provider. Choose a model that does |
