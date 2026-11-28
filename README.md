# ansible

Ansible playbooks for building and running a small home-lab and cloud footprint:

- **salaserver**: a bare-metal Ubuntu host that runs KVM, a set of Ubuntu VMs, and a **Kubernetes** cluster (1 control plane + 3 workers) on top of them
- **cloud-vps**: public cloud VMs, a **HAProxy** entry point, and a general-purpose Podman/Docker VM
- **wireguard**: a role and playbooks that install a **WireGuard** VPN server and manage its peers

It pairs with the [terraform-hetzner](https://github.com/fsklenar/terraform-hetzner) repository, whose `create-*.sh` scripts create the cloud VMs and then call these playbooks.

## Table of contents

- [Repository structure](#repository-structure)
- [Requirements](#requirements)
- [Inventory](#inventory)
- [1. salaserver: host, VMs and Kubernetes](#1-salaserver-host-vms-and-kubernetes)
- [2. cloud-vps: HAProxy and cloud VMs](#2-cloud-vps-haproxy-and-cloud-vms)
- [3. wireguard: VPN server and peers](#3-wireguard-vpn-server-and-peers)
- [Secrets and environment variables](#secrets-and-environment-variables)
- [Other documentation](#other-documentation)
- [Security notes](#security-notes)
- [License](#license)

## Repository structure

```
.
├── salaserver/
│   ├── hostserver/               # bare-metal host: users, Docker, KVM, VM images
│   │   ├── 01-initial-setup.yaml
│   │   ├── 02-docker.yaml
│   │   ├── 03-kvm.yaml
│   │   ├── 04-ubuntu-vm-preparation.yaml
│   │   └── vars/                 # netplan bridge, libvirt network, VM netplan, shutdown script
│   ├── k8s-vms/                  # inside the VMs: Kubernetes prerequisites
│   │   ├── 01-vm-initial-setup.yaml
│   │   └── 02-vm-kube-config.yaml
│   └── vars/                     # common_vars.yaml + one vars file per VM (control-plane, worker01-03)
├── cloud-vps/
│   ├── common/                   # initial setup, DNS, Docker, reboot, Tailscale, password
│   ├── vms/
│   │   ├── haproxy/              # HAProxy + WireGuard public-key page
│   │   └── linuxadmin-vm/        # Podman, swap, cron jobs
│   └── vars/                     # common-vars.yaml, haproxy.cfg
├── wireguard/                    # standalone project with its own inventory
│   ├── wireguard.yml             # full install
│   ├── add-peers.yml             # peers only, no restart
│   ├── peers/peers.yml           # peer list
│   ├── group_vars/wireguard/     # vars.yml (+ vault.yml, not in Git)
│   ├── inventory/hosts.yml
│   └── roles/wireguard/          # install, configure, peers tasks + templates
├── ansible-installation.md       # step-by-step host + VM setup
├── kubernetes-installation.md    # kubeadm, CNI, CoreDNS, metrics fixes
├── kvm-commands.md               # virsh / virt-install / qcow2 tips
└── LICENSE                       # GPL-3.0
```

## Requirements

- Ansible on your workstation (`ansible-core` is enough) and on the host server, from the Ansible PPA:
  ```bash
  sudo apt update
  sudo apt install software-properties-common
  sudo add-apt-repository --yes --update ppa:ansible/ansible
  sudo apt install ansible        # or: ansible-core
  ```
- Collections used by the playbooks:
  ```bash
  ansible-galaxy collection install community.crypto community.general ansible.posix
  ```
- Target systems: Ubuntu 24.04 (apt-based). The WireGuard role also has a RHEL/dnf branch.
- An SSH key pair on your workstation. The playbooks install `~/.ssh/id_ed25519.pub` (some steps use `id_rsa.pub` or `id_rsa_salauser.pub`, see [Security notes](#security-notes)).

## Inventory

The inventory is **not stored in this repo** (except for `wireguard/`). Create `/etc/ansible/hosts` or pass `-i`. Example for the home lab:

```ini
[servers]
salaserver   ansible_host=192.168.0.201

[vms]
k8smaster    ansible_host=192.168.0.202
k8sworker01  ansible_host=192.168.0.211
k8sworker02  ansible_host=192.168.0.212
k8sworker03  ansible_host=192.168.0.213
```

The cloud playbooks expect these groups: `cloud-vps` (all cloud VMs), `cloud-vps-haproxy` (the proxy) and `docker-vm` (a VM that gets the Docker stack). One host is expected to be named `cloud-linuxadmin`, which skips the extra user creation in `salaserver/hostserver/01-initial-setup.yaml`.

Generate a default config and set the remote user:

```bash
ansible-config init --disabled > ansible.cfg
# in ansible.cfg
remote_user=ansible
```

## 1. salaserver: host, VMs and Kubernetes

Shared settings are in [`salaserver/vars/common_vars.yaml`](salaserver/vars/common_vars.yaml): Kubernetes version (`kubectl_ver`), runc and CNI plugin versions, node names and IPs, user names, Ubuntu cloud image URL and apt repository lines.

### Step 1: prepare the host

The first run uses the existing sudo user and a password. Later runs use the dedicated `ansible` user.

```bash
cd salaserver/hostserver
ansible-playbook 01-initial-setup.yaml --ask-become-pass -u <adminuser>
ansible-playbook 01-initial-setup.yaml
ansible-playbook 02-docker.yaml
ansible-playbook 03-kvm.yaml
```

| Playbook | What it does |
|----------|--------------|
| `01-initial-setup.yaml` | Full upgrade; creates the `ansible` and admin users with passwordless sudo; installs your SSH key; sets timezone (Europe/Bratislava); root login `prohibit-password`; **disables SSH password login**; SSH keep-alives; sets `mitigations=off` in GRUB; installs curl, vim, git, ufw, gh, virt-top and `cloudflared` on the `servers` group |
| `02-docker.yaml` | Installs Docker CE, adds users to the `docker` group; on `servers` also clones the `fsklenar/docker` repo to `/srv/data/docker`, installs docker-compose and adds an `@reboot` cron job that runs `runall.sh` |
| `03-kvm.yaml` | Installs QEMU/KVM, libvirt, virtiofsd; creates `/srv/data/{iso,img,virtiofs/...}` (virtiofs folders for prometheus, grafana, wordpress, mysql, elastic, immich-psql, gitlab); installs the `shut` script; configures a `br0` netplan bridge and a libvirt `bridged-network` |

### Step 2: create the VM images

One playbook, one vars file per VM:

```bash
ansible-playbook 04-ubuntu-vm-preparation.yaml --extra-vars "@../vars/control-plane.yaml"
ansible-playbook 04-ubuntu-vm-preparation.yaml --extra-vars "@../vars/worker01.yaml"
ansible-playbook 04-ubuntu-vm-preparation.yaml --extra-vars "@../vars/worker02.yaml"
ansible-playbook 04-ubuntu-vm-preparation.yaml --extra-vars "@../vars/worker03.yaml"
```

It downloads the Ubuntu 24.04 cloud image, grows the disk by 25 GB, and uses `virt-customize` to set a random root password (shown in the output), a static IP (`vm_ip`), hostname, timezone and your SSH key. It skips VMs whose image already exists.

| VM | Image | IP | Hostname |
|----|-------|----|----------|
| control plane | `ubuntu-controlplane-01.img` | 192.168.0.202 | `k8smaster` |
| worker 1 | `ubuntu-worker-01.img` | 192.168.0.211 | `k8sworker01` |
| worker 2 | `ubuntu-worker-02.img` | 192.168.0.212 | `k8sworker02` |
| worker 3 | `ubuntu-worker-03.img` | 192.168.0.213 | `k8sworker03` |

### Step 3: define the VMs in libvirt

Creating and starting the VMs is done by hand with `virt-install`. See [kvm-commands.md](kvm-commands.md#creation-of-vms---control-plane-worker-nodes). Then:

1. Add shared memory backing (`virsh edit <domain>`, `<memoryBacking>` with `access mode='shared'`, optionally hugepages).
2. Attach the virtiofs share used for Kubernetes persistent volumes:
   ```bash
   virsh attach-device --config <domain> --file salaserver/vars/virtiofs.xml
   ```
3. Run the base playbooks against each VM:
   ```bash
   ansible-playbook salaserver/hostserver/01-initial-setup.yaml -u root -l <vm_name>
   ansible-playbook salaserver/hostserver/02-docker.yaml -l <vm_name>
   ```

### Step 4: Kubernetes prerequisites on the VMs

```bash
ansible-playbook salaserver/k8s-vms/01-vm-initial-setup.yaml
# limit to some VMs
ansible-playbook salaserver/k8s-vms/01-vm-initial-setup.yaml -e target_hosts=k8sworker01
```

Installs `kubeadm`, `kubelet`, `kubectl` (held at the version in `kubectl_ver`) and `etcd-client`; adds the node entries to `/etc/hosts`; loads `overlay` and `br_netfilter`; sets the required sysctl values; installs runc and the CNI plugins; configures containerd with `SystemdCgroup = true`; installs Munin node; and mounts the virtiofs share at `/srv/virtiofs`.

Reboot the VMs afterwards (`virsh reboot <domain>`).

### Step 5: create the cluster

Follow [kubernetes-installation.md](kubernetes-installation.md): `kubeadm init`, a CNI (Flannel or Cilium), joining the workers, CoreDNS, and the kube-proxy / scheduler / controller / etcd metrics fixes.

Then configure the control plane (kubeconfig for the login user, `/srv/data`, `cloudflared` tunnel service):

```bash
export CLOUDFLARE_TUNNEL_TOKEN="..."
ansible-playbook salaserver/k8s-vms/02-vm-kube-config.yaml
```

Cluster workloads are then deployed with Argo CD from [argocd-salaserver](https://github.com/fsklenar/argocd-salaserver).

## 2. cloud-vps: HAProxy and cloud VMs

Common settings (users, Docker repo line, SSL paths, Cloudflare zone) are in [`cloud-vps/vars/common-vars.yaml`](cloud-vps/vars/common-vars.yaml).

### Common playbooks (`cloud-vps/common/`)

| Playbook | Purpose |
|----------|---------|
| `01-initial-setup.yaml` | Creates `ansible`, admin and `salauser` users; sudo; SSH keys; **root login disabled**, **password login disabled**; timezone; curl and vim. Run first as `-u root` on a fresh VM |
| `dns.yaml` | Creates or updates a Cloudflare A record. Needs `-e dns_content=<ip>` and `-e cf_api_token=<base64 token>` plus a `dns_record` from the VM's `vars.yaml` |
| `docker-install.yaml` | Installs Docker CE; on the `docker-vm` group clones the Docker repo and adds an `@reboot` cron job |
| `tailscale-setup.yaml` | Installs Tailscale and joins the tailnet with an OAuth client (tag `k8s-node`) |
| `reboot.yaml` | Reboots the target hosts |
| `set-password.yaml` | Prompts for and sets a user password |

Most playbooks accept `-e target_hosts=<group or host>`.

### HAProxy VM (`vms/haproxy/`)

```bash
cd cloud-vps

# 1. DNS record for the new VM
ansible-playbook common/dns.yaml -e dns_content=<ip> -e cf_api_token="<base64 token>" -e "@vms/haproxy/vars.yaml"

# 2. base setup, then WireGuard (see section 3), then HAProxy
ansible-playbook common/01-initial-setup.yaml -u root
ansible-playbook vms/haproxy/haproxy.yaml -e sslcert="<base64 cert>" -e sslkey="<base64 key>"
ansible-playbook common/reboot.yaml
```

`haproxy.yaml` installs HAProxy, deploys `vars/haproxy.cfg`, installs the TLS certificate you pass in (or generates a self-signed one) and builds the PEM bundle.

[`vars/haproxy.cfg`](cloud-vps/vars/haproxy.cfg) behaviour:

| Port | Behaviour |
|------|-----------|
| 80 | HTTP, redirected to HTTPS |
| 443 | TCP passthrough to `127.0.0.1:8043` (the tunnel back to the home cluster) |
| 444 | TLS, serves the WireGuard **public** key as plain text |

The whole sequence is automated by `create-haproxy.sh` in the terraform-hetzner repo.

### Linux admin VM (`vms/linuxadmin-vm/`)

```bash
ansible-playbook common/01-initial-setup.yaml -u root
ansible-playbook vms/linuxadmin-vm/linuxadmin.yaml
```

Installs Podman and WireGuard, creates a 2 GB swap file, and sets cron jobs (containers at boot, an extra `10.1.0.5/32` address at boot, daily and weekly backup scripts).

## 3. wireguard: VPN server and peers

A self-contained project with its own inventory (`wireguard/inventory/hosts.yml`, host `proxy.linuxadmin.eu`, user `root`). Run everything from the `wireguard/` folder.

Defaults in `group_vars/wireguard/vars.yml`: interface `wg0`, port `51820/udp`, server address `10.8.0.1/24`, full-tunnel routing (`0.0.0.0/0, ::/0`), keep-alive 25 s, IPv4/IPv6 forwarding with NAT via iptables.

```bash
cd wireguard
ansible-galaxy collection install ansible.posix

# full install (first time): installs packages, generates server keys, writes wg0.conf, starts wg-quick@wg0
ansible-playbook -i inventory/hosts.yml wireguard.yml

# update peers only (no reinstall, no restart; uses `wg syncconf`)
ansible-playbook -i inventory/hosts.yml add-peers.yml

# only peer tasks / dry run / status
ansible-playbook -i inventory/hosts.yml wireguard.yml --tags peers
ansible-playbook -i inventory/hosts.yml wireguard.yml --check
ansible wireguard -i inventory/hosts.yml -m shell -a "wg show" --become
```

### Adding a peer

Append to `peers/peers.yml` and run `add-peers.yml`:

```yaml
  - name: "desktop-charlie"
    public_key: "NEW_PEER_PUBLIC_KEY"
    allowed_ips: "10.8.0.6/32"
    preshared_key: ""
    persistent_keepalive: 25
    enabled: true
```

Set `enabled: false` to remove a peer from the config. `add-peers.yml` loads `group_vars/wireguard/vault.yml`, which is excluded from Git (see below).

## Secrets and environment variables

Nothing sensitive is stored in the repository. Provide these at run time:

| Name | Used by | How |
|------|---------|-----|
| `cf_api_token` | `cloud-vps/common/dns.yaml` (decoded from base64 by `common-vars.yaml`) | `-e cf_api_token=...` |
| `dns_content` | `dns.yaml` | `-e dns_content=<ip>` |
| `sslcert`, `sslkey` | `vms/haproxy/haproxy.yaml` (base64) | `-e` flags; without them a self-signed cert is generated |
| `CLOUDFLARE_TUNNEL_TOKEN` | `salaserver/k8s-vms/02-vm-kube-config.yaml` | environment variable |
| `TAILSCALE_CLIENT_ID`, `TAILSCALE_CLIENT_SECRET` | `cloud-vps/common/tailscale-setup.yaml` | environment variables |
| `wireguard/group_vars/wireguard/vault.yml` | `wireguard/add-peers.yml` | create locally, ideally with `ansible-vault` |

`.gitignore` excludes `.ansible`, `vault.*` and `.secret`.

## Other documentation

| File | Content |
|------|---------|
| [ansible-installation.md](ansible-installation.md) | Ansible install, inventory, ordering of the host and VM playbooks, virtiofs setup |
| [kubernetes-installation.md](kubernetes-installation.md) | `kubeadm init`, Flannel / Cilium, joining workers, CoreDNS, monitoring metric fixes |
| [kvm-commands.md](kvm-commands.md) | `virt-install` for each node, console access, autostart, mounting qcow2 images |
| [wireguard/README.md](wireguard/README.md) | WireGuard usage cheat sheet |

## Security notes

- The initial-setup playbooks **disable SSH password authentication** and restrict root login. Make sure your key is installed before you reboot or re-run them.
- `salaserver/hostserver/01-initial-setup.yaml` sets `mitigations=off` (CPU vulnerability mitigations disabled) for performance. Remove that task on shared or internet-facing hosts.
- `04-ubuntu-vm-preparation.yaml` prints the generated VM root password in the Ansible output and briefly writes it to `/tmp/passwordfile`. Change it after first login.
- Key files differ between playbooks: `id_ed25519.pub` for users, `id_rsa.pub` for VM images, `id_rsa_salauser.pub` for `salauser`. Make sure the ones you need exist.
- The WireGuard public key is intentionally published on HAProxy port 444. The private key stays in `/etc/wireguard` (mode `0600`).
- The `ansible` user gets passwordless sudo.

## License

Licensed under the [GNU General Public License v3.0](LICENSE).
