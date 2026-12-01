An API-key account behaves the same on every computer only if every computer has the key. With two computers
that is one paste on each, and it seems fine until the day the key changes. You replace it at the provider, save
the new one on the computer in front of you, and the laptop keeps the old key until a tool fails there in the
middle of a task. Keys for router providers, such as OpenRouter or a gateway of your own, have the same problem.

The usual workarounds stop at some point. A password manager keeps the key safe, but you still paste it on each
computer every time it changes. Putting keys in the shared sync folder would make them travel, and would also
hand them to anyone who can read that folder. Harness Manager's journal makes that worse: it is append-only and
the other computers keep copies, so a key written there could never be taken back. **Sync API keys** (version
1.15.0 and newer) lets keys travel, sealed with a key that only you carry from one computer to the next.

![How an API key travels: WORKSTATION seals its keys with the vault key into vault.bin, the folder, the hub or the direct connection carry it as ciphertext, and LAPTOP opens it with the same vault key](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/key-travel.png)

## How it works

- Each computer with key sync on keeps one file, `vault.bin`, holding the API keys of its accounts and router
  providers, sealed with the **vault key** (ChaCha20-Poly1305).
- That file goes the way your computers already sync: the shared folder, the hub or the direct connection. All
  three carry the same sealed bytes. The folder, the hub and any paired computer without the vault key only see
  ciphertext.
- The first computer makes the vault key and shows it once. You type it on each of the others. Pairing never
  passes it on.
- Each computer opens the others' vaults and saves the newer keys in its own credential store (Credential
  Manager, the Keychain, the Secret Service). The tools and the router read them from there as before.
- A key replaced or deleted on one computer is replaced or deleted on the others at their next sync round.

## Before you start

- **The computers already sync.** A shared folder, a hub or the direct connection, set up on the Computers page:
  see [Sessions across your computers](https://github.com/abushanab-net/HarnessManager/wiki/Sessions-across-your-computers).
- **The other computer has the same account.** A key belongs to one account and lands only on a computer that
  has that account. The simple way is to share the account list: Settings › Account list, a path in a OneDrive
  folder both computers sync. Two separate accounts that happen to have the same name never overwrite each
  other's key. A router provider's key needs a provider with the same id on the other computer.
- **A hub you host runs 1.15.0 or newer.** An older hub is skipped, and keys still travel through the folder and
  the direct connection.

## Set it up on two computers

![The steps: turn it on on WORKSTATION, save the vault key that is shown once, type it on LAPTOP, and the keys arrive at the next sync round](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/key-setup.png)

1. On the first computer, open **Computers** and turn on **Sync API keys**. Leave the field empty and press
   **Turn on**.

   ![The Sync API keys dialog, with an empty field for a vault key from another computer](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/keys-on.png)

2. The vault key is shown once. Save it in your password manager. With the vault key and a copy of a vault,
   anyone can read your keys, so treat it like a password.

   ![The vault key, eight groups of four characters, shown once](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/vault-key.png)

3. On the other computer, turn on **Sync API keys**, type the vault key and press **Turn on**.
4. The keys arrive at the next sync round, or straight away with **Sync now**. The row says how many keys the
   vault holds and how many are waiting for their account or provider.

   ![The Sync API keys row on the Computers page: on, with one key in the vault](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/keys-row.png)

The **⋯** next to the switch lists the keys in the vault, by name and never by value. From there you can also
show the vault key again, type another one, or make a new one.

![Keys in the vault: each key's kind, its name, and whether it is on this computer](https://github.com/abushanab-net/HarnessManager/wiki/images/docs/vault-list.png)

## An example: an office workstation and a laptop

Say you have a workstation at the office and a laptop at home. Both share the account list through OneDrive
and sync through a folder in the same OneDrive. You use an API-key account, `team-ci`, for Claude Code on
both, and your team replaces its API keys every 90 days.

On the workstation, turn key sync on and add the account. The key below is a sample:

```text
$ hrm computers keys on
key sync is on, with a new vault key:

    2IPI RHVV NORC 7D2R TJNY CJLF U2FH 5NG4

Type it on each other computer with `hrm computers keys enter`, and keep it in your password manager.

$ hrm add team-ci --api-key
```

On the laptop, type the vault key. The account is already there through the shared list, but its key isn't
until a sync round brings it:

```text
$ hrm computers keys enter
vault key:
key sync is on

$ hrm run team-ci
error: no API key saved for 'team-ci'. Run `hrm key set team-ci`.

$ hrm computers now
$ hrm computers keys status
key sync   on, vault key bfff8fbc
account   team-ci                          here

$ hrm run team-ci
```

Ninety days later you make a new key in the provider's console and save it on the workstation only:

```text
$ hrm key set team-ci
Saved the key for team-ci
```

At the laptop's next round, `hrm run team-ci` starts Claude Code with the new key. Deleting it works the same
way: `hrm key delete team-ci` on one computer removes it from the others too, and `hrm computers keys status`
then lists it as `deleted`.

## When a computer is lost

A lost computer still holds every key it received, and nothing can take them back. So:

1. On a computer you still have, open **⋯ › Make a new vault key** (`hrm computers keys rotate`), and type the
   new key on each computer that keeps key sync. Until you do, they go on sealing with the old key, which the
   lost computer has.
2. Forget the lost computer on the Computers page, and remove it from the hub if you use one.
3. Replace at each provider every key that **Keys in the vault** lists.

## What it does not do

- **Logins don't travel.** Subscription sign-ins stay on each computer: sign in there.
- **MCP server values don't travel.** The env and header values of MCP servers stay on each computer.
- **Turning it off doesn't delete anything.** New keys stop arriving, and the keys already saved stay. The vault
  key and `vault.bin` stay too, so turning it back on continues where it stopped.
- **It is off by default,** on every computer, and turns on only where you turn it on.

## From the command line

| Command | What it does |
|---|---|
| `hrm computers keys on` | Turn key sync on. The first computer makes the vault key and prints it once |
| `hrm computers keys enter` | Turn it on with the vault key from another computer (asked for, so it stays out of the shell history) |
| `hrm computers keys status` | On or off, the vault key's id, and every key in the vault, never a value |
| `hrm computers keys show` | Print the vault key, to type on another computer |
| `hrm computers keys rotate` | Make a new vault key, after a computer is lost |
| `hrm computers keys off` | Turn it off here. The keys already here stay |
