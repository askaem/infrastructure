# Home lab server baseline

Start with **Valinor**, your MINISFORUM AI X1 Pro-470 running Ubuntu Server
26.04 LTS. Run Ansible from Ubuntu in **WSL2 on your Windows laptop**, using
VS Code's WSL connection. The same baseline supports fresh Ubuntu Server
24.04/26.04 LTS installations on 64-bit Pi 5 hardware.

This is a configuration package to run from your network. It has not been
applied to Valinor or any other home server.

## The standard

| Area | Configuration |
| --- | --- |
| Host identity | Lowercase physical hostname, initially `valinor`; `home.arpa` naming convention |
| Network | Wired Ethernet and router DHCP reservation; keep current network configuration |
| Control | Ansible over SSH from WSL; one host at a time |
| Administrator | Existing non-root sudo login, plus the `homelab` group; sudo still requires your password |
| SSH | Ed25519 key; key-only SSH and no root SSH after staged verification; current port retained |
| Firewall | UFW deny incoming, allow outgoing; SSH allowed from your specified management subnet(s) |
| Time | Chrony; UTC server timezone by default, configurable |
| Updates | Daily Ubuntu security updates; no automatic reboot |
| Logs | Persistent systemd journal, up to 256 MB and 14 days |
| Files | `/srv/compose`, `/srv/data`, `/srv/backups`; Valinor also has `/srv/ollama` and `/srv/open-webui` |
| Containers | Separate Docker Engine + Compose playbook for Valinor; bounded container logs |
| Backups | Local staging directory only; separate-storage backups and restore testing are a later step |

The hostname entry in `/etc/hosts` affects that server only. It does not create
a Pi-hole record, configure LAN DNS, or change the router's DHCP reservation.
The standard time daemon is Chrony; installing it may replace the distribution's
other time synchronization package.

## 1. Prepare the controller

In your **WSL Ubuntu terminal**, check Python:

```bash
python3 --version
```

Use Python **3.12 or newer supported by Ansible 2.20 (3.12–3.14)**. Ubuntu
24.04 or 26.04 in WSL is suitable. Ansible's controller runs in Linux, while
your editor can remain VS Code on Windows.

Extract this folder to `~/projects/homelab` in WSL's Linux filesystem. Avoid
putting it in `/mnt/c`; Windows-mounted permissions can interfere with Ansible
configuration discovery and SSH key permissions.

```bash
sudo apt update
sudo apt install -y python3-venv openssh-client git unzip
cd ~/projects/homelab
bash scripts/setup-controller.sh
source .venv/bin/activate
ansible --version
```

The setup script installs a controller-local virtual environment and the two
Ansible collections. It preserves any existing local inventory and overrides.
Ansible core and collection versions are pinned to the versions checked with
this package. Review and retest dependency updates before changing those pins.
See `docs/VALIDATION.md` for package validation.

## 2. Configure your host and management subnet

Edit `ansible/inventories/home/hosts.yml`:

```yaml
all:
  children:
    standardized_servers:
      hosts:
        valinor:
          ansible_host: YOUR_VALINOR_LAN_IP
          ansible_user: YOUR_EXISTING_LINUX_LOGIN
          ansible_port: 22
    docker_hosts:
      hosts:
        valinor: {}
```

Edit `ansible/inventories/home/group_vars/all/local.yml`:

```yaml
baseline_management_cidrs:
  - YOUR_MANAGEMENT_SUBNET_IN_CIDR_NOTATION
```

For example, **if** your actual LAN is `192.168.1.0/24`, put that value in the
list. A single controller IPv4 address can use `/32`; IPv6 can use `/128`.
Use a subnet reservation or stable controller address if restricting SSH to
one machine. The access stage checks the SSH source address as seen by the
server, which matters when using WSL, NAT or a VPN.

`ip -4 address` and `ip -4 route` on Valinor show its configured address and
connected network. A management VLAN can be different from the server subnet.
Add each management IPv4/IPv6 subnet you need. The first rollout should use a
direct LAN connection, without a jump host or SSH proxy.

The local inventory and `local.yml` are excluded from Git by default. Shared
configuration and public keys may go in a private repository; keep passwords,
private keys, tokens and `.env` files out.

## 3. Establish SSH key access

Create a dedicated key in **WSL**, if you do not already have one:

```bash
ssh-keygen -t ed25519 -a 100 -f ~/.ssh/id_ed25519_homelab -C homelab-admin
```

Choose a passphrase. If you already use another key, set
`baseline_private_key_file` in `local.yml` instead. Keep the private key on
your controller; only the `.pub` file belongs on servers.

