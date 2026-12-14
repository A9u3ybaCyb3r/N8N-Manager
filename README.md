# n8n-manager

Runs **n8n** (Community Edition) on this machine with **Podman** (default) or
Docker, and looks after its data, backups, versions and HTTPS.

```bash
./n8n-manager                 # first run: guided setup (pick Podman or Docker, settings, install); afterwards: menu
./n8n-manager setup --engine docker --access local --port 5678 --yes   # same, no questions
./n8n-manager status          # is it running, where to open it, last backup, what uses space
./n8n-manager help            # every command · help <command> for details
n8n-manager completion install   # Tab completion (bash/zsh)
```

## Get it on another machine

```bash
git clone git@github.com:<you>/n8n-manager.git ~/n8n-home
cd ~/n8n-home && ./n8n-manager
ln -s ~/n8n-home/n8n-manager ~/.local/bin/n8n-manager   # run it from anywhere
```

Linux only (bash ≥ 4.4): Debian, Ubuntu, Parrot, Kali, Fedora, RHEL, openSUSE, Arch.
Git holds only the script, docs and tests. Your settings, data, keys and backups
stay on each machine (`.gitignore`). Moving n8n itself: `backup` → copy → `restore`
([usage §15](docs/usage.md)).

## What's in this folder

| Path | What it is | Back it up? |
|---|---|---|
| `n8n-manager` | The script — the only thing you run | — |
| `config/n8n-manager.env` | Settings (`./n8n-manager set` to view/change) | yes |
| `config/n8n-extra.env` | Any other n8n variables — manage with `n8n-manager env` | yes (in backups) |
| `config/tls/` | HTTPS certificates; `ca.key` is secret | yes (private) |
| `data/` | Everything n8n stores: workflows, credentials, history, data tables | via `./n8n-manager backup` |
| `backups/` | Backups of `data/` and the settings (`archive/` = retired v1 files); automatic: `set backup-schedule daily` | copy them off this disk |
| `tests/smoke.sh` | Automated tests — run after changing the script (`--quick` for a 5-second check) | — |
| `docs/` | [usage.md](docs/usage.md) (user guide), [how-it-works.md](docs/how-it-works.md), [assessment.md](docs/assessment.md), [CHANGELOG.md](docs/CHANGELOG.md) | — |
| `.state/` | Lock file and cached version list — nothing to edit | no |
| `.gitignore` | Keeps `config/`, `data/`, `backups/`, `.state/` out of git | — |

Everything here is readable only by you: `data/` and `config/` hold credentials
and keys.

Outside this folder: the n8n image (Podman storage, `./n8n-manager clean images`)
the hourly check and automatic backups (`~/.config/systemd/user/n8n-manager-*`), and the
`~/.local/bin/n8n-manager` shortcut. `./n8n-manager uninstall` removes them.

## License

[MIT](LICENSE)
