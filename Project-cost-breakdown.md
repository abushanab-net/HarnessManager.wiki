"What did this project cost?" is hard to answer when the work ran through three accounts and two tools. A
subscription shows no price per request, an API key shows a bill per key, and neither knows what a project
is.

Harness Manager already reads every request your tools log, with the folder it ran in. It values each
request at API list prices and groups them by project, so the breakdown is there without any tagging work
up front.

![The Projects page: every project with its sessions, tokens, cost and share](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/projects.png)

## What you get

- **Every folder your tools ran in, as one list**: sessions, tokens, cost and each project's share of the
  total.
- **Across accounts and tools.** A project worked on from a work account and a personal one is one line.
- **Across computers**, when sync is on.
- **What runs there now**, and a pin for the projects you return to.

## Read one project

Open a project to see only its sessions. Rename a project, or merge two folders that are the same project
under different paths.

![One project opened, with only its sessions](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/project-sessions.png)

## Slice it further

- **By account and model.** The usage panel on **Accounts** splits tokens per day by account and by model,
  for 7, 14 or 30 days, and exports a CSV.
- **By your own labels.** Tag sessions and projects, then filter by tag: a client, a ticket, a kind of work.
- **By request.** The request log lists every model response with its tokens and cost.

![The usage panel: tokens per day, by account and by model](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/usage.png)

## Keep spending bounded

A routed account can have a **daily spend cap** (the ⋯ menu on the account). The account's row then shows
what is left of today's cap, and when it resets.

## How to read the numbers

- **List prices.** Cost is tokens multiplied by the public API price of the model, with cache reads and
  writes at their own rates. For an API key this is close to the bill. For a subscription it is the value
  of what the plan gave you, which is the number to hold against the plan's price.
- **Frozen when recorded.** A request keeps the cost it was valued at, so a later price change does not
  rewrite history.
- **Counted once.** Each account's logs are read once, also when computers sync.

## From the command line

```sh
hrm overview --days 30            # cost at list prices, requests, tokens, cache hit rate
hrm usage --days 30 --profile work
hrm requests --days 7 --limit 50  # every model response, newest first
hrm projects list
```
