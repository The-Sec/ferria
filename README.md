# Ferria

> Pull-based GitOps agent for bare metal and VMs

Ferria (from Latin *ferrum* — iron) is a lightweight pull-based GitOps agent
that runs on each machine (VM or bare metal), periodically fetches desired state
from a Git repository, and uses Ansible to converge the machine toward that
state. It follows the same reconciliation pattern as ArgoCD/Flux but for
traditional infrastructure — no Kubernetes required.

## How it works

```
┌─────────────────────────────────────────────────────────┐
│  Your Git repository (desired state)                    │
│  ┌───────────────────────────────────────────────────┐  │
│  │  group_vars/  host_vars/  roles/  local.yml       │  │
│  └───────────────────────────────────────────────────┘  │
└──────────────────────────┬──────────────────────────────┘
                            │  git pull (every N minutes)
             ┌──────────────┼──────────────┐
             │              │              │
             ▼              ▼              ▼
       ┌──────────┐   ┌──────────┐   ┌──────────┐
       │ machine1 │   │ machine2 │   │ machine3 │
       │  ferria  │   │  ferria  │   │  ferria  │
       │  agent   │   │  agent   │   │  agent   │
       └──────────┘   └──────────┘   └──────────┘
         Phase 2: each machine pulls and converges independently
```

**Phase 1 — Bootstrap (runs once).** Execute `bootstrap.sh` on a fresh machine.
It installs Ansible (in an isolated Python venv), SOPS, age, and git; clones
your configuration repository; and runs the initial `ansible-pull`, which
installs the Ferria systemd service and timer. The machine is then self-managing.

**Phase 2 — Reconciliation loop (runs continuously).** A systemd timer fires
every N minutes (default: 30). The associated `oneshot` service executes
`ansible-pull`, which fetches the latest commit, decrypts any SOPS-encrypted
variables, and runs the playbooks. The `oneshot` type prevents overlapping
timer runs, and a lock on `/run/lock/ferria.lock` keeps bootstrap and the
timer from running at the same time. All output is captured in journald under
the `ferria-agent` unit.

**Phase 3 — Convergent playbooks.** Roles follow a "check end-state first"
pattern — each role checks whether the desired state is already met; if so, it
does nothing. Only what is missing gets applied.

## Quick start

### 1. Set up your configuration repository

Fork or clone this template repository to your own Git account:

```bash
git clone git@github.com:The-Sec/ferria.git my-infra
cd my-infra
git remote set-url origin git@github.com:yourorg/my-infra.git
git push -u origin main
```

Edit `group_vars/all.yml` and set your repository URL:

```yaml
ferria_repo_url: "git@github.com:yourorg/my-infra.git"
```

Commit and push.

### 2. Generate a deploy SSH key

On the target machine (as root):

```bash
ssh-keygen -t ed25519 -f /root/.ssh/id_ed25519 -N "" -C "ferria@$(hostname -s)"
cat /root/.ssh/id_ed25519.pub
```

Add the public key as a **read-only deploy key** in your repository settings
(GitHub: Settings → Deploy keys → Add deploy key, uncheck "Allow write access").

### 3. Bootstrap the machine

```bash
# Download and run bootstrap.sh directly:
curl -fsSL https://raw.githubusercontent.com/yourorg/my-infra/main/bootstrap.sh \
  | bash -s -- -r git@github.com:yourorg/my-infra.git -b main -i 30 -k accept-new

# Or with a local copy:
./bootstrap.sh -r git@github.com:yourorg/my-infra.git -b main -i 30 -k yes
```

Ferria is now installed. It will pull and converge every 30 minutes.

## Keeping desired state in a separate repository

The quick start above keeps Ferria's roles and your machine definitions in one
repository. To keep the definitions in an existing repository (for example a
GitOps repository that also holds Kubernetes manifests), install Ferria as a
pinned tool:

- `-p` / `ferria_repo_path`: directory in your repository that holds
  `local.yml`, `inventory/`, `group_vars/` and `host_vars/`.
- `-t` / `ferria_tool_repo_url`: Ferria repository. The agent keeps a checkout
  in `/opt/ferria/tool` and loads roles and `ansible.cfg` from it.
- `-T` / `ferria_tool_version`: branch, tag or commit of that checkout. Pin a
  tag or commit so a Ferria change cannot reach machines before you bump it.

Example layout:

```
my-gitops/
└── sites/lab/ferria/
    ├── local.yml              # your plays and the roles they apply
    ├── inventory/hosts.yml    # hosts with ansible_connection: local
    ├── group_vars/all.yml     # ferria_repo_url, ferria_repo_path, ferria_tool_*
    └── host_vars/<host>.yml
```

