An API-key account is the simplest way to pay per token: one key, one endpoint, one tool. Say your team lead
gives you an Anthropic API key for the `shop-api` work, and you want Claude Code to use it while your personal
Max plan stays untouched. You add one API-key account, paste the key, and start it. Harness Manager keeps the
key in the system's credential store (Windows Credential Manager, the Keychain or the Secret Service), and
only the launched tool gets it.

Whether the router is involved depends on two settings of the account, its **endpoint** and its **opening
line**, and you never pick it yourself.

| The account has | Its requests go | What the tool receives |
|---|---|---|
| No endpoint, opening line kept | Straight to the vendor (Anthropic for Claude Code, OpenAI for Codex) | The key itself |
| An endpoint of its own, or an opening line removed or replaced | Through the local router, as the route `~` | The router's address and the router token; the key stays in the store |

This page covers both. For a gateway of your own, see
[Claude Code and Codex on your own model gateway](https://github.com/abushanab-net/HarnessManager/wiki/Claude-Code-and-Codex-on-your-own-model-gateway).

**When it is the wrong choice.** One API-key account sees one endpoint, and it cannot have a daily spend cap:
only routed accounts can. If you want a ceiling on what the key spends per day, a second provider when the
first fails, or one model list across providers, put the key on a
[provider](https://github.com/abushanab-net/HarnessManager/wiki/Routing-providers) and use a routed account
instead. The recipe
[A company API key with a daily cap of $20](https://github.com/abushanab-net/HarnessManager/wiki/Routing-recipes#a-company-api-key-for-claude-code-with-a-daily-cap-of-20)
walks through it.

## Before you start

- The key, and for an endpoint of your own its address and the model name it lists under `/v1/models`.
- Claude Code, Codex or Pi installed. Pi API-key accounts always need an endpoint and a model, and talk to it
  directly in the OpenAI completions format; they never use the router.

## A key straight to the vendor

### In the app

1. Open **Accounts**, press **Add account** and pick **Claude Code** (or **Codex**).
2. Choose **Use an API key**, then **A new key**, and keep the tool's own service, **Anthropic** (or **OpenAI**).
3. Paste the **API key**, and leave **Model** empty for the tool's own default.
4. Decide on **Keep this key for my other tools**:
   - On, the key becomes a connection under **Library › Connections**, any tool that can use it may pick it, and the
     account goes through the local router, so it can have a backup and a daily spend cap.
   - Off, only this account can use the key, and it goes straight to the vendor. That is the account this section is
     about.
5. Type an **Account name**, for example `team-ci`, and press **Test and add**.

![Step 2 of Add account for Claude Code: Use an API key is chosen with a new Anthropic key pasted, Keep this key for my other tools is off, and the account name is team-ci](https://github.com/abushanab-net/HarnessManager/wiki/images/routing/add-account-api-key.png)

**Advanced** shows the matching command as you type, and the folder the account gets (`~\.claude-team-ci` for Claude
Code). The new row on **Accounts** says **API key** under the name and **Pay per use** as its state, with what it
spent today at list prices: "≈ $0.42 today, billed per token".

### From the command line

```text
$ hrm add team-ci --api-key
API key:
Added team-ci (Claude Code) at C:\Users\you\.claude-team-ci
```

For Codex add `--harness codex`. In a script, set `HRM_API_KEY` instead of typing the key. Start it with
`hrm run team-ci` (this console) or `hrm start team-ci` (a new terminal), or **Start** on its row.

## An endpoint of your own, through the router by itself

Give the account a base URL, an opening line to remove or replace, or both. Claude Code's base URL stops before
`/v1`; Codex's ends in `/v1`.

In the app this is **Use my own server** in **Add account**: see
[Your own model gateway](https://github.com/abushanab-net/HarnessManager/wiki/Claude-Code-and-Codex-on-your-own-model-gateway). It saves the address as a connection
instead of keeping it inside the account. The opening line is under **Advanced**.

From the command line:

```text
$ hrm add gw-claude --api-key --base-url http://gateway.lan:8080 --model qwen3-coder --intro "You are a coding assistant."
API key:
Added gw-claude (Claude Code) at C:\Users\you\.claude-gw-claude

$ hrm add gw-codex --harness codex --api-key --base-url http://gateway.lan:8080/v1 --model qwen3-coder --intro=""
API key:
Added gw-codex (Codex) at C:\Users\you\.codex-gw-codex
```

`--intro "<text>"` replaces the line the tool names itself with, `--intro=""` removes it. Either one also
removes the tool's own ids from each request (Claude Code's billing line and `metadata`, Codex's
`client_metadata`). An opening line changed on a vendor key with no base URL sends that account through the
router too, to the vendor's own API.

The account's **Settings** tab changes all of it later: the **API key** section holds **New API key** with
**Replace key**, and **Base URL** and **Model** with **Save**; the **How the tool names itself** section holds
the opening line. A change applies the next time the account starts.

### What the router does for such an account

![An account with its own endpoint, through the local router: the tool talks to the router with a local token, and the router adds the gateway's key from the credential store](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/own-endpoint.png)

- The router starts with the account if it is not running yet. The tool gets
  `http://127.0.0.1:15731/r/~/<account>` as its base URL.
- Claude Code's requests carry the key as `x-api-key`, and also as a bearer token to any endpoint that is not
  Anthropic's. Codex's requests carry it as a bearer token.
- For an endpoint that is not Anthropic's or OpenAI's, the reasoning effort the tool sends is dropped, because
  gateways for open models often refuse the vendor's values. The endpoint's default applies.
- At launch Harness Manager asks `<base>/v1/models` (Claude Code) or `<base>/models` (Codex) for the model's
  context window (`max_model_len`, `context_length` or `context_window`), for three seconds at most. When the
  endpoint answers, the tool is told that size.
- The model you set is the only model this route serves: every request gets it.

## Check that it works

Start the account and ask the tool something. For a key straight to the vendor there is nothing on the router's
side; the account's row and page count its tokens once the tool has written them. For an account through the
router, the request also shows up in the router's log with the route `~` and the provider `~<account>`:

```text
$ hrm router log --limit 1
1796234508198 ~            gw-claude        ~gw-claude   qwen3-coder                   200      5ms    4200/48
```

The columns are the time (epoch milliseconds), route, account, provider, model, status, duration, and input and
output tokens. The same rows are under **Recent requests through the router** in **Library › Connections**.

## Change the key or undo it

| To | Command | In the app |
|---|---|---|
| Replace the key | `hrm key set <account>` | Account › **Settings** › **Replace key** |
| Delete the saved key | `hrm key delete <account>` | |
| Remove the account | `hrm remove <account>` (add `--delete-home` to delete its folder too) | The account's **⋯** › **Remove…** |
| Go back to the vendor directly | No command: use the app | Account › **Settings**: clear **Base URL**, set **Opening line** to "The tool's own" |

With [key sync](https://github.com/abushanab-net/HarnessManager/wiki/Sync-API-keys-between-your-computers) on,
a replaced or deleted key is replaced or deleted on your other computers too.

## If it does not work

| What you see | Cause and fix |
|---|---|
| ``error: no API key saved for 'team-ci'. Run `hrm key set team-ci`.`` | The key is not in this computer's credential store, for example on a second computer. Save it, or turn on key sync |
| `error: enter the API key`, or "Paste the API key first." in the dialog | The key field was empty |
| `error: a subscription login never passes through the router, so the line its tool names itself with cannot be changed` | `--intro` on an account without `--api-key` or `--route` |
| `error: 'pi-key' needs a model: hrm add pi-key --model <id>` or `needs the endpoint's base URL (--base-url)` | Pi API-key accounts need both. Remove the account and add it again with them |
| 401 "Missing or invalid API key" from the endpoint | The key is wrong or was replaced at the endpoint. Use **Replace key** |
| 404 on every request | Claude Code's base URL has `/v1`, or Codex's lacks it |
| `error: another program is using port 15731; choose another router port in Settings` | See [Run and watch the router](https://github.com/abushanab-net/HarnessManager/wiki/Routing-run-and-watch-the-router#the-port) |
