Claude Code and Codex are built for their vendors' APIs. Harness Manager can point either of them at a model
gateway of your own instead: a vLLM or similar server on your network, a company proxy, or any server that
speaks the Anthropic Messages or the OpenAI Responses format. You add an API-key account, give it the gateway's
address and a model, and decide what happens to the line the tool names itself with.

Here is the situation this page follows. Your team runs `qwen3-coder` on a GPU box at `gateway.lan:8080`, and
you want both Claude Code and Codex on it for `shop-api`, beside your normal subscription accounts. Two API-key
accounts do it, one per tool, with no provider or route to set up.

This page shows the steps in the desktop app. It needs Harness Manager 1.12.1 or later. The host
`gateway.lan` and the model `qwen3-coder` are examples; use your own.

## What you need

- The gateway's address and a key for it.
- The model's name as the gateway lists it under `/v1/models`.
- Claude Code or Codex installed. The tool cards in the dialog show the installed version ("v1.0.0").

## Add the Claude Code account

1. Open **Accounts** and press **Add account**.
2. Under **Tool** choose **Claude Code**, and under **Account kind for Claude Code** choose **API key**.
3. Fill in the fields:
   - **Name**: how the account is shown, for example `gw-claude`. The dialog shows the folder it creates.
   - **API key**: the gateway's key. It is kept in the system's credential store, not in the account list.
   - **Endpoint**: the gateway's address **without** `/v1`, for example `http://gateway.lan:8080`.
   - **Model**: the model's name on the gateway.
   - **Opening line**: see [the opening line](#the-opening-line) below.
4. Press **Create**.

![The Add account dialog for a Claude Code API-key account: Claude Code and API key chosen, a name and the key typed, the Endpoint and Model fields still empty, Opening line set to Replaced with and the replacement You are a coding assistant., and the CLI equivalent at the bottom](https://github.com/abushanab-net/HarnessManager/wiki/images/own-gateway/add-claude.png)

## Add the Codex account

The steps are the same with **Codex** as the tool. One field differs: the **Endpoint** ends in `/v1`, for
example `http://gateway.lan:8080/v1`.

## The opening line

Claude Code and Codex open every request with a line that names them ("You are Claude Code, ..."). Some
models and gateways answer differently, or refuse, when they see it. **Opening line** has three choices:

| Choice | What the gateway receives |
|---|---|
| **The tool's own** | The line as the tool sends it. |
| **Removed** | No such line. |
| **Replaced with** | Your own text from **Replacement**, for example "You are a coding assistant." |

With **Removed** or **Replaced with**, the tool's own ids leave the request too: the billing line and the
device and session ids. With **Replaced with** and nothing typed, **Create** stops with "Type the replacement
line first."

## Start the accounts

Both accounts now sit on the Accounts page, marked **API key** under their names and **Pay per use** as their
state. Press **Start** on a row to open the tool in a new terminal, or open the account and use **Start in a
folder…** to choose the folder first.

There is no provider or route to set up. An API-key account with an endpoint goes through Harness Manager's
local router by itself, and the router starts with the account. The tool receives the router's local address
and a local token. The gateway's key stays in the credential store and is added by the router on the way out.

![An account with its own endpoint, through the local router: the tool talks to the router with a local token, and the router adds the gateway's key from the credential store](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/own-endpoint.png)

For a fallback when the gateway is down, one model list across several gateways, or a daily spend cap, add the
gateway as a provider and use a routed account instead: see
[Routing](https://github.com/abushanab-net/HarnessManager/wiki/Routing) and
[Routing recipes](https://github.com/abushanab-net/HarnessManager/wiki/Routing-recipes).

## Change it later

Open the account and go to its **Settings** tab.

- **API key** holds **New API key** with **Replace key**, and **Base URL** and **Model** with **Save**.
- **How the tool names itself** holds the opening line. Change it and press **Save**.

The change applies the next time the account is started.

## What the router does for an endpoint of your own

- **Reasoning effort.** The effort value the tool sends is left out, because gateways for open models often
  refuse the vendor's values. The gateway's default applies.
- **Context window.** When the gateway reports the model's context window under `/v1/models`, the tool is
  told that size. Otherwise the tool assumes its vendor's size, which is usually too large for an open model.
- **Subscription logins** never pass through the router. This only concerns API-key and routed accounts.

## Watch what it costs

An API-key account's row on **Accounts** shows what it spent today at list prices ("≈ $0.30 today, billed per
token"), and its page shows tokens per day and by model. A model the price catalog does not know, such as a
model you serve yourself, has no list price, so its tokens are counted but not priced. For tokens per project and per account over time, see
[Monitor utilization](https://github.com/abushanab-net/HarnessManager/wiki/Monitor-utilization) and
[Project cost breakdown](https://github.com/abushanab-net/HarnessManager/wiki/Project-cost-breakdown).

## If it does not work

| What you see | Likely cause |
|---|---|
| 401 "Missing or invalid API key" | The key is wrong or was replaced on the gateway. Use **Replace key** on the Settings tab. |
| 404 on every request | The endpoint has `/v1` for Claude Code, or lacks it for Codex. |
| "Model not found" or similar | The **Model** field does not match a name under `/v1/models`. |
| The opening-line fields are missing | The account is a subscription account. The setting exists for API-key and routed accounts of Claude Code and Codex. |

## The same from the command line

```sh
hrm add gw-claude --api-key --base-url http://gateway.lan:8080 --model qwen3-coder --intro "You are a coding assistant."

hrm add gw-codex --harness codex --api-key --base-url http://gateway.lan:8080/v1 --model qwen3-coder --intro=""
```

`hrm add` asks for the key; in a script, set `HRM_API_KEY` instead.
