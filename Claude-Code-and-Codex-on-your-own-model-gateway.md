Claude Code and Codex are built for their vendors' APIs. Harness Manager can point either of them at a model
gateway of your own instead: a vLLM or similar server on your network, a company proxy, or any server that
speaks the Anthropic Messages or an OpenAI format. You add an account with **Use my own server**, give it the
gateway's address and a model, and decide what happens to the line the tool names itself with.

Here is the situation this page follows. Your team runs `qwen3-coder` on a GPU box at `gateway.lan:8080`, and
you want both Claude Code and Codex on it for `shop-api`, beside your normal subscription accounts. Two
accounts do it, one per tool, with no route to set up.

This page shows the steps in the desktop app. It needs Harness Manager 1.27.0 or later. The host
`gateway.lan` and the model `qwen3-coder` are examples; use your own.

## What you need

- The gateway's address, and a key if it asks for one.
- For Codex, a gateway that serves the OpenAI Responses API (`/responses`).
- Claude Code or Codex installed.

## Add the Claude Code account

1. Open **Accounts**, press **Add account** and pick **Claude Code**.
2. Choose **Use my own server** and type the **Server address**, for example `http://gateway.lan:8080`. When you
   leave the field, Harness Manager asks the gateway which format it takes and which models it has, and says so:
   "It answers, OpenAI-compatible, with 2 models. No key needed." With or without `/v1` is fine.
3. If the gateway asks for a key, type it in **Its key**. It is kept in the system's credential store, not in the
   account list.
4. Choose the **Model** from the list, or type its name.
5. Keep the **Account name** or type your own, for example `gw-claude`.
6. Under **Advanced** you can change the [opening line](#the-opening-line).
7. Press **Test and add**. The gateway is asked for a few tokens first. If that fails, nothing is added, and you can
   go back, try again, or choose **Add without testing**.

![Step 2 of Add account for Claude Code: Use my own server is chosen, the server address http://gateway.lan:8080 answers without a key, the model is qwen3-coder and the account name gw-claude](https://github.com/abushanab-net/HarnessManager/wiki/images/own-gateway/add-claude.png)

## Add the Codex account

The gateway is now saved as a connection, so for **Codex** choose **Use an API key** and pick it from the list
instead of typing the address again. The test tells you if the gateway cannot serve Codex.

## The opening line

Claude Code and Codex open every request with a line that names them ("You are Claude Code, ..."). Some
models and gateways answer differently, or refuse, when they see it. **Opening line** has three choices:

| Choice | What the gateway receives |
|---|---|
| **The tool's own** | The line as the tool sends it. |
| **Removed** | No such line. |
| **Replaced with** | Your own text from **Replacement**, for example "You are a coding assistant." |

With **Removed** or **Replaced with**, the tool's own ids leave the request too: the billing line and the
device and session ids. With **Replaced with** and nothing typed, **Test and add** stops with "Type the replacement
line first."

## Start the accounts

Both accounts now sit on the Accounts page. Press **Start** on a row to open the tool in a new terminal, or open the
account and use **Start in a folder…** to choose the folder first.

There is no route to set up. The account goes through Harness Manager's local router by itself, and the router
starts with the account. The tool receives the router's local address and a local token. A key for the gateway stays
in the credential store and is added by the router on the way out. The gateway is listed under **Library ›
Connections**, with the accounts that use it.

![An account with its own endpoint, through the local router: the tool talks to the router with a local token, and the router adds the gateway's key from the credential store](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/own-endpoint.png)

When the gateway is down, a **Backup** can take over: see [Failover](https://github.com/abushanab-net/HarnessManager/wiki/Routing-failover-routes). An
account like this can also have a [daily spend cap](https://github.com/abushanab-net/HarnessManager/wiki/Routing-run-and-watch-the-router#cap-a-days-spend).
For one model list across several gateways, see [Aggregate routes](https://github.com/abushanab-net/HarnessManager/wiki/Routing-aggregate-routes).

## Change it later

Open the account and go to its **Settings** tab.

- **Connection** shows what the account uses and holds its **Model**.
- **How the tool names itself** holds the opening line. Change it and press **Save**.

The gateway's address and key belong to the connection. To change them, press **Add connection** in **Library ›
Connections** and use the same id: it replaces the saved one for every account that uses it.

The change applies the next time the account is started.

## What the router does for an endpoint of your own

- **Reasoning effort.** The effort value the tool sends is left out, because gateways for open models often
  refuse the vendor's values. The gateway's default applies.
- **Context window.** When the gateway reports the model's context window under `/v1/models`, the tool is
  told that size. Otherwise the tool assumes its vendor's size, which is usually too large for an open model.
- **Subscription logins** never pass through the router. This only concerns API-key and routed accounts.

## Watch what it costs

The account's row on **Accounts** shows what it spent today at list prices, and its page shows tokens per day and by model. A model the price catalog does not know, such as a
model you serve yourself, has no list price, so its tokens are counted but not priced. For tokens per project and per account over time, see
[Monitor utilization](https://github.com/abushanab-net/HarnessManager/wiki/Monitor-utilization) and
[Project cost breakdown](https://github.com/abushanab-net/HarnessManager/wiki/Project-cost-breakdown).

## If it does not work

| What you see | Likely cause |
|---|---|
| 401 "Missing or invalid API key" | The key is wrong or was replaced on the gateway. Save the connection again with the new key. |
| 404 on every request | For Codex: the gateway does not serve `/responses`. For an account made with `--base-url`: the address has `/v1` for Claude Code, or lacks it for Codex. |
| "Model not found" or similar | The **Model** field does not match a name under `/v1/models`. |
| The opening-line fields are missing | The account is a subscription account. The setting exists for API-key and routed accounts of Claude Code and Codex. |

## The same from the command line

```sh
hrm provider add gateway --base-url http://gateway.lan:8080/v1 --format openai --models qwen3-coder --no-key

hrm add gw-claude --connection gateway --intro "You are a coding assistant."
hrm add gw-codex --harness codex --connection gateway --intro=""
```

Leave out `--no-key` when the gateway wants a key: `hrm provider add` then asks for it.
