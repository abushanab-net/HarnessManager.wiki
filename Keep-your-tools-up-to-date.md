Coding agents ship updates every few days, and each one arrives its own way: the vendor's installer, npm,
winget, Homebrew, Scoop or Chocolatey. It is easy to end up with two copies of the same tool on one
computer, an old one first on the PATH, and a bug that was fixed weeks ago.

The **Apps** page shows every copy of every tool on this computer, how it was installed, its version and
the newest one from its vendor.

![The Apps page: each tool with its installed version, the newest version and how it was installed](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/apps.png)

## What you get

- **One status line**: how many tools are installed and how many have an update.
- **Every copy listed.** When a tool is installed twice, both copies show, with the way each was installed.
  The duplicate can be removed from here.
- **Updates you can watch.** **Update** runs the tool's own update command in a terminal, so you see what
  it does. The command can be copied instead.
- **Install a missing tool** the same way, with the vendor's installer or a package manager you have.

## Update a tool

1. Open **Apps**. Tools with an update are marked.
2. Press **Update** on the tool. If consoles are running it, Harness Manager says so first, because a
   running tool can hold its own files open.
3. Watch the terminal. The page follows the tool's version and redraws when it changes.

## Harness Manager itself

The app checks for a new version at launch and every hour, and installs only updates signed by the release
key. The version in use is at the bottom of the sidebar.

## Good to know

- Harness Manager runs the update command of the way the tool was installed. It does not replace your
  package manager or pin versions.
- The newest versions come from each vendor, so the page needs a network connection to compare.

## From the command line

```sh
hrm harnesses        # the supported tools and which are installed
```
