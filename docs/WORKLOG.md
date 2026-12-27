# Work Log

## 2026-12-26

### Completed
- Desired state can live in another repository:
  - `ferria_repo_path` / `bootstrap.sh -p`: directory with `local.yml` and
    `inventory/` inside the configuration repository.
  - `ferria_tool_repo_url`, `ferria_tool_version`, `ferria_tool_dest` /
    `bootstrap.sh -t -T`: pinned Ferria checkout in `/opt/ferria/tool`; the
    wrapper exports its `ansible.cfg` and `roles/`.
  - The agent refuses to rewrite `agent.conf` when `<ferria_repo_path>/local.yml`
    is missing.
- Wrapper: `flock` on `/run/lock/ferria.lock` (bootstrap holds it too) and
  `/var/lib/ferria/last-applied`, so `-o` is used only after a successful run of
  the same repo and tool commits.
- 32-bit ARM support: venv with `--system-site-packages` and the distribution's
  `python3-cryptography` (no `cffi` wheels on PyPI); architecture maps for age;
  SOPS skipped with a warning (no armv7 release).
- New role `data_disk`: one GPT partition plus ext4/xfs on blank whole disks,
  identified by `/dev/disk/by-id` and serial; mounts existing matching layouts;
  never repartitions or reformats. Blank means no signatures, or a GPT that
  `parted` reads as valid and empty with nothing else on the disk; a damaged
  primary GPT or a lone protective MBR stops the run.
- Wrapper follows a new `ferria_tool_version` or `ferria_tool_repo_url` in the
  run that pulls it: it reads the pin from `agent.conf` (successful run) or the
  pulled inventory (failed run), checks out the new commit and runs
  `ansible-pull` once more.
- New role `nfs_server`: `/etc/exports.d/ferria.exports`,
  `/etc/nfs.conf.d/ferria.conf` (NFSv3 off by default), `RequiresMountsFor=`
  drop-in for exports on data mounts, post-run checks of exports and versions.
- SOPS pre-task in `local.yml` searches `group_vars/` and `host_vars/` next to
  the playbook.

### Validation
- `ansible-lint --offline -x var-naming[no-role-prefix]`, `yamllint`,
  `shellcheck` on `bootstrap.sh`, scripts and the rendered wrapper.
- `data_disk` state classification tested with synthetic `lsblk`/`blkid`
  output; check mode against an ODROID XU4 (armv7l, Armbian bookworm) with a
  blank 4 TB disk reported `blank`; a wrong serial stopped the run.
- Bootstrap and wrapper tested in a Debian bookworm systemd container with a
  separate state and tool repository: first run, `-o` on the next run, tool
  version bump applied in the same run, bump plus a role only the new version
  has in one commit, tool repository and version changed together, a version
  alias that resolves to the current commit (no second run), unknown tool
  version and its fix, lock contention, changed and
  wrong `ferria_repo_path`, `ferria-ctl.sh version` and `verify`.
- `data_disk` classification also tested against `parted`/`blkid` output of
  loop images with an empty GPT, a zeroed primary GPT header and a lone
  protective MBR.
- armv7l venv install (ansible-core 2.17, ansible 10) tested on the XU4.

## 2026-03-28

### Completed
- Reviewed legacy agent content under old/ and compared it with current Ferria agent architecture.
- Implemented Ferria agent hardening fixes:
  - Removed duplicate jitter execution from wrapper script so timer jitter is the single source of delay.
  - Switched age detection to command-based discovery (portable across distros and install paths).
  - Added missing standalone default for SSH StrictHostKeyChecking policy in ferria_agent role defaults.
- Started migration of selected legacy operational features into Ferria roles:
  - Added hostname role: roles/hostname
  - Added timezone role: roles/timezone
  - Added time sync role (chrony): roles/time_sync
- Wired new roles into local.yml in dependency order after ferria_agent.

### Notes
- ansible-lint is not installed in the current environment, so lint validation could not be executed yet.
- No disk/DRBD migration was included in this batch by design.
