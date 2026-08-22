# n8ndeck

Interactive control panel for an **n8n + Kali tooling container** stack,
with a `whiptail` text UI, Docker/Podman engine support, and optional
HTTPS via a real domain (Let's Encrypt) or a local hostname/FQDN
(self-signed cert), fronted by Caddy. Successor to `n8nctl`.

Everything the script needs lives next to it in this same folder — no
external state, no install step beyond having a container engine.

```bash
./n8ndeck                       # interactive menu (needs a terminal)
./n8ndeck <command> [options]   # one-shot, scriptable — same thing the menu calls
./n8ndeck help                  # full command/flag reference, always available
```

Any unknown command, unknown flag, or missing flag value prints the
specific problem and then the same full help text — you never have to
go hunting for the right syntax.

---

## Running it over SSH / on a CLI-only (headless) machine

**Short answer: yes, it already works fully over SSH, including the
interactive menu — no GUI, X server, or desktop environment required
anywhere.**

The interactive menu (`./n8ndeck` with no arguments) is built on
[`whiptail`](https://en.wikipedia.org/wiki/Newt_(programming_library)),
a **terminal** dialog tool (it draws boxes/menus using ncurses escape
sequences, the same way `nano`, `top`, or `htop` do) — not a graphical
toolkit. It has zero dependency on X11, Wayland, or a desktop
environment. Because of that:

- Run locally at the physical console → the menu renders in that terminal.
- Run over `ssh user@host` (interactive) → SSH allocates a pseudo-terminal
  (pty) for you by default, and the menu renders in it identically. There
  is nothing special to configure — this is the normal, default way SSH
  sessions work.
- If `whiptail` isn't installed yet on a fresh headless box, `n8ndeck`
  notices and installs it automatically via `apt` the first time you
  launch the menu.

The one case that intentionally does **not** try to draw a menu is when
stdin or stdout isn't a real terminal at all — e.g. output piped to
another program, a `cron` job, or a non-interactive one-shot like
`ssh host '/path/n8ndeck' < /dev/null`. In that situation the script
detects there's no TTY to draw into and safely falls back to printing
the help text instead of failing with a confusing curses error.

Either way, **every command is also directly runnable non-interactively**
— you don't need the menu or even a pty at all for scripting/automation:

```bash
ssh user@host '/opt/n8ndeck/n8ndeck status'
ssh user@host '/opt/n8ndeck/n8ndeck start --host-access'
ssh -t user@host '/opt/n8ndeck/n8ndeck'        # force a pty -> get the interactive menu
```

So in practice you get both styles for free, from the same script, on
the same headless machine: the friendly interactive menu when you're at
a real terminal (local or SSH), and plain scriptable commands when you
aren't.

---

## Folder layout

Everything lives flat, next to this script:

| Path | What it is |
|---|---|
| `n8ndeck` | this script |
| `n8ndeck.env` | auto-created/updated settings (engine, HTTPS mode, domain, ...) |
| `n8n-data/` | n8n's persistent state — workflows, credentials, SQLite DB |
| `backups/` | timestamped `tar.gz` snapshots of `n8n-data/` (and `kali-workdir/`) |
| `kali/` | Dockerfile + scripts for the Kali tooling image |
| `kali-workdir/` | persistent scratch/output space, mounted at `/work` in Kali |
| `caddy/` | Caddyfile + certs + state for the HTTPS reverse proxy |
| `docs/` | deep-dive docs: `usage.md`, `https-setup.md`, `kali-tools.md`, `troubleshooting.md` |

`n8ndeck.env` is sourced automatically on every run if present — it's
how the script remembers your container engine choice, HTTPS mode, and
domain/FQDN between invocations. It's plain `KEY="value"` lines, safe to
read, but let the script manage it (`persist_env_var` writes it
atomically) rather than hand-editing it while a command is running.

---

## Requirements

- **bash** (the script uses `set -euo pipefail` and bash-only syntax).
- **Docker or Podman.** If neither is found, the script walks you through
  installing one via `apt` (Debian/Ubuntu/Kali-family distros).
- **whiptail** — only needed for the interactive menu; auto-installed via
  `apt` on first use if missing.
- **openssl** — only needed for `https selfsigned` (certificate generation).
- **curl** — used for the post-start health check (`wait_for_healthy`).

---

## Quick start

```bash
cd /path/to/this/folder
./n8ndeck start           # create + start n8n, localhost-only by default
./n8ndeck status           # see what's running
./n8ndeck kali-start        # bring up the Kali tooling container too
```

n8n's UI is then at `http://localhost:5678` (or wherever `config` says,
if you changed the bind address or turned HTTPS on).

---

## Full command reference

### n8n lifecycle

| Command | What it does |
|---|---|
| `start` | Create/start n8n. Idempotent — safe to run any time; only recreates the container if the requested settings (bind address, HTTPS mode, host-access, network attachment) actually drifted from what's running. |
| `stop` | Stop n8n. The container itself is kept (fast to start again). |
| `restart` | `stop` then `start`. |
| `update` | Pull the latest image (or `--image-tag`) and recreate — but **only if** the running container isn't already on that exact image ID. A no-op update causes zero downtime. |
| `status` | Show status (running/stopped/not created) and ports for n8n, kali, and caddy — whichever of them exist. |
| `config` | Print the effective settings without starting or changing anything — reads them back from the real container where possible, not just the env file. |
| `logs [n8n\|kali\|caddy]` | Follow logs for a container; target defaults to `n8n`. |
| `shell` | Open a shell (`sh`) inside the running n8n container. |
| `backup` | Snapshot `n8n-data/` (and `kali-workdir/` if it has content) into `backups/` as timestamped `.tar.gz` files. Briefly stops n8n for a consistent snapshot, then restarts it if it was running. |
| `restore --file <path>` | Restore `n8n-data/` from a backup file — **overwrites current data**. Asks for a typed `yes` confirmation (or a dialog confirmation from the TUI). |
| `remove [--data]` | Stop and remove the n8n container. Add `--data` to also permanently delete `n8n-data/` (confirmation required). |

### Kali tooling container

| Command | What it does |
|---|---|
| `kali-build` | Build/rebuild the Kali image from `kali/Dockerfile`. |
| `kali-start` | Create/start the Kali container — builds the image first automatically if it doesn't exist yet. |
| `kali-stop` | Stop Kali (container preserved). |
| `kali-restart` | `kali-stop` then `kali-start`. |
| `kali-shell` | Open a `bash` shell inside the running Kali container. |
| `kali-logs` | Follow Kali's logs (same as `logs kali`). |
| `kali-remove` | Remove the Kali container. `kali-workdir/` data is always kept. |

See `docs/kali-tools.md` for what's in the Kali image and how to add more tools.

### HTTPS / updates / engine

| Command | What it does |
|---|---|
| `https off` | Disable HTTPS — n8n goes back to publishing port 5678 directly over plain HTTP. |
| `https selfsigned [--local-fqdn <name>]` | HTTPS on this machine's hostname (or a custom FQDN) with a self-signed cert generated locally. No internet dependency. |
| `https letsencrypt --domain <d> --email <e>` | HTTPS with a real Let's Encrypt certificate. Requires the domain's DNS to point at this machine and ports 80/443 reachable from the internet. |
| `update-kali` | Rebuild the Kali image; recreate the container only if the image actually changed. |
| `update-caddy` | Pull the latest Caddy image; recreate only if it changed. No-op if HTTPS is off. |
| `update-all` | Run `update`, `update-kali`, and `update-caddy` in sequence (each still diff-checked). |
| `engine <docker\|podman>` | Switch the active container engine; persisted to `n8ndeck.env` for next time. |
| `install-docker` | Install Docker (`docker.io`, `docker-cli`, `docker-buildx`) via `apt`, enable the daemon, and add your user to the `docker` group. |
| `install-podman` | Install Podman via `apt` and set up a rootless subuid/subgid range for your user (one-time). |

See `docs/https-setup.md` for the full walkthrough of both HTTPS modes.

### Other

| Command | What it does |
|---|---|
| `menu` | Launch the interactive whiptail menu explicitly (same as running with no arguments). |
| `help` | Show the full command/flag reference. |

---

## Full options reference

**`start` / `restart` / `update`**

| Flag | Meaning |
|---|---|
| `-l, --lan` | Bind to `0.0.0.0` for LAN access (ignored while an HTTPS mode is active). |
| `-b, --bind <ip>` | Bind to a specific address instead of `127.0.0.1`. |
| `--localhost` | Force localhost-only — the default. |
| `-n, --name <name>` | Container name (default: `n8n`). |
| `--host-access` | Enable the `host.docker.internal` mapping so n8n can reach the host machine (default: off). |
| `--no-host-access` | Explicitly disable it (same as the default). |
| `-t, --tz <timezone>` | Timezone, e.g. `America/New_York`. |
| `-i, --image-tag <tag>` | n8n image tag (default: `latest`). |
| `--engine <docker\|podman>` | Use this engine; persisted for next time. |

**`kali-start` / `kali-restart`**

| Flag | Meaning |
|---|---|
| `--kali-host-access` | Let Kali reach the real host machine (default: off). |
| `--no-kali-host-access` | Explicitly disable it (same as the default). |

**`https`**

```bash
./n8ndeck https off
./n8ndeck https selfsigned [--local-fqdn <name>]     # default: this machine's hostname
./n8ndeck https letsencrypt --domain <domain> --email <you@example.com>
```

**`remove`**: `-n/--name`, `--data` (also deletes `n8n-data/` — irreversible)

**`restore`**: `--file <path>` (required)

**`logs`**: optional positional target — `n8n` (default), `kali`, or `caddy`

**`stop` / `status` / `config` / `shell` / `backup` / `kali-*` / `update-*`**: `-n, --name <name>` to target a container name other than the default

**Any command**: `-h, --help`

**Environment**: `NO_COLOR=1` disables all colored output (e.g. for logging).

---

## Container engine (Docker or Podman)

`n8ndeck` auto-detects whichever engine is installed and persists the
choice to `n8ndeck.env`, so you don't need to pass `--engine` every
time. If neither is present, it interactively walks you through
installing one. Every container operation in the script goes through
one abstraction layer (`eng`, `engine_run`, `engine_exec`, ...), so the
exact same commands work identically no matter which engine is active.

Podman's actual advantage over Docker here is **rootless** operation —
installing it sets up a one-time subuid/subgid range for your user.

---

## HTTPS

Three modes, switched at runtime with `./n8ndeck https <mode>` or the
TUI's "HTTPS / Domain" menu:

- **`off`** (default) — n8n publishes port 5678 directly over plain HTTP.
- **`selfsigned`** — Caddy fronts n8n with a locally generated,
  self-signed certificate for this machine's hostname (or a custom FQDN).
  No internet dependency; browsers will warn once until you accept the cert.
- **`letsencrypt`** — Caddy obtains and renews a real certificate for a
  domain you own, via Let's Encrypt. Requires DNS pointing at this
  machine and ports 80/443 reachable from the internet.

In both non-`off` modes, n8n stops publishing port 5678 directly — only
Caddy is host-published (ports 80/443), and n8n is reached through it.
Full walkthrough, including DNS/firewall prerequisites: `docs/https-setup.md`.

---

## Backups

`backup` briefly stops n8n for a consistent snapshot, tars `n8n-data/`
into `backups/` as a timestamped `.tar.gz`, and restarts n8n. If
`kali-workdir/` has any content, it's backed up too as a separate
archive. `restore --file <path>` overwrites the current `n8n-data/`
with a backup's contents — always asks for a typed `yes` confirmation
from the CLI, or a dialog confirmation from the TUI.

---

## Verifying host/Kali reachability

```bash
docker exec n8n cat /etc/hosts | grep host.docker.internal   # host access, if enabled
docker exec n8n getent hosts kali                            # kali reachable from n8n
docker exec kali getent hosts n8n                             # and vice versa
```

If something isn't behaving as expected, `docs/troubleshooting.md` has a
log of real issues hit while building and running this stack, with root
causes and fixes — check there first.

---

## Examples

```bash
./n8ndeck                                     # interactive menu
./n8ndeck start                               # localhost only, all defaults
./n8ndeck start --host-access                 # also let n8n reach the host
./n8ndeck kali-start                          # bring up the Kali container
./n8ndeck https selfsigned                    # HTTPS on this machine's hostname
./n8ndeck https letsencrypt --domain n8n.example.com --email me@example.com
./n8ndeck update-all                          # check/apply updates everywhere
./n8ndeck backup
./n8ndeck restore --file backups/n8n-data_2026-08-21_1200.tar.gz
./n8ndeck logs kali
./n8ndeck engine podman
NO_COLOR=1 ./n8ndeck status                   # disable colors, e.g. for logging
```