The inventory lists real host names so `host_vars/` applies; `ansible-pull`
limits each run to the machine's own host name. Plays target `hosts: all` or
a group, and set `ansible_connection: local` in the inventory.

```bash
curl -fsSL https://raw.githubusercontent.com/The-Sec/ferria/<commit>/bootstrap.sh \
  | sudo bash -s -- -r git@github.com:yourorg/my-gitops.git -b main \
      -p sites/lab/ferria -t https://github.com/The-Sec/ferria.git -T <commit>
```

`group_vars/all.yml` in that directory must repeat the bootstrap values
(`ferria_repo_url`, `ferria_repo_branch`, `ferria_repo_path`,
`ferria_tool_repo_url`, `ferria_tool_version`), because the agent rewrites
`/etc/ferria/agent.conf` from them on every run.

To upgrade Ferria, change `ferria_tool_version` and push. The next run pulls
the change, checks out the new tool commit and runs the playbook again with it,
so the same commit can already use roles that only the new version has. If the
version cannot be fetched, the agent keeps the previous checkout and the run
fails, so the problem shows in `systemctl status ferria-agent`.

Before it rewrites `agent.conf`, the agent checks that
`<ferria_repo_path>/local.yml` exists in the checkout. To move the directory,
copy it, point `ferria_repo_path` at the copy, let every machine converge, and
then delete the old directory.

## Configuration reference

All variables are defined in `group_vars/all.yml`. Override per-group in
`group_vars/<group>.yml` or per-host in `host_vars/<hostname>.yml`.

| Variable | Default | Description |
|---|---|---|
| `ferria_repo_url` | `git@github.com:CHANGEME/infra.git` | SSH URL of the configuration repository |
| `ferria_repo_branch` | `main` | Git branch to track |
| `ferria_repo_dest` | `/opt/ferria/repo` | Local path for the cloned repository |
| `ferria_repo_path` | `.` | Directory in the repository with `local.yml` and `inventory/` |
| `ferria_tool_repo_url` | `""` | Ferria tool repository; empty when roles live in the configuration repository |
| `ferria_tool_version` | `master` | Tool branch, tag or commit to check out (pin a tag or commit) |
| `ferria_tool_dest` | `/opt/ferria/tool` | Local path for the tool checkout |
| `ferria_pull_interval_min` | `30` | Reconciliation interval in minutes |
| `ferria_jitter_enabled` | `false` | Enable random delay before each pull |
| `ferria_jitter_max_sec` | `300` | Maximum jitter delay in seconds (0–N) |
| `ferria_commit_verify` | `false` | Require cryptographically signed commits |
| `ferria_venv_path` | `/opt/ferria/venv` | Python venv path |
| `ferria_age_key_path` | `/etc/ferria/age-key.txt` | Path to the age private key for SOPS |
| `ferria_ssh_strict_host_key_checking` | `accept-new` | SSH host key checking policy used by Git operations |
| `ferria_log_level` | `info` | Log verbosity |
| `ferria_only_if_changed` | `true` | Skip playbook run if no new commits |
| `ferria_clean_checkout` | `true` | Discard local changes before each pull |

## Writing convergent roles

Ferria roles follow a "check end-state first, work backwards through the
dependency tree" pattern. See [`docs/CONVERGENT-PATTERN.md`](docs/CONVERGENT-PATTERN.md)
for the full guide, including a complete example role for an SMB/CIFS mount.

The `roles/example_convergent/` directory contains a working example role you
can copy as a starting point.

## Roles

| Role | Purpose | Main variables |
|---|---|---|
| `ferria_agent` | Installs and updates the agent itself | `ferria_*` in `group_vars/all.yml` |
| `hostname` | Sets the host name | `ferria_hostname` |
| `timezone` | Sets the time zone | `ferria_timezone` |
| `time_sync` | Installs and configures chrony | `ferria_time_sync_*` |
| `data_disk` | Partitions, formats and mounts blank whole disks | `ferria_data_disks` |
| `nfs_server` | Serves declared NFSv4 exports | `ferria_nfs_exports`, `ferria_nfs_v3_enabled` |

`data_disk` and `nfs_server` install packages and change disks, so they are
not in the template `local.yml`. Apply them in a play for the hosts that need
them, for example:

```yaml
- name: Storage
  hosts: storage
  become: true
  roles:
    - role: data_disk
      tags: [data_disk]
    - role: nfs_server
      tags: [nfs_server]
```

