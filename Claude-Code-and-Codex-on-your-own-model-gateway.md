Claude Code and Codex are built for their vendors' APIs. Harness Manager can point either of them at a model
gateway of your own instead, such as [MirbadLLM](https://github.com/samykabu/MirbadLLM) or any server that
speaks the Anthropic Messages or the OpenAI Responses format. You add an API-key account, give it the
gateway's address and a model, and decide what happens to the line the tool names itself with.

This page shows the steps in the desktop app. It needs Harness Manager 1.12.1 or later. The host
`gateway.lan` and the model `qwen3-coder` in the screenshots are examples; use your own.

## What you need

- The gateway's address and a key for it.
- The model's name as the gateway lists it under `/v1/models`.
- Claude Code or Codex installed. The tool cards in the dialog say "Installed" when they are.

## Add the Claude Code account

1. Open **Accounts** and press **Add account**.
2. Under **Tool** choose **Claude Code**, and under **Account kind** choose **API key**.
3. Fill in the fields:
   - **Name**: how the account is shown, for example `mirbad-claude`.
   - **API key**: the gateway's key. It is kept in the system's credential store, not in the account list.
   - **Endpoint**: the gateway's address **without** `/v1`, for example `http://gateway.lan:8080`.
   - **Model**: the model's name on the gateway.
   - **Opening line**: see [the opening line](#the-opening-line) below.
4. Press **Create**.

![The Add account dialog filled in for Claude Code: API key kind, an endpoint without /v1, a model, and the opening line replaced](https://github.com/abushanab-net/HarnessManager/wiki/images/own-gateway/add-claude.png)

## Add the Codex account

The steps are the same with **Codex** as the tool. One field differs: the **Endpoint** ends in `/v1`, for
example `http://gateway.lan:8080/v1`.

![The Add account dialog filled in for Codex: API key kind, an endpoint that ends in /v1, a model, and the opening line removed](https://github.com/abushanab-net/HarnessManager/wiki/images/own-gateway/add-codex.png)

## The opening line

Claude Code and Codex open every request with a line that names them ("You are Claude Code, ..."). Some
models and gateways answer differently, or refuse, when they see it. **Opening line** has three choices:

| Choice | What the gateway receives |
|---|---|
| **The tool's own** | The line as the tool sends it. |
| **Removed** | No such line. |
| **Replaced with** | Your own text from **Replacement**, for example "You are a coding assistant." |

With **Removed** or **Replaced with**, the tool's own ids leave the request too: the billing line and the
device and session ids.

## Start the accounts

Both accounts now sit on the Accounts page with their endpoint under the name. Press **Start** on a row to
open the tool in a new terminal, or open the account and use **Start in a folder...** to choose the folder
first.

![The Accounts page with mirbad-claude and mirbad-codex, each showing its endpoint and a Start button](https://github.com/abushanab-net/HarnessManager/wiki/images/own-gateway/accounts.png)

There is no provider or route to set up. An API-key account with an endpoint goes through Harness Manager's
local router by itself, and the router starts with the account. The tool receives the router's local address
and a local token. The gateway's key stays in the credential store and is added by the router on the way out.
For several providers behind one account, a fallback when one fails, or one model list across providers, see
[Routing](https://github.com/abushanab-net/HarnessManager/wiki/Routing).

![An account with its own endpoint, through the local router: the tool talks to the router with a local token, and the router adds the gateway's key from the credential store](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/own-endpoint.png)

## Change it later

Open the account and go to its **Settings** tab.

- **API key** holds **Base URL** and **Model**, and **Replace key** for a new key.
- **How the tool names itself** holds the opening line. Change it and press **Save**.

The change applies the next time the account is started.

![The Settings tab of mirbad-claude with the API key section: Base URL and Model](https://github.com/abushanab-net/HarnessManager/wiki/images/own-gateway/settings.png)

![The section How the tool names itself: Opening line set to Replaced with, and the replacement text](https://github.com/abushanab-net/HarnessManager/wiki/images/own-gateway/intro.png)

## What the router does for an endpoint of your own

- **Reasoning effort.** The effort value the tool sends is left out, because gateways for open models often
  refuse the vendor's values. The gateway's default applies.
- **Context window.** When the gateway reports the model's context window under `/v1/models`, the tool is
  told that size. Otherwise the tool assumes its vendor's size, which is usually too large for an open model.
- **Subscription logins** never pass through the router. This only concerns API-key and routed accounts.

## If it does not work

| What you see | Likely cause |
|---|---|
| 401 "Missing or invalid API key" | The key is wrong or was replaced on the gateway. Use **Replace key** on the Settings tab. |
| 404 on every request | The endpoint has `/v1` for Claude Code, or lacks it for Codex. |
| "Model not found" or similar | The **Model** field does not match a name under `/v1/models`. |
| The opening-line fields are missing | The account is a subscription account. The setting exists for API-key and routed accounts of Claude Code and Codex. |

## The same from the command line

```sh
hrm add mirbad-claude --api-key --base-url http://gateway.lan:8080         --model qwen3-coder --intro "You are a coding assistant."

hrm add mirbad-codex --harness codex --api-key --base-url http://gateway.lan:8080/v1         --model qwen3-coder --intro=""
```

`hrm add` asks for the key; in a script, set `HRM_API_KEY` instead.
