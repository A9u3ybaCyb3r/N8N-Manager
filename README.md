# n8ndeck

Interactive control panel for running self-hosted [n8n](https://n8n.io/)
alongside an isolated Kali Linux tooling container — a single bash script
with a whiptail TUI, full CLI flags for scripting, Docker/Podman engine
support (including rootless Podman), and HTTPS via Let's Encrypt or a
self-signed cert. Successor to an earlier `n8nctl` script.

Everything lives flat, next to the script itself:

```
n8ndeck            this script
n8ndeck.env        auto-created/updated settings (engine, https, etc.)
n8n-data/          n8n's persistent state
backups/           timestamped snapshots of n8n-data/
kali/              Kali image Dockerfile + scripts
kali-workdir/      persistent scratch/output for Kali tools
caddy/             HTTPS reverse-proxy config + state
```

## Why

n8n workflows often need to reach out to something else — a script on the
host, or an actual pentest/recon tool. n8ndeck gives you both, wired up and
isolated:

- **Host access** — n8n can resolve `host.docker.internal` and reach the
  real host machine. Also the right setup when an **external** service
  (e.g. a cloud webhook) needs to call back into n8n — point it at the
  machine's real hostname/FQDN, not `localhost`.
- **Kali tooling container** — a small recon/pentest CLI toolbox (nmap,
  whois, dig, netcat, curl, jq, ssh, git, python3, ...) that n8n reaches
  over an internal container network, keeping those tools off the host
  entirely.

Both are independent, opt-in settings — use one, the other, both, or
neither, and toggle either without disturbing the other.

## Requirements

- Linux, bash
- Docker or Podman (n8ndeck can install either via `install-docker` /
  `install-podman`)
- `whiptail` for the interactive menu (auto-installed on first use if
  missing) — the CLI works without it
- `openssl` (self-signed HTTPS), `curl` (health checks)

## Usage

```
./n8ndeck                       Launch the interactive menu (needs a TTY)
./n8ndeck <command> [options]   Run one command directly (scriptable)
./n8ndeck help                  Full command/flag reference
```

Any unknown command, unknown flag, or missing flag value prints the
specific problem followed by the full help text — you never have to go
hunting for usage info.

## Commands

### n8n

| Command | What it does |
|---|---|
| `start` | Create/start n8n |
| `stop` | Stop n8n (container preserved) |
| `restart` | Stop then start |
| `update` | Pull latest (or `--image-tag`) and recreate, only if it changed |
| `status` | Show status of n8n, kali, and caddy (whichever exist) |
| `config` | Show effective settings without starting anything |
| `logs [target]` | Follow logs — target is `n8n` (default), `kali`, or `caddy` |
| `shell` | Open a shell inside the running n8n container |
| `backup` | Snapshot `n8n-data/` (and `kali-workdir/` if non-empty) into `backups/` |
| `restore` | Restore `n8n-data/` from a backup file (overwrites current data) |
| `remove` | Stop and remove the n8n container (`--data` also wipes data) |

### Kali tooling container

| Command | What it does |
|---|---|
| `kali-build` | Build/rebuild the Kali image |
| `kali-start` | Create/start the Kali container (builds the image if needed) |
| `kali-stop` | Stop Kali (container preserved) |
| `kali-restart` | Stop then start |
| `kali-shell` | Open a bash shell inside Kali |
| `kali-logs` | Follow Kali's logs (same as `logs kali`) |
| `kali-remove` | Remove the Kali container (`kali-workdir/` data is kept) |

### HTTPS / updates / engine

| Command | What it does |
|---|---|
| `https <mode>` | `off` \| `selfsigned` \| `letsencrypt` |
| `update-kali` | Rebuild the Kali image, recreate only if it changed |
| `update-caddy` | Pull the caddy image, recreate only if it changed |
| `update-all` | Run `update`, `update-kali`, and `update-caddy` |
| `engine <docker\|podman>` | Switch the active container engine |
| `install-docker` | Install Docker via apt |
| `install-podman` | Install Podman via apt (rootless-ready) |

### Other

| Command | What it does |
|---|---|
| `menu` | Launch the interactive whiptail menu explicitly |
| `help` | Show the full reference |

## Options

**`start` / `restart` / `update`**

```
-l, --lan               Bind to 0.0.0.0 for LAN access (ignored in https mode)
-b, --bind <ip>         Bind to a specific address instead of 127.0.0.1
    --localhost         Force localhost-only — the default
-n, --name <name>       Container name (default: n8n)
    --host-access       Enable the host.docker.internal mapping (default: off)
    --no-host-access    Disable it (same as the default)
-t, --tz <timezone>     Timezone, e.g. America/New_York
-i, --image-tag <tag>   n8n image tag (default: latest)
    --engine <docker|podman>  Use this engine (persisted for next time)
    --n8n-host <host>   Custom N8N_HOST (HTTP mode only — ignored in https mode)
    --webhook-url <url> Custom WEBHOOK_URL, e.g. http://mymachine/ (HTTP mode only)
    --clear-n8n-url     Clear any custom N8N_HOST/WEBHOOK_URL override
```

**`kali-start` / `kali-restart`**

```
    --kali-host-access     Let Kali reach the real host machine (default: off)
    --no-kali-host-access  Disable it (same as the default)
```

**`https`**

```
./n8ndeck https off
./n8ndeck https selfsigned [--local-fqdn <name>]     (default: this machine's hostname)
./n8ndeck https letsencrypt --domain <domain> --email <you@example.com>
```

**`stop` / `status` / `config` / `shell` / `backup` / `kali-*` / `update-*`**

```
-n, --name <name>       Target a container name other than the default
```

**`remove`**

```
-n, --name <name>       Target a container name other than the default
    --data              Also delete the n8n-data/ folder (irreversible)
```

**`restore`**

```
    --file <path>       Backup file to restore (required)
```

**Any command**

```
-h, --help              Show the full reference
```

**Environment**

```
NO_COLOR                Set (to any value) to disable all colored output
```

## Examples

```
./n8ndeck                                     # interactive menu
./n8ndeck start                               # localhost only, all defaults
./n8ndeck start --host-access                 # also let n8n reach the host
./n8ndeck start --n8n-host mymachine --webhook-url http://mymachine/  # custom URL, no :5678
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

## HTTPS modes

- **`off`** (default) — plain HTTP, n8n publishes port 5678 directly.
- **`selfsigned`** — Caddy fronts n8n with a self-signed cert for the
  machine's hostname/FQDN (or one you supply with `--local-fqdn`). Other
  machines on the LAN need an `/etc/hosts` entry for that name to resolve
  it. The browser will warn once; accept it.
- **`letsencrypt`** — Caddy handles real ACME issuance/renewal for a public
  `--domain`, provided ports 80/443 are reachable from the internet and DNS
  already points at this machine.

Switching modes recreates only what's actually needed — n8n and caddy are
never torn down unless their config actually drifted from what's requested.

## Container engine support

n8ndeck auto-detects Docker or Podman, prefers whichever is already
installed, and persists the choice in `n8ndeck.env`. It correctly
identifies distros (Parrot, Kali, and others) that ship a `docker` command
that's really the `podman-docker` compatibility shim rather than a genuine
Docker daemon, and treats that the same as native Podman rather than
mislabeling it.

**Rootless Podman is a first-class target**, not an afterthought — the
following were found and fixed by actually running n8ndeck end-to-end on a
rootless Podman box (Parrot Security, Podman 5.4.2, netavark/aardvark-dns):

- Container/image/network existence checks are scoped to their specific
  object type (`container inspect`, `image inspect`, `network inspect`)
  rather than Podman's generic `inspect`, which does short-name image
  matching and would otherwise false-positive once an image with a
  matching name exists.
- Data-directory ownership (`n8n-data/`) is checked and fixed from *inside*
  the container's own UID namespace via `podman unshare`, not with a bare
  host-side `stat`/`chown` — rootless Podman remaps container UIDs to a
  subordinate host range, so a host-side check can look "correct" purely by
  coincidence (e.g. your own host UID happens to be 1000) while the
  container itself still can't write its data.
- `backup`/`restore`/`remove --data` route through the same `podman
  unshare` mechanism, since a plain host user can't read/write/delete files
  owned by that subordinate UID range directly.
- `--restart unless-stopped` actually survives reboot/logout: rootless
  Podman has no persistent root daemon enforcing restart policy, so
  n8ndeck enables lingering (`loginctl enable-linger`) and the user-level
  `podman-restart.service` automatically.
- HTTPS mode on rootless Podman needs `net.ipv4.ip_unprivileged_port_start`
  lowered before it can bind ports 80/443 at all — n8ndeck detects this and
  offers to fix it (persistently, via sysctl) before failing outright.

n8n↔Kali container DNS/connectivity and `--host-access` reachability from
inside n8n to the real host have both been verified live, in both
directions.

## Verify

```
docker exec n8n cat /etc/hosts | grep host.docker.internal   # host access
docker exec n8n node -e "require('dns').lookup('kali',(e,a)=>console.log(e||a))"  # kali reachable
docker exec kali getent hosts n8n                             # and vice versa (n8n's image has no getent)
```

(Swap `docker` for `podman` if that's your active engine.)

## Kali tooling image

Deliberately small — a handful of common CLI tools, not a
`kali-linux-*` metapackage — so the first build is fast:

`nmap`, `curl`, `wget`, `dnsutils`, `netcat-traditional`, `whois`,
`iputils-ping`, `git`, `python3`, `jq`, `openssh-client`.

No service listens by default — the container is a standing shell target
(`kali-shell` / reachable from n8n by name on the internal network), not an
HTTP API. Add more tools by extending `kali/Dockerfile` and running
`./n8ndeck update-kali`.

## Safety notes

- Every destructive operation (`remove --data`, `restore`) prompts for
  confirmation unless run non-interactively with the appropriate flags.
- `start`/`restart`/`https`/updates only recreate a container when its
  actual config has drifted from what was requested — never a blind
  teardown.
- Binding n8n to anything other than `127.0.0.1` without HTTPS prints an
  explicit warning: make sure owner/user auth is set up inside n8n before
  exposing it to a LAN.