```yaml
# host_vars/nas01.yml
ferria_data_disks:
  - device: /dev/disk/by-id/wwn-0x5000c500a1b2c3d4
    serial: ZA1B2C3D            # lsblk -dno SERIAL /dev/disk/by-id/...
    label: data
    mount_path: /srv/data
ferria_nfs_exports:
  - path: /srv/data/media
    mount: /srv/data            # export only while the disk is mounted
    clients:
      - host: 192.168.1.0/24
```

`data_disk` writes only to a disk whose serial matches and that is blank: no
signatures at all, or a valid GPT without partitions and nothing else (a
damaged GPT or a lone protective MBR is not blank). It creates one GPT
partition and the filesystem,
then mounts it by its `/dev/disk/by-id` path. A disk that already has exactly
that layout is only mounted. Any other layout stops the run without touching
the disk; Ferria never repartitions or reformats. Wipe a disk by hand
(`wipefs --all` on the partitions, then on the disk) to hand it to Ferria.

`nfs_server` writes `/etc/exports.d/ferria.exports` and
`/etc/nfs.conf.d/ferria.conf` (NFSv3 off by default). When an export names a
`mount`, the NFS server unit gets `RequiresMountsFor=` for it, so the export
does not serve the empty mount point if the disk is missing.

## Platform notes

- **32-bit ARM (armv7l, armv6l):** PyPI has no `cffi` wheels for these
  architectures, so the venv uses the distribution's `python3-cryptography`
  (`--system-site-packages`). SOPS publishes no 32-bit ARM binary; it is
  skipped with a warning, so `*.sops.yml` files are not decrypted on these
  machines. age is installed.

## Secrets management

Ferria uses [SOPS](https://github.com/getsops/sops) with
[age](https://github.com/FiloSottile/age) for encrypting sensitive variables.
Encrypted files use the naming convention `*.sops.yml` and are decrypted at
runtime by the `pre_tasks` block in `local.yml`.

See [`docs/SECRETS.md`](docs/SECRETS.md) for step-by-step setup.

## Operations

The `scripts/ferria-ctl.sh` script wraps common operations:

```bash
# Check timer status and last run result
./scripts/ferria-ctl.sh status

# Trigger an immediate convergence run (outside timer schedule)
./scripts/ferria-ctl.sh run

# Dry-run: show what would change without applying (isolated temp checkout)
./scripts/ferria-ctl.sh verify

# Follow logs in real time
./scripts/ferria-ctl.sh log-full

# Pause reconciliation (useful during maintenance)
./scripts/ferria-ctl.sh pause
./scripts/ferria-ctl.sh resume

# Show installed versions
./scripts/ferria-ctl.sh version
```

Direct systemd and journalctl commands also work:

```bash
systemctl status ferria-agent.timer
journalctl -u ferria-agent --since "1 hour ago"
systemctl start ferria-agent.service   # trigger immediate run
```

## Uninstalling

```bash
# Interactive (confirms before each destructive step)
./scripts/uninstall.sh

# Non-interactive, also remove /opt/ferria/ and /etc/ferria/
./scripts/uninstall.sh -y -a
```

This stops and disables the timer and service, removes the systemd unit files,
and optionally removes `/opt/ferria/` (venv, checkouts, wrapper),
`/etc/ferria/` and `/var/lib/ferria/`. It does **not** undo changes applied by
your playbooks.

## Feature flags

### Thundering herd jitter (`-j` / `ferria_jitter_enabled`)

When many machines pull at the exact same interval, they can simultaneously hit
your Git host — a "thundering herd". Enabling jitter adds a random delay (0 to
`ferria_jitter_max_sec` seconds) before each pull. Enable when you have more
than ~20 machines.

### Commit verification (`-v` / `ferria_commit_verify`)

When enabled, Ferria verifies the cryptographic signature of the latest commit
before applying it. This ensures only commits signed by trusted keys can change
machine state. Requires commits to be signed with GPG or SSH keys. Disable
(the default) if your commits are not signed.

### SSH host key checking (`-k` / `ferria_ssh_strict_host_key_checking`)

Controls SSH host-key verification for Git operations:

- `yes`: strict verification; host key must already be trusted
- `accept-new`: trust first-seen keys, then enforce thereafter
- `no`: disable host-key checks (not recommended)

## Architecture

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for a detailed explanation
of the pull-based model, reconciliation loop, self-managing agent, and variable
precedence hierarchy.

## License

MIT. See [LICENSE](LICENSE).
