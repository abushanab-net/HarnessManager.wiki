Every coding tool keeps its setup in its own place and its own format. Claude Code reads MCP servers from a
JSON file, Codex from TOML, OpenCode and Antigravity from JSON files of their own; skills sit in each tool's
skills folder; the standing instructions are `CLAUDE.md` for Claude Code and `AGENTS.md` for the others. Add a
database MCP server to Claude Code on Monday, and on Wednesday Codex still does not have it. Copy a skill into
three folders, fix it in one, and the other two are now out of date.

The **Library** keeps each of these once and writes it into every tool you tick. You edit in one place; the
tools get it in their own format.

![Library, MCP servers tab: one server, pre, a stdio server running mcp-pre, ticked for Claude Code only, with a column per tool and the note that handwritten entries stay until you take them over](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/library-mcp.png)

The Library has five tabs: **MCP servers**, **Skills**, **System prompts**, **Apps** (see
[Keep your tools up to date](https://github.com/abushanab-net/HarnessManager/wiki/Keep-your-tools-up-to-date))
and **API keys & routing** (see [Routing](https://github.com/abushanab-net/HarnessManager/wiki/Routing)).

## MCP servers

An MCP server gives an agent a tool: a database, a browser, your issue tracker. Each row is one server, with a
tick box per tool and the number of servers each tool gets at the top of its column.

**Add a server**

1. **Library → MCP servers → Add MCP server**.
2. Give it a name (letters, digits, dots, dashes, underscores): it is the key in every tool's config.
3. Fill the **Form**: a **Local command (stdio)** with its arguments and environment variables, or an HTTP or
   SSE URL with headers. Or switch to **JSON** and paste the server as Claude Code writes it.
4. Under **Write to**, tick the tools that should have it, and **Save**.

![The Edit MCP server dialog for fs: the JSON view with an npx command for the filesystem server and an env value, Write to with Claude Code ticked and Codex, OpenCode, Antigravity, Pi and Oh My Pi not](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/mcp-edit.png)

A tick writes the server for every account of that tool. Let's say you add your issue tracker's server for `shop-api`
and tick Claude Code and Codex: your work and personal Claude accounts and your Codex account all have it the
next time they start.

**Already have servers in your tools?** **Import from apps** brings each tool's existing servers into the
Library, so you manage them from here from then on.

**Where did it go?** The ⓘ beside a server, or **⋯ → Where it is written**, lists each tool with the file it is
written to (`~\.claude.json`, `~\.codex\config.toml`, ...) and whether it is written there.

![Where the server fs is written: Claude Code, written, in ~\.claude.json; Codex, OpenCode, Antigravity, Pi and Oh My Pi, not written, each with its file](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/mcp-info.png)

**Secrets.** The values of environment variables and headers (a token, a password) are kept in the system's
credential store, not in the account list and not in backups. **⋯ → Copy as JSON** copies a server to paste
elsewhere.

**Entries you wrote by hand.** A server you added to a tool yourself is never removed. If one stands under a
name the Library also uses, it is left alone and counted at the top ("1 left alone"); edit and save it in the
Library to take it over, or remove the tool's own entry.

## Skills

A skill is a folder with a `SKILL.md` that teaches an agent one job: a review checklist, a release procedure.
The Library keeps each skill once, in `~/.agents/skills`, and links it into the skills folder of each tool you
tick, so a fix to the skill reaches every tool at once.

**Install a skill**

- **Install skill** takes a folder on this computer, or a GitHub link to a skill folder
  (`https://github.com/<owner>/<repo>/tree/<branch>/<path>`).
- **Discover** lists the skills in a few GitHub repositories (`anthropics/skills`,
  `ComposioHQ/awesome-claude-skills` and `cexll/myclaude` until you add your own). Type `owner/repository` and
  **Add** to list another one, search across them, tick the tools under **Install into**, and press **Install**
  on a skill.
- **Import from a tool** takes the skills a tool already has: their folders move to the shared store and are
  linked back, so nothing changes for the tool.

![Skills, Discover: three repositories, anthropics/skills, ComposioHQ/awesome-claude-skills and cexll/myclaude, Install into with Claude Code ticked, and each repository's skills with Install or Installed](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/skills-discover.png)

**Keep them current.** **Check for updates** looks at the source of every skill installed from GitHub; a skill
with a newer version gets an **Update** button.

When a tool's own skills folder holds a plain copy where a link should be, the page offers **Replace the copy
with links**. The copy moves into a `.hrm-backup` folder there, so nothing is lost.

## System prompts

The system prompt here is the instruction file a tool reads at the start of every session: `CLAUDE.md` for
Claude Code, `AGENTS.md` for Codex, OpenCode, Antigravity, Pi and Oh My Pi. Every account of a tool follows
the main account's file.

**System prompts** has a tab per tool. **The file now** shows the text in that file, marked **Live**. Under it
are the versions you saved: **New prompt** starts one, **Save** keeps it in the Library, and **Use this
prompt** (or **Write to the file**) puts it in the tool's file. A saved version says whether it is **In the
file**, or **Enabled, differs from the file** when someone edited the file since.

That is useful for the "two ways of working" case: a terse prompt for routine fixes and a careful one for
a migration week. Both stay saved; one click decides which one the tool reads.

## Tell agents about Harness Manager

The tick **Tell agents how to use hrm, in every account's prompt file** (or `hrm settings agent_hint true`; off
by default) adds a short block to the end of every account's prompt file, for every tool. It tells the agent
how to read `hrm list`, to use another account only when you allow it, and which `harness-manager` tools it
has. The block sits between Harness Manager's own marks, switching it off removes it again, and nothing else in
the file changes.

![System prompts for Codex with the tick on: the AGENTS.md file the Codex accounts follow, holding the user's own line and then the Harness Manager block between its marks](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/prompts-block.png)

This is the whole block:

```markdown
<!-- hrm:accounts:start -->
<!-- Written by Harness Manager; `hrm settings agent_hint false` removes it. -->
## Accounts (Harness Manager)
- When asked which account has room, run `hrm list --refresh --json` and compare the limit windows for the requested tool. The percentages are the share used, not left, and a missing limit means unknown, not free.
- Run work under another account only when the user has authorized that account for the task. See `hrm help run` for how to invoke it.
- Sessions Harness Manager starts have its `harness-manager` MCP tools: `family` shows how the related sessions (the one that started this one, the ones it started) are doing, `send` messages one of them, `inbox` and `ack` read the messages sent to you, `report` tells the family how far you got. Without them: `hrm family <session>` and `hrm tell <session> <text>`.
<!-- hrm:accounts:end -->
```

The `harness-manager` MCP server is not a Library entry: Harness Manager adds it to the sessions it starts, for
that launch only, and no account's files change. How sessions message each other is on
[Sessions across your computers](https://github.com/abushanab-net/HarnessManager/wiki/Sessions-across-your-computers).

## On your other computers

With sync on, **⋯ → Share with my other computers** on a server, a skill or a prompt offers it to your other
computers, which can bring it. With key sync on, a server's secret values travel too, sealed. One limit: if you
later empty one of those values here, the other computers keep theirs; empty it on each computer
([KL-18](https://github.com/abushanab-net/HarnessManager/wiki/Known-limits)).

## Good to know

- Harness Manager records in a ledger every entry it writes, and removes only its own. Your own servers, skills
  and settings are never removed.
- A tool hidden with **Show** on Library → Apps has no column here.

## From the command line

```sh
hrm mcp list
hrm mcp add issues --url https://mcp.example.com/mcp --header "Authorization: Bearer <token>"
hrm mcp enable issues codex                        # every Codex account; --profile <account> for one
hrm mcp import claude                              # bring Claude Code's own servers under management
hrm skills install https://github.com/<owner>/<repo>/tree/main/skills/review
hrm skills enable review claude
hrm skills check                                   # newer versions at their source
hrm prompts list
hrm prompts add codex "Migration week" --file .\careful.md
hrm sync                                           # bring every account in step now
```