Replace `YOUR_LOGIN` and `YOUR_VALINOR_IP` in the next commands. Compare the
first connection's fingerprint with Valinor's console before accepting it:

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Run that fingerprint command **on Valinor's console**. Run these commands in
WSL to install and load the controller key:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519_homelab.pub YOUR_LOGIN@YOUR_VALINOR_IP
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519_homelab
ssh -i ~/.ssh/id_ed25519_homelab YOUR_LOGIN@YOUR_VALINOR_IP
```

If password SSH is already disabled, add the public key through Valinor's
console instead of `ssh-copy-id`. Check `sudo -v` in your server login to
verify the existing account can administer the server.

The first interactive SSH connection also records the host key for later
strict verification. Keep one working server session open through stage 5.
An SSH key avoids a login password prompt; Ansible's `-K` still asks for the
server account's sudo password.

## 4. Apply the common baseline

From `~/projects/homelab`, with the virtual environment active:

```bash
ansible-inventory --graph
ansible valinor -m ansible.builtin.ping --private-key ~/.ssh/id_ed25519_homelab
ansible-playbook ansible/playbooks/10-baseline.yml --limit valinor -K --private-key ~/.ssh/id_ed25519_homelab
```

Use your chosen private key path if it differs. Ansible's `ping` tests SSH and
Python connectivity, rather than an ICMP ping. This stage adds the controller
public key without deleting existing keys. It leaves SSH authentication and
the existing firewall state in place.

Log out and back in after the group change, then check a separate key-only
session from WSL:

```bash
ssh -o BatchMode=yes -o PasswordAuthentication=no -o KbdInteractiveAuthentication=no -o IdentitiesOnly=yes -i ~/.ssh/id_ed25519_homelab YOUR_LOGIN@YOUR_VALINOR_IP true
```

## 5. Apply SSH and firewall settings

Run only after the baseline completes and fresh key login works:

```bash
ansible-playbook ansible/playbooks/20-secure-access.yml --limit valinor -K --private-key ~/.ssh/id_ed25519_homelab --check --diff
ansible-playbook ansible/playbooks/20-secure-access.yml --limit valinor -K --private-key ~/.ssh/id_ed25519_homelab
```

The playbook tests a new key-only session, validates the management CIDRs,
checks the current SSH port, adds SSH allow rules, and then enables UFW. It
verifies another new session before writing the SSH snippet. It validates the
complete SSH configuration and effective settings before reloading SSH, then
tests another fresh session. SSH failures trigger restoration of the previous
managed snippet. The UFW rules remain as applied; they are not rolled back.

Check mode previews UFW after prerequisites have been installed. It deliberately
skips the SSH write/reload block, whose validation depends on installed files.
It does not prove that real changes will succeed.

UFW rules are additive: existing allow rules are preserved and must be reviewed
in `ufw status verbose`. This starter does not revoke an old broad SSH rule or
purge rules belonging to other services. It does not change routed/forwarding
policy. Only the SSH rule is added by this starter; later services need their
own access rules. Existing cluster nodes need a cluster-specific profile first.

## 6. Install Docker on Valinor

```bash
ansible-playbook ansible/playbooks/30-docker.yml --limit valinor -K --private-key ~/.ssh/id_ed25519_homelab
```

This uses Docker's official signed APT repository, installs Engine, Buildx and
Compose, and validates the daemon configuration. It refuses to remove
conflicting container runtimes or overwrite a legacy Docker repository setup.
Existing daemon JSON is merged with the baseline; a backup is kept when changed.
Applying daemon changes can restart Docker, so schedule repeat runs around
running workloads. Do not rely on a first-install Docker `--check` run: packages
and Python repository dependencies must exist for all later checks to work.

Use `sudo docker ...`. The starter does not add your account to Docker's group.
New bridge networks default published ports to loopback, and container logging
uses bounded local logs. Still specify host IPs explicitly in each Compose file.
Existing networks and explicit port bindings can override the default.

Docker-published ports can bypass UFW. For initial service access use a loopback
binding, such as `127.0.0.1:3000:3000`, with an SSH tunnel:

```bash
ssh -N -L 3000:127.0.0.1:3000 -i ~/.ssh/id_ed25519_homelab YOUR_LOGIN@YOUR_VALINOR_IP
```

No application, model, GPU driver or Kubernetes component is installed here.

## 7. Verify and record the result

```bash
ansible-playbook ansible/playbooks/90-verify.yml --limit valinor -K --private-key ~/.ssh/id_ed25519_homelab
```

Run verification after Docker installation because Valinor belongs to the Docker
group in the inventory. Chrony may need a short period to establish a source;
if the synchronization assertion fails, check NTP connectivity and rerun.

On Valinor, also inspect:

```bash
sudo ufw status verbose
sudo systemctl --failed
sudo journalctl --disk-usage
sudo docker info --format '{{.LoggingDriver}}'
sudo docker compose version
```

Tick items in `docs/rollout-checklist.md` only after observing the result.
Review a second baseline run: unchanged configuration should produce no changes.
Routine package upgrades can be applied separately:

```bash
ansible-playbook ansible/playbooks/80-maintenance.yml --limit valinor -K --private-key ~/.ssh/id_ed25519_homelab
```

Reboot manually during an appropriate maintenance window when requested.

## Add the next Ubuntu server

Add the host under `standardized_servers`, create
`ansible/inventories/home/host_vars/HOSTNAME.yml` for its differences, establish
key login, and repeat the stages with `--limit HOSTNAME`. Add it to `docker_hosts`
only if it should be a standalone Docker server. Keep service names separate
from physical hostnames when DNS is configured later.

Leave Home Assistant OS, Kali/Pi 2, Pi 3 devices and existing MicroK8s nodes out
of this first rollout. A later cluster phase should define its required ports
and routing before the host firewall is enabled there. Tailscale, redundant
Pi-hole/Unbound, backup scheduling and GPU support can build on this baseline.

## Repository layout

- `ansible/inventories/home`: hosts and shared/host-specific variables.
- `ansible/playbooks`: ordered configuration and verification entry points.
- `ansible/roles`: shared baseline, access checks and optional Docker.
- `compose`: future Compose definitions.
- `kubernetes`: future cluster definitions.
- `docs`: rollout checklist, recovery notes, sources and validation record.
- `scripts`: controller setup.

After customizing, commit the configuration to your private GitHub homelab
repository. This package does not create or publish a repository.

Read `docs/recovery.md` before the access stage and keep console access available.
