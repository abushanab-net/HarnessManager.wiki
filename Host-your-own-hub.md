Say you work from three places. WORKSTATION sits at home, LAPTOP travels with you, and OFFICE-PC waits at the second
office. You want one list of sessions, one set of usage numbers, and a session you started at home that you can pick up
on the laptop in a hotel. The three computers are never on the same network, and you don't run a VPN between them.

A shared folder can do part of this, if all three already sync the same OneDrive or Google Drive. The direct connection
can't: it needs the computers to reach each other, on one network or over a VPN. A **hub** is the third way. It's a
small service you run on a server of your own (a VPS, a virtual private server you rent by the month), and every
computer talks to it over HTTPS from wherever it is. This page is about setting one up and living with it. For what
sync does once it runs, see [Sessions across your computers](https://github.com/abushanab-net/HarnessManager/wiki/Sessions-across-your-computers).

## Do you need a hub?

Harness Manager has three ways to connect computers. Pick by where your computers are, not by which sounds best.

| | A shared folder | Direct connection | A hub you host |
|---|---|---|---|
| **Works when** | Every computer syncs the same OneDrive, Google Drive, SMB share or NAS | The computers reach each other: one network, or a VPN | Every computer reaches the internet |
| **You run** | Nothing. The cloud service carries the files | Nothing. Pair each two computers once with a six-digit code | A VPS with Docker and a domain name |
| **Changes arrive** | When the cloud service syncs the files | Within seconds while both apps run | Within seconds through the hub's live events, or every 30 seconds |
| **What sees your data** | Whoever can read the folder. Your history sits there unencrypted | Only the paired computers, over TLS | The hub stores only sealed data it cannot open |
| **Runs with the others** | It's the folder or the hub, one at a time | Yes, beside either | It's the folder or the hub, one at a time |

So if your computers already share a cloud folder and you are fine with that service holding your history in plain
files, the folder is the least work. If they sit on one network, turn on the direct connection and you may never
need anything else. The hub earns its keep in the case from the top of this page: computers scattered across networks,
no VPN, and you'd rather your session history didn't sit readable in someone's cloud.

## What the hub sees, and what it never sees

Everything a computer sends to the hub is sealed first with the **ring key**, a secret that only your computers hold.
The hub stores the sealed bytes and hands them to your other computers, which open them. It can't open them itself,
and neither can anyone who copies its disk.

![The hub picture: WORKSTATION at home, LAPTOP on the road and OFFICE-PC at the second office push their sealed journals to Caddy on your VPS and pull the others'; Caddy passes them to hrm-hub, which keeps sealed blobs, device records, sizes and times in the hub-data volume and never sees a prompt, a transcript in clear or an API key](https://github.com/abushanab-net/HarnessManager/wiki/images/computers/hub-picture.png)

What it **does** see, because it needs it to do its job:

- **Device records.** Each computer's name, id, system, app version, public key, and the folders of the projects it
  has worked in (`D:\code\shop-api`, say). They are signed by the computer, not encrypted, by design.
- **Sizes and times.** How much each computer sent and when, and when it was last heard from.
- **Addresses for the direct connection.** With **Connect directly** on, a computer also leaves its local network
  addresses and port there, so its paired computers can try to find it.

What it **never** sees: a prompt, a reply, a transcript, a usage record, a limit reading, an API key, or the ring key.
Usage, sessions, presence (what runs where) and transcripts are sealed with the ring key. API keys, when you turn on
[Sync API keys](https://github.com/abushanab-net/HarnessManager/wiki/Sync-API-keys-between-your-computers), are
sealed a second way, with a vault key the hub never gets either.

## Set it up on a VPS

You need a VPS with Docker (Compose v2) and ports 80 and 443 open, and a domain name you control. The repository ships
everything in `deploy/hub`: the hub (`hrm-hub`) and Caddy in front of it, which gets a Let's Encrypt certificate by
itself. The example uses `hub.example.com`; use your own name.

1. **Point the name at the VPS.** At your DNS provider, add an A record (or AAAA for IPv6) for `hub.example.com` with
   the VPS's address. Do this first: Caddy asks for the certificate the first time it starts.
2. **Get the files.** On the VPS, clone the repository (or copy the `deploy/hub` folder) and go into it:

   ```sh
   git clone https://github.com/abushanab-net/HarnessManager.git
   cd HarnessManager/deploy/hub
   ```

3. **Make the admin token.** It's the password that lets your first computer in. Make it long and random:

   ```sh
   openssl rand -hex 32
   ```

4. **Fill in `.env`.** Copy the example and set the two values:

   ```sh
   cp .env.example .env
   ```

   ```ini
   HUB_DOMAIN=hub.example.com
   HUB_ADMIN_TOKEN=<the 64 characters openssl printed>
   ```

   Keep that token in your password manager. You need it once for the first computer, and again if you ever have to
   remove a lost computer from the hub.
5. **Start it.**

   ```sh
   docker compose up -d
   ```

6. **Check it answers.** From any computer:

   ```sh
   curl https://hub.example.com/health
   ```

   The answer is `ok`. If it isn't, see [When something goes wrong](https://github.com/abushanab-net/HarnessManager/wiki/Host-your-own-hub#when-something-goes-wrong).

The optional lines in `.env` are worth knowing about. `HUB_TAG` pins the image to a release instead of `latest`.
`HUB_MAX_BLOB_MB` (64 by default) is the biggest single piece the hub accepts. `HUB_RETAIN_MB` (2048 by default) is how
much journal the hub keeps per computer before it drops that computer's oldest chunks, never the newest.

## A VPS that already runs a reverse proxy

Maybe your VPS already serves other things behind a reverse proxy such as Traefik or Pangolin, and that proxy owns ports
80 and 443. Then the bundled Caddy can't start, and it doesn't need to: your proxy already does its job. Run only the
`hrm-hub` container, put it on the proxy's Docker network with no published ports, and add a route for the hub's name.

Here is a `docker-compose.yml` for that case. The network name `proxy` is an example: use the one your proxy's
containers are on (`docker network ls` lists them).

```yaml
services:
  hrm-hub:
    image: ghcr.io/abushanab-net/hrm-hub:latest
    restart: unless-stopped
    environment:
      HUB_ADMIN_TOKEN: "${HUB_ADMIN_TOKEN}"
    volumes:
      - hub-data:/data
    networks: [proxy]
    # no ports: the proxy reaches the hub on the Docker network, at hrm-hub:8787

volumes:
  hub-data:

networks:
  proxy:
    external: true
```

Put `HUB_ADMIN_TOKEN` in a `.env` beside it, as above, then `docker compose up -d`.

Now tell the proxy about it: requests for `hub.example.com` go to `http://hrm-hub:8787`. With Traefik that's a few labels
on the service; the entry point and certificate resolver names below are examples, so use the ones your Traefik has:

```yaml
    labels:
      - traefik.enable=true
      - traefik.http.routers.hrm-hub.rule=Host(`hub.example.com`)
      - traefik.http.routers.hrm-hub.entrypoints=websecure
      - traefik.http.routers.hrm-hub.tls.certresolver=letsencrypt
      - traefik.http.services.hrm-hub.loadbalancer.server.port=8787
```

With Pangolin, or any other proxy, add a route for the hub's name whose target is the `hrm-hub` container on port 8787.
Two things matter whatever the proxy: it terminates TLS for the hub's name, and it lets WebSocket connections through,
because the computers keep one open to hear about changes as they happen. Without it they still sync, but by asking
every 30 seconds, and the hub's row says **polling** instead of **live**.

Check it the same way: `curl https://hub.example.com/health` answers `ok`.

## Join the first computer

Start with the computer you sit at most, WORKSTATION in our example. It joins with the admin token, and it makes the
ring key.

1. Open **Settings › Computers and sync** (or the computer name at the top left › **Computers and sync…**).
2. In **How your computers sync**, find **A hub you host** and press **Join with a code…**.

   ![The Computers page with sync off: this computer alone in the table, and under How your computers sync the rows A shared folder with Choose…, A hub you host with Join with a code…, then Carry transcripts, Share what runs here and Connect directly](https://github.com/abushanab-net/HarnessManager/wiki/images/computers/computers-page.png)

3. Type the **Address**, `https://hub.example.com`. Leave **Code** empty, paste the admin token into **Admin token
   (first computer)**, and press **Join**.
4. **Your recovery key** opens: eight groups of four letters and digits. That's the ring key in a form you can type.
   Save it in your password manager, then press **I saved it in my password manager**.

Take step 4 seriously. Anyone with the recovery key and a copy of the hub's data can read your history. And if every
computer you own were reinstalled at once, the recovery key is the only way back into what the hub holds. You can show
it again later from **A hub you host › ⋯ › Show the recovery key…**.

The hub's row now says **In use**, with the address, how many computers it holds, and **live** or **polling**.

## Invite the other computers

The admin token is for the first computer. Every other one joins with a six-digit code from a computer that's already
on the hub, good for ten minutes and for one computer.

1. On WORKSTATION, press **Invite a computer…** on the hub's row. A code shows, say `482 915`, with the hub's address.
2. On LAPTOP, open **Settings › Computers and sync**, press **Join with a code…** under **A hub you host**, type the
   address and the code, and press **Join**.
3. LAPTOP now needs the ring key, or it can't open anything the others sent. **Enter the recovery key** opens by
   itself: type the eight groups (case, spaces and dashes don't matter) and press **Save**.

If LAPTOP and WORKSTATION were paired for the direct connection before, LAPTOP already has the ring key: pairing carries
it, and step 3 is skipped. Then do the same for OFFICE-PC, with a new code.

A computer that shows a red **No recovery key** pill on the hub's row joined but can't read or write the hub yet. Press
**Enter the recovery key…** there.

## One way to sync at a time

Here's the rule that trips people up. A computer syncs through **the folder or the hub**, never both. Joining a hub
switches that computer from the folder to the hub; choosing a folder switches it back, and the hub row then reads
"joined, not in use" with a **Use the hub** button that goes back without a new code. The **direct connection** is
different: it's a separate switch, **Connect directly**, and it runs alongside either one.

Whatever you switch to, nothing is lost. Each computer's history is a journal, and the journal is the same on every
transport. What one computer already merged from the others stays on it.

What this means while you move computers from a folder to a hub: a computer on the hub and one still on the folder
stop hearing from each other. Say you move WORKSTATION and LAPTOP on Monday and OFFICE-PC on Wednesday. Until Wednesday,
OFFICE-PC's sessions don't show on the other two, and theirs don't show on it. Two ways around that:

- **Move them all in one sitting.** Invite codes last ten minutes; three computers take a coffee.
- **Keep the direct connection on between the ones that can reach each other.** Paired computers that reach each
  other exchange their journals directly whatever the folder or the hub does, and pass along the journals of the
  computers they both know.

Before you move anything, **update every computer**, the older ones first. Messages between computers (Tell, and
the `harness-manager` tools sessions use to talk across computers) go through the hub or the folder only from
version 1.22. An older computer takes messages over the direct connection only, so it goes quiet the day it moves
to the hub. The hub itself needs a recent release for two things:

| To carry | The hub must run |
|---|---|
| Journals, presence, transcripts, messages between computers | Any release |
| API keys, with Sync API keys on | 1.15.0 or newer |
| The accounts you share with your other computers | 1.18.0 or newer |

An older hub is simply skipped for what it doesn't carry. Keys and accounts then travel through the direct connection,
and through the folder for computers on one.

## Keep it running

**Updates.** On the VPS, in the folder with your `docker-compose.yml`:

```sh
docker compose pull && docker compose up -d
```

The computers reconnect by themselves. If you pinned `HUB_TAG`, change it first.

**Backups.** Everything the hub keeps is in the `hub-data` volume (mounted at `/data`: `hub.db` and the `blobs/`
folder). Back it up with the rest of your VPS if you like, but know what losing it costs: nothing your computers don't
already have. Each computer keeps its own journal and pushes it again to an empty hub. What you would redo is joining:
the first computer with the admin token, the others with codes. The recovery key stays the same as long as one of your
computers still has it.

The other side of that coin: the hub keeps up to `HUB_RETAIN_MB` of journal per computer, then drops the oldest chunks.
A computer that joins much later can then miss the start of another's history, and that computer's row says **Part
of this computer's history is missing here.** Raise `HUB_RETAIN_MB` if that matters to you.

## Leave a hub

On the computer that leaves, open **A hub you host › ⋯ › Leave the hub…** and confirm. This computer's record and token
go from the hub, sync turns off here, and the history it merged and the recovery key stay on it. To sync again, choose
a folder or join a hub.

If the hub can't confirm the removal, because it was down or the token came from an older version, the app says so
plainly instead of claiming success, and tells you how to finish:

![The Computers page after leaving: a yellow banner says sync through the hub stopped but the hub at https://hub.example still lists this computer, because its token came from an earlier version; the hub row says Join your hub again to keep syncing](https://github.com/abushanab-net/HarnessManager/wiki/images/computers/hub-leave-still-listed.png)

A computer you lost can't leave by itself. Remove it with the admin token: list the hub's computers to find its id,
then delete it.

```sh
curl -H "Authorization: Bearer <admin token>" https://hub.example.com/v1/devices
curl -X DELETE -H "Authorization: Bearer <admin token>" https://hub.example.com/v1/devices/<its id>
```

Then **Forget…** it on the Computers page of each computer you keep. If it had Sync API keys on, also follow
[When a computer is lost](https://github.com/abushanab-net/HarnessManager/wiki/Sync-API-keys-between-your-computers#when-a-computer-is-lost).

## When something goes wrong

**"the hub did not accept the admin token; check it and try again"**

The token you pasted isn't the one the hub was started with. The app ignores spaces and line breaks around it, but
not anything else: a quote mark copied from `.env`, the `HUB_ADMIN_TOKEN=` in front, a character lost at the end. On
the VPS, `docker compose config` prints the value the container really got. If you changed `.env` after starting,
run `docker compose up -d` again so the container picks it up.

**"the hub did not accept the code; check it and try again"**

An invite code works once and for ten minutes. Press **Invite a computer…** again for a fresh one.

**"could not reach the hub at https://hub.example.com"**

The computers can't get to the hub at all. On the Computers page this shows as a yellow bar under the title, and in the
join dialog under the fields:

![The Join a hub dialog with an address, a code and an empty admin token, and under them in red: could not reach the hub at that address, the connection was refused](https://github.com/abushanab-net/HarnessManager/wiki/images/computers/hub-unreachable.png)

Work from the outside in. Does `curl https://hub.example.com/health` answer `ok`? Does the name still point at the
VPS? Is the container up (`docker compose ps`)? Behind your own reverse proxy, check the proxy too: when it's down,
the hub is unreachable even though `hrm-hub` runs fine. Nothing is lost in the meantime. Each computer keeps working
and writing its journal, and pushes what's new once the hub answers again.

**"transcripts: … not carried: too big" in the log**

A session transcript over 20 MB is not carried; it stays on the computer it ran on. That's the app's own cap
(`MAX_TRANSCRIPT_BYTES` in `crates/core/src/transcripts.rs`), so raising `HUB_MAX_BLOB_MB` doesn't change it. The
session itself still shows on your other computers, with its usage, but its transcript can't be opened or resumed
there. `hrm transcripts` lists every transcript that was skipped and why, and the ⓘ beside **Carry transcripts** counts
them.

**"Join your hub again to keep syncing"**

The computer's hub token comes from an older version that didn't record which hub gave it. Join once more with a code
from a computer that's on the hub.

## What it doesn't do

- **It doesn't make messages instant.** A message for a session on another computer goes through the hub only when the
  two computers can't connect directly, and then it takes up to a minute, and only while the app runs on both. For
  delivery within seconds, turn on **Connect directly** where the computers can reach each other.
- **It doesn't carry logins.** Accounts can travel, but each computer logs in by itself.
- **It isn't a backup of your history.** It's a meeting point. The copies that count are on your computers.

## From the command line

```sh
hrm hub join https://hub.example.com --admin         # the first computer: asks for the admin token
hrm hub join https://hub.example.com --code 482915   # every other computer
hrm ring enter                                        # asks for the recovery key
hrm hub invite                                        # a six-digit code for one more computer
hrm hub status                                        # joined, how many computers, last push and pull, live or polling
hrm transcripts                                       # what was carried, and what was skipped and why
hrm hub leave
```

`--admin` without a value asks for the token, so it stays out of your shell history. A script can pass it as
`--admin <token>`, or pipe it in.
