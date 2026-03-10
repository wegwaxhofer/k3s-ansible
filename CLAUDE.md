# CLAUDE.md — AI Assistant Guide for k3s-ansible

This file provides context for AI assistants working in this repository. It covers the project's purpose, structure, conventions, and development workflows.

---

## Project Overview

This repository is an Ansible project for deploying and managing **High Availability k3s Kubernetes clusters**. It builds on the upstream [k3s-io/k3s-ansible](https://github.com/k3s-io/k3s-ansible) project and extends it with:

- **kube-vip** for control plane virtual IP / load balancing
- **MetalLB** for service `LoadBalancer` support
- Multi-architecture support: `x86_64`, `arm64`, `armhf`
- Multi-OS support: Debian 11, Ubuntu 22.04, Rocky Linux 9
- Proxmox LXC container support
- Raspberry Pi support
- Full IPv6 support
- Comprehensive Molecule-based testing

---

## Repository Structure

```
k3s-ansible/
├── site.yml                     # Main deployment playbook
├── reset.yml                    # Cluster teardown playbook
├── reboot.yml                   # Node reboot playbook
├── ansible.example.cfg          # Example Ansible configuration
├── collections/
│   └── requirements.yml         # Ansible collection dependencies
├── requirements.txt             # Python/pip dependencies (pinned)
├── requirements.in              # Python source dependencies (unpinned)
├── inventory/
│   └── sample/
│       ├── hosts.ini            # Sample inventory (3 masters, 2 workers)
│       └── group_vars/
│           ├── all.yml          # Primary cluster configuration variables
│           └── proxmox.yml      # Proxmox-specific variables
├── roles/
│   ├── prereq/                  # System prerequisites (networking, SELinux, timezone)
│   ├── download/                # Download k3s binary with SHA256 verification
│   ├── k3s_server/              # Control plane: kube-vip, MetalLB, k3s init
│   ├── k3s_agent/               # Worker node setup
│   ├── k3s_server_post/         # Post-install: MetalLB IP pool, manifest cleanup
│   ├── k3s/                     # Shared defaults (group_name_master)
│   ├── lxc/                     # LXC container host setup
│   ├── proxmox_lxc/             # Proxmox LXC container preparation
│   ├── raspberrypi/             # Raspberry Pi device-tree detection and setup
│   ├── reset/                   # Cluster teardown: services, mounts, binaries
│   └── reset_proxmox_lxc/       # Proxmox LXC teardown
├── molecule/                    # Integration test scenarios (Vagrant + VirtualBox)
│   ├── default/                 # 3 masters + 2 workers (mixed OS)
│   ├── ipv6/                    # IPv6-enabled single master + worker
│   ├── single_node/             # Single-node cluster (HA disabled)
│   └── resources/
│       ├── converge.yml         # Test converge playbook
│       ├── verify.yml           # Test verification playbook
│       └── reset.yml            # Reset playbook for side-effect phase
├── example/
│   ├── deployment.yml           # Sample nginx Deployment
│   └── service.yml              # Sample LoadBalancer Service
├── templates/
│   └── rc.local.j2              # Init system template
├── .github/
│   ├── workflows/
│   │   ├── ci.yml               # CI orchestrator (lint → test)
│   │   ├── lint.yml             # Pre-commit linting
│   │   └── test.yml             # Molecule testing (macOS + Vagrant)
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── ISSUE_TEMPLATE.md
├── .pre-commit-config.yaml      # Pre-commit hook definitions
├── .ansible-lint                # ansible-lint configuration
├── .yamllint                    # yamllint configuration
└── .editorconfig                # Editor formatting rules
```

---

## Key Configuration Variables

All primary variables live in `inventory/sample/group_vars/all.yml`. When working with user inventories, the equivalent path is `inventory/<cluster-name>/group_vars/all.yml`.

| Variable | Default | Description |
|----------|---------|-------------|
| `k3s_version` | `v1.25.12+k3s1` | k3s release to install |
| `ansible_user` | `ansibleuser` | SSH user on all nodes |
| `system_timezone` | `Your/Timezone` | System timezone (must be set) |
| `flannel_iface` | `eth0` | Network interface for Flannel CNI |
| `apiserver_endpoint` | `192.168.30.222` | Virtual IP (VIP) for control plane |
| `k3s_token` | *(must be set)* | Shared cluster secret token |
| `k3s_node_ip` | `{{ ansible_facts[flannel_iface]["ipv4"]["address"] }}` | Node IP from fact |
| `k3s_master_taint` | auto-set | Taint masters when workers exist |
| `extra_server_args` | flannel + TLS SAN args | Extra k3s server CLI args |
| `extra_agent_args` | flannel args | Extra k3s agent CLI args |
| `kube_vip_tag_version` | `v0.5.12` | kube-vip container image version |
| `metal_lb_type` | `native` | MetalLB type: `native` or `frr` |
| `metal_lb_mode` | `layer2` | MetalLB mode: `layer2` or `bgp` |
| `metal_lb_ip_range` | `192.168.30.80-192.168.30.90` | LoadBalancer IP address pool |
| `metal_lb_speaker_tag_version` | `v0.13.9` | MetalLB speaker image version |
| `metal_lb_controller_tag_version` | `v0.13.9` | MetalLB controller image version |
| `proxmox_lxc_configure` | `false` | Enable Proxmox LXC provisioning |

### Role-level Defaults

- `roles/k3s_server/defaults/main.yml`: `kube_vip_iface`, `group_name_master`, k3s server init arguments
- `roles/k3s_server_post/defaults/main.yml`: `metal_lb_available_timeout: 120s`
- `roles/raspberrypi/defaults/main.yml`: `state: present` (use `absent` for teardown)
- `roles/k3s/node/defaults/main.yml`: `group_name_master: master`

---

## Inventory Layout

The inventory uses two host groups plus a parent group:

```ini
[master]      # Control plane nodes (odd number recommended for etcd quorum)
192.168.30.38
192.168.30.39
192.168.30.40

[node]        # Worker nodes
192.168.30.41
192.168.30.42

[k3s_cluster:children]
master
node
```

- When `[node]` is empty, the playbook disables the `k3s_master_taint` automatically so workloads can run on masters.
- The group name `master` is configurable via `group_name_master` to avoid naming conflicts.
- Proxmox LXC nodes use a separate `[proxmox]` group (see `inventory/sample/group_vars/proxmox.yml`).

---

## Playbook Execution Order

### Deployment (`site.yml`)

1. **proxmox_lxc** — Prepare Proxmox hosts (skipped if `proxmox_lxc_configure: false`)
2. **k3s_cluster** — For all cluster nodes:
   - `lxc` role (if Proxmox LXC)
   - `prereq` — System hardening, IP forwarding, kernel modules
   - `download` — Fetch k3s binary (with SHA256 check, arch-aware)
   - `raspberrypi` — RPi device-tree and OS config (skipped on non-RPi)
3. **master** — First master only:
   - `k3s_server` — Initialize cluster, deploy kube-vip, install MetalLB manifests
4. **master** — All remaining masters:
   - `k3s_server` — Join existing cluster
5. **node** — Worker nodes:
   - `k3s_agent` — Join cluster as agent
6. **master** (first) — `k3s_server_post` — Configure MetalLB IP pool, clean temp manifests

### Teardown (`reset.yml`)

1. All cluster nodes: `reset` role (stop services, unmount filesystems, remove binaries/data)
2. Raspberry Pi cleanup (if applicable)
3. Reboot all nodes
4. Proxmox LXC cleanup (if applicable)

---

## Ansible Collections

Defined in `collections/requirements.yml`. Install with:

```bash
ansible-galaxy collection install -r collections/requirements.yml
```

| Collection | Purpose |
|------------|---------|
| `ansible.utils` | IP address manipulation (ipwrap for IPv6) |
| `community.general` | General-purpose modules |
| `ansible.posix` | POSIX system modules |
| `kubernetes.core` | Kubernetes API interaction |

---

## Python Environment Setup

```bash
# Install pinned dependencies
pip install -r requirements.txt

# If updating dependencies (regenerates requirements.txt from requirements.in)
pip install pip-tools
pip-compile requirements.in
```

Key Python packages:
- `ansible-core>=2.15.3`
- `molecule>=4.0.3` with `molecule-vagrant>=1.0.0`
- `kubernetes>=25.3.0`
- `netaddr>=0.8.0` (required for `ipwrap` filter)
- `jmespath>=1.0.1`

---

## Development Conventions

### YAML Style

Enforced by `.yamllint`:
- **2-space indentation** (no tabs)
- **UTF-8 charset**
- **LF line endings** (no CRLF)
- Line length: unconstrained (off)

### Ansible Conventions

- Use **FQCN** (fully qualified collection names) for all modules, e.g., `ansible.builtin.template`, not `template`
  - Exception: `fqcn-builtins` rule is skipped in `.ansible-lint` for built-in modules
- Use `changed_when: false` for read-only commands (info gathering, status checks)
- Use `failed_when: false` sparingly — only when failure is expected and handled
- Prefer `ansible.utils.ipwrap` for IPv6-safe IP address formatting in templates
- Use `group_name_master` variable instead of hardcoding `master` group name
- Systemd service files use restart policies (`Restart=on-failure`)

### Templates (Jinja2)

- Templates live in `roles/<role>/templates/` and use `.j2` extension
- IPv6 addresses must be wrapped: `{{ ip | ansible.utils.ipwrap }}`

### Task Idempotency

- Many network/service operations are non-idempotent by nature; document these explicitly
- The `download` role checks if the binary already exists and matches version before downloading
- Service restart handlers are used to avoid unnecessary restarts

---

## Code Quality & Linting

### Pre-commit (mandatory before PRs)

```bash
# Install hooks
pip install pre-commit
pre-commit install

# Run manually on all files
pre-commit run --all-files
```

Hooks enforced (`.pre-commit-config.yaml`):
- `requirements-txt-fixer` — Sort requirements files
- `sort-simple-yaml` — Sort simple YAML lists
- `detect-private-key` — Block accidental secret commits
- `yamllint` — YAML formatting
- `ansible-lint` — Ansible best practices
- `shellcheck` — Shell script linting
- CRLF removal, tab removal, smart-quote normalization

### ansible-lint

```bash
ansible-lint
```

Configuration in `.ansible-lint`:
- Excludes `.cache/`, `.github/`, and `molecule/` directories
- Skips `fqcn-builtins` rule

### yamllint

```bash
yamllint .
```

Configuration in `.yamllint`.

---

## Testing with Molecule

Molecule uses **Vagrant + VirtualBox** as the driver. Tests run on macOS in CI.

### Prerequisites

- Vagrant installed
- VirtualBox installed
- VirtualBox host-only network configured:
  - `192.168.30.0/24`
  - `fdad:bad:ba55::/64` (for IPv6 scenario)

### Test Scenarios

| Scenario | Topology | Purpose |
|----------|----------|---------|
| `default` | 3 masters (Ubuntu 22.04, Debian 11, Rocky 9) + 2 workers | Full HA cluster with mixed OS |
| `ipv6` | 1 master + 1 worker | IPv6 connectivity validation |
| `single_node` | 1 node | Single-node cluster (no HA) |

### Running Tests

```bash
# Run specific scenario
cd molecule/<scenario>
molecule test

# Or from repo root
molecule test -s default
molecule test -s ipv6
molecule test -s single_node

# Individual phases (for development)
molecule create -s default
molecule converge -s default
molecule verify -s default
molecule destroy -s default
```

### Test Sequence

`dependency → lint → cleanup → destroy → syntax → create → prepare → converge → verify → side_effect (reset) → cleanup → destroy`

The **side_effect** phase runs `molecule/resources/reset.yml` to test the reset playbook, then re-converges to verify idempotency.

---

## CI/CD (GitHub Actions)

Workflows are in `.github/workflows/`:

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `ci.yml` | PR / push to master (excl. README) | Orchestrates lint → test |
| `lint.yml` | Called by ci.yml | Runs pre-commit hooks (Python 3.11) |
| `test.yml` | Called by ci.yml | Parallel Molecule tests (macOS 12, 90min timeout) |

Test artifacts (logs) are uploaded on failure.

---

## Common Tasks

### Add support for a new OS

1. Update `roles/prereq/tasks/main.yml` with OS-specific conditions
2. Add OS to the appropriate `molecule/default/molecule.yml` platform list
3. Test with `molecule test -s default`

### Add a new configuration variable

1. Define the variable with a default in the appropriate `roles/<role>/defaults/main.yml`
2. Document it in `inventory/sample/group_vars/all.yml` with a comment
3. Use the variable in role tasks or templates
4. Update this file's variable table if it's user-facing

### Update k3s version

Change `k3s_version` in `inventory/<cluster>/group_vars/all.yml`. The `download` role handles binary fetching and SHA256 verification automatically.

### Update MetalLB or kube-vip versions

Update the version variables in `group_vars/all.yml`:
- `kube_vip_tag_version`
- `metal_lb_speaker_tag_version`
- `metal_lb_controller_tag_version`

### Reset and redeploy a cluster

```bash
# Teardown
ansible-playbook reset.yml -i inventory/my-cluster/hosts.ini

# Redeploy
ansible-playbook site.yml -i inventory/my-cluster/hosts.ini
```

---

## Pull Request Checklist

From `.github/PULL_REQUEST_TEMPLATE.md`, PRs must verify:

- [ ] Tested `site.yml` (full deployment)
- [ ] Tested `reset.yml` (teardown)
- [ ] Pre-commit hooks pass (`pre-commit run --all-files`)
- [ ] Molecule tests pass (at least the affected scenario)

---

## Architecture Notes

- **kube-vip** runs as a DaemonSet on control plane nodes, providing a VIP (`apiserver_endpoint`) for the Kubernetes API server. The VIP manifest (`vip.yaml.j2`) is deployed as a static pod manifest in `/var/lib/rancher/k3s/server/manifests/`.
- **MetalLB** is deployed via manifests placed in the same static manifests directory, then configured with a custom `IPAddressPool` and `L2Advertisement` after the cluster is ready (`k3s_server_post` role).
- **k3s** uses embedded etcd for HA (no external etcd required). The first master initializes the cluster; subsequent masters join using `--server` flag pointing to the VIP.
- **Binary download** fetches from GitHub releases, verifies SHA256, and installs to `/usr/local/bin/k3s`. Architecture is auto-detected from Ansible facts.
