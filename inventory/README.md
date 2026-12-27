# Inventory

`hosts.yml` defines the machine inventory. In this template layout each
machine runs `local.yml` against `localhost`, so the inventory is mostly used
for group assignments that control which `group_vars/` are loaded.

When the desired state lives in another repository (`ferria_repo_path`, see
the main README), list the real host names with `ansible_connection: local`
and target `hosts: all` or a group in `local.yml`. `ansible-pull` limits each
run to the machine's own host name, so every machine applies only its own
entry and `host_vars/<hostname>.yml` is loaded:

```yaml
all:
  children:
    storage:
      hosts:
        nas01:
          ansible_connection: local
          ansible_python_interpreter: "{{ ansible_playbook_python }}"
```

## Groups

Add groups under `children:` in `hosts.yml`. Machines self-select by hostname —
add the host to the group to have that group's `group_vars/` applied to it.

```yaml
children:
  webservers:
    hosts:
      web01:
      web02:
  databases:
    hosts:
      db01:
```

Create matching variable files:
- `group_vars/webservers.yml` — applied to all webservers
- `group_vars/databases.yml` — applied to all database hosts

## Variable precedence

`host_vars/<hostname>.yml` > `group_vars/<group>.yml` > `group_vars/all.yml` > role defaults

See `group_vars/README.md` for details.
