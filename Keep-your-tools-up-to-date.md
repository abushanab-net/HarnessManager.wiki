Coding agents ship updates every few days, and each one arrives its own way: the vendor's installer, npm,
winget, Homebrew, Scoop or Chocolatey. It is easy to end up with two copies of the same tool on one computer,
an old one first on the PATH, and a bug that was fixed weeks ago still biting you in the terminal.

**Library → Apps** shows every copy of every tool on this computer, how it was installed, its version and the
newest one from its vendor, and runs the update in a terminal you can watch.

![Library, Apps tab: six tools installed, each with its path, the installed version, the newest version (not checked yet), how it was installed (npm or manual), an Update button and a Show switch; below, Harness Manager 1.22.1 with an update available](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/apps.png)

## What the page tells you

- **One line on top**: how many tools are installed, how many have an update, and when the newest versions
  were last checked.
- **Installed**: each tool with the path of the copy your terminals run, its version, the **Newest** one (in
  amber when it is newer), **Installed by** (the vendor's installer, npm, winget, Homebrew, Scoop, Chocolatey,
  or manual; "updates itself" when the vendor's installer keeps it current), the action, and a **Show** switch.
- **A tool installed twice** gets a warning bar: which copy your terminals run, where the other one is and
  its version, and **Remove the ... copy…**. The second copy is also listed under the first.
- **Not installed**: the tools you do not have yet, with **Install…** (the vendor's installer or a package
  manager you have) or a link to the website.

The **Show** switch hides a tool you do not use from Accounts, MCP servers, Skills and System prompts. It does
not uninstall anything.

## When the versions are checked

The check asks each vendor for its newest version. It runs:

- when you press **Check for updates** on the page, at any time;
- at launch and every hour, when **Settings → Updates → New versions of your tools** is on (off by default).
  **Library** in the rail then shows how many tools have an update.

A tool that updated itself since the last check is never shown as behind. Claude Code installed with the
vendor's installer updates itself in the background, for example; if it is already on 2.1.346 and the last
check said 2.1.340 was the newest, the page says **Up to date**, not "update to 2.1.340".

## Update a tool

1. Open **Library → Apps**. A tool with an update shows **Update to x.y.z**.
2. Press it. If consoles are running that tool, Harness Manager says so first, because a running tool can hold
   its own files open and the update may fail on them.
3. Watch the terminal: it runs the update command of the way the tool was installed (`npm install -g ...`,
   `winget upgrade ...`, the vendor's own command). The page follows the tool's version for two minutes and
   redraws when it changes.

The **⋯** of a tool has the rest: the update command to copy instead, reinstall with the vendor's installer,
open its folder, copy its path, and **Uninstall…**. Uninstalling keeps the tool's accounts, settings and
sessions, so installing it again picks them up.

## Harness Manager itself

The card at the bottom says which version you run and whether a newer one is available. The app checks at
launch and every hour, and installs only updates signed by the release key; **Update settings** opens
**Settings → Updates**, where **Update and restart…** installs one that is waiting. The version in use is also
at the bottom of the rail.

## Good to know

- Harness Manager runs the update command of the way the tool was installed. It does not replace your package
  manager, and it does not pin versions.
- The newest versions come from each vendor, so the check needs a network connection. A vendor that does not
  answer shows **could not check**, with the reason on hover.

## From the command line

```sh
hrm harnesses        # the supported tools and which are installed here
```
