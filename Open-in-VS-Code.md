You have two projects open in VS Code. `web-console` belongs to work and `billing-api` to a client, and each has its own
Claude plan. The Claude Code and Codex extensions, though, use one login for every window.

**Open in VS Code** gives each window its own: one Claude account and one Codex account per folder, for the two
extensions. Harness Manager remembers the choice, so the next time is one click. It needs version 1.30.0 or later, VS Code,
and the Claude Code or Codex extension.

## Open a folder from Today

1. On **Today**, under **New session**, pick the folder with **Change**.
2. Set **Open in** to **VS Code**.
3. Click one Claude account, one Codex account, or one of each. Click an account again to let it go.
4. Press **Open … in VS Code**.

![Today with Open in set to VS Code: claude-client and codex-work are picked for the folder web-console, and the button reads Open web-console in VS Code](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/vscode-today.png)

If you pick only one account, the other extension stays on your main account.

## Open a project with one click

A pinned project's card on **Projects** has a VS Code line. The first time, press **Open in VS Code…** and pick the
accounts. After that the card shows them, and **Open in VS Code** opens the folder at once. **Change…** picks others.

![The Open in VS Code window: the folder, one list of accounts with how much of the week each has left, and claude-client picked; the Codex accounts are greyed out because the Codex extension is not installed](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/vscode-accounts.png)

An account that cannot be used is greyed out and says why: it is not logged in, or its extension is not installed.

## From the command line

```sh
hrm code ~/code/web-console --claude claude-work --codex codex-work
hrm code ~/code/web-console        # again, with the accounts remembered for it
```

## Change the accounts of an open window

An open window cannot change accounts. Save your work and close it, then open the folder again with the other account.
If Harness Manager says the folder may still be open and you did close it, press **I closed it, open now** (on the
command line, add `--closed`).

## After VS Code restarts

When VS Code itself restarts, for example for an update, it brings your folders back on your **main** accounts. Today
then shows **VS Code was restarted** with those folders. Close each window in VS Code, then press **Reopen**, or
**Change account…** to use another one.

## Good to know

- **Subscription accounts only** for now, not API keys or routed accounts.
- Windows you open yourself, outside Harness Manager, stay on your main accounts.
- To see which account a window uses, open the Claude Code or Codex panel in it: it shows the login.
- Checked with VS Code 1.151 on Windows. On macOS and Linux it is built but not yet tried.
- [Switch account at a limit](https://github.com/abushanab-net/HarnessManager/wiki/Switch-account-at-a-limit) does not cover VS Code windows: it watches only the sessions
  that Harness Manager starts in a terminal.
