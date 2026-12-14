"What did this project cost?" is hard to answer when the work ran through three accounts, two tools and two
computers. A subscription shows no price per request, an API key shows a bill per key, and neither knows what
a project is.

Harness Manager already reads every request your tools log, with the folder it ran in. It values each request
at API list prices and groups the sessions by project, so the breakdown is there without any tagging up front.
A project is a folder's git repository, keyed by its remote when it has one: `shop-api` cloned to
`D:\Projects\shop-api` on your WORKSTATION and to `~/code/shop-api` on your LAPTOP is one project.

## Pinned: the projects you come back to

**Projects** opens on **Pinned**: one card per pinned project, in the order you pinned them. A session that
updates does not reshuffle them, so `shop-api` stays first on Monday whatever you touched on Sunday.

![The Pinned tab: the platform-gitops card with 4 sessions in 30 days, none running, 2.9k tokens and $0.02 at list prices, tokens a day, the three accounts that worked in it, its latest sessions each with Resume, and New session with codex-main](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/projects-pinned.png)

Each card gives the project's sessions, what runs in it now, its tokens and cost at list prices for the range
(**7 d**, **30 d** or **All**), its tokens a day, the accounts that worked in it (with the time to their weekly
reset), and its latest sessions with **Resume**. **New session with...** starts the account with the most room
in the project's folder; the ▾ beside it picks another one.

To pin a project, press **Pin project** on any of its sessions, or choose one of the projects that ran lately
from the empty card. A pinned project also stands on the shelf of **Today** and **Sessions**, ready for a new
session in its folder.

## All projects: where the tokens and the cost went

**All projects** lists every project that ran in the range. The tiles at the top give the tokens, the cost at
list prices with a daily average, how many projects and accounts, the sessions running now, and the busiest
project with its share.

![All projects, all time on two computers: the tiles show 5.3k tokens, $0.03 at list prices, 2 projects on 3 accounts, 1 session running in platform-gitops; the table gives platform-gitops 100% of the tokens, $0.03 at 94% priced, 3 sessions on 2 accounts and 1 live, with a dot per computer](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/projects.png)

Each row has its share (of **Tokens**, **Cost** or **Sessions**, as you choose), the cost, the tokens, the
sessions and how many accounts ran them, its activity per day and when it was last active, with a dot for each
computer it ran on. **Sort** by **Active**, **Cost**, **Tokens** or **Name**. The ▷ starts a new session in
the project, the pin pins it, and **⋯** has **Rename project**, **Merge into another project**, **Tags…** and
**Reset name**.

**Merge** is for one project under two keys: a folder that was copied before it had a remote, say, and the
clone that has one. After the merge both count as one.

## One project: its sessions across computers

A click on a project opens its sessions, from every account, tool and computer, as one list. The head says
the cost at list prices, the tokens, the sessions and the accounts, and **Start here** offers the best-placed
account (with the others beside it) to start a new session in its folder.

![The platform-gitops project: $0.02 at list prices, 2.9k tokens, 4 sessions on 3 accounts; Start here with Codex with codex-main; a 7-day chart, each account's sessions and share, the two folders it ran in, and the session list with the inspector of Fix the flaky build open on the right](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/project-sessions.png)

- **Accounts** gives each account's number of sessions and their share, and **Folders** the paths the project
  ran in, on this computer and the others.
- **Range**, **Group by** (Date, Account, Tool, Tag), the **Accounts** filter and the **Tags** filter narrow
  the list.
- A click on a session shows its account, tool, model, computer, length and tokens beside the list, with
  **Resume** and **Open transcript**.
- A session from another computer can be read here, and resumed here as a fork. When the project's folder is
  not on this computer, starting a new session there tells you so: clone it, or start it on the computer that
  has it.

For the weekly question "which accounts and models did `shop-api` use, at what cost", follow the steps in
[Utilization per project](https://github.com/abushanab-net/HarnessManager/wiki/Monitor-utilization#utilization-per-project).

## Slice it further

- **By account and model.** **Usage** splits the tokens of a period by project, by account and by model, and
  exports a CSV.
- **By your own labels.** Tag sessions and projects, then filter by tag: a client, a ticket, a kind of work.
- **By request.** **Today** → the request log lists every model response with its account, model, computer,
  tokens and cost.

## Keep spending bounded

A routed account can have a **daily spend cap** (**⋯ → Daily spend cap…** on the account). The account's row
then shows what is left of today's cap, and at the cap the router stops answering for it until midnight.

## How to read the numbers

- **List prices.** Cost is tokens multiplied by the public API price of the model, with cache reads and writes
  at their own rates. For an API key this is close to the bill. For a subscription it is the value of what the
  plan gave you, which is the number to hold against the plan's price.
- **Priced share.** "94% priced" means some tokens went to a model with no list price; they are counted in the
  tokens but not in the cost.
- **Frozen when recorded.** A request keeps the cost it was valued at, so a later price change does not
  rewrite history.
- **Counted once.** Each request is merged by its id, also when computers sync.
- **Not split by model.** A project's cost is one figure. A session shows its model and tokens, but there is no
  table of one project's cost per account and per model.

## From the command line

```sh
hrm projects list --days 7                          # each project: sessions, tokens, list-price cost, key
hrm sessions --project github.com/example/shop-api --days 7 --group account
hrm projects merge <key> <into>                     # count two keys as one project
hrm tag project github.com/example/shop-api client-acme
hrm overview --days 30                              # cost at list prices, requests, tokens, cache hit rate
hrm requests --days 7 --limit 50                    # every model response, newest first
```
