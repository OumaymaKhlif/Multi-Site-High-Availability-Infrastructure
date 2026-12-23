# Multi-Site High-Availability Infrastructure

![Vagrant](https://img.shields.io/badge/Vagrant-1868F2?style=for-the-badge&logo=vagrant&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-2F61B4?style=for-the-badge&logo=virtualbox&logoColor=white)
![Debian](https://img.shields.io/badge/Debian_12-A81D33?style=for-the-badge&logo=debian&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![OPNsense](https://img.shields.io/badge/OPNsense-D94F00?style=for-the-badge&logo=opnsense&logoColor=white)
![HAProxy](https://img.shields.io/badge/HAProxy-106DA9?style=for-the-badge)
![Keepalived](https://img.shields.io/badge/Keepalived-4B5563?style=for-the-badge)
![K3s](https://img.shields.io/badge/K3s-FFC61C?style=for-the-badge&logo=k3s&logoColor=black)
![Traefik](https://img.shields.io/badge/Traefik-24A1C1?style=for-the-badge&logo=traefikproxy&logoColor=white)
![Podman](https://img.shields.io/badge/Podman-892CA0?style=for-the-badge&logo=podman&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![PHP](https://img.shields.io/badge/PHP_8.2-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB_Galera-003545?style=for-the-badge&logo=mariadb&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)

A highly available infrastructure spread over three sites connected by IPsec, hosting a PHP student management application. This repository provisions and configures **Site C** with Vagrant and Ansible. Sites A and B act as failover targets and Galera peers.

## Architecture

```mermaid
flowchart TB
    U([Users]) --> FW[OPNsense]
    FW --> VIP{{"VIP 10.30.30.100<br/>HAProxy ×2 + Keepalived"}}
    VIP --> K3S["K3s: Traefik + PHP app<br/>master + worker"]
    VIP -. "HTTP backup" .-> WEB["Web VM<br/>Nginx + PHP-FPM"]
    VIP -. "failover over IPsec" .-> AB["Sites A and B"]
    K3S -- "SQL through the VIP" --> VIP
    VIP --> DB[("MariaDB")]
    DB <-- "Galera replication" --> AB
```

| VM | IP address | Role |
|---|---|---|
| `haproxy1` / `haproxy2` | 10.30.30.10 / .11 | Load balancers (VRRP master / backup) |
| `web` | 10.30.30.7 | Backup web server |
| `mysql` | 10.30.30.8 | MariaDB Galera node |
| `k3s-master` / `k3s-worker` | 10.30.30.12 / .13 | Kubernetes cluster |

## Key Features

- **Load balancing and failover:** health-checked HAProxy backends behind a virtual IP, with remote sites as backup.
- **Resilient application:** replicas spread across K3s nodes, with request retries and sticky sessions.
- **Replicated database:** three-node MariaDB Galera cluster, one node per site.
- **HTTPS:** certificates issued by a private CA and served by Traefik.
- **Backups:** hourly, checksummed dumps (1-hour RPO target) with automated restore tests.
- **Monitoring:** Prometheus and Grafana dashboards for VMs, HAProxy, Kubernetes and backups.

## Getting Started

**Prerequisites:** Vagrant, VirtualBox with a NAT Network named `siteC-lan` (10.30.30.0/24), Ansible (from Linux or WSL), and an OPNsense gateway at `10.30.30.1`. OPNsense, the IPsec tunnels and Sites A and B are configured separately.

1. Create the VMs:

   ```bash
   vagrant up
   ```

2. Copy each VM's key from `.vagrant/machines/<vm>/virtualbox/private_key` to `~/.ssh/siteC/<vm>` and set its permissions to `600`.

3. Set your own addresses and credentials in `ansible/group_vars/all.yml`.

4. Deploy. The database and load balancers go first because the web role reaches the database through the VIP:

   ```bash
   cd ansible
   ansible-playbook playbook.yml --tags mysql,haproxy
   ansible-playbook playbook.yml
   ```

5. Start the Galera cluster manually: stop MariaDB on all nodes, run `galera_new_cluster` on the node with the most recent data, then start MariaDB on the others.

Use `--tags` to deploy a single component, for example `--tags monitoring`.

| Service | URL |
|---|---|
| Application | `https://app.infra.lan:8443/` |
| Grafana | `https://<wan_ip>:8443/grafana/` |
| HAProxy statistics | `http://10.30.30.100:8405/stats` |

`app.infra.lan` must resolve to the site, and clients must trust `ansible/pki/ca.crt`.

## Backup and Restore

Run these commands on the `mysql` VM:

```bash
sudo restore-db.sh --test   # Test the latest backup without changing live data
sudo restore-db.sh          # Restore it after confirmation (affects all three sites)
```

## Project Structure

```text
├── Vagrantfile          # VM definitions
├── ansible/
│   ├── playbook.yml     # Main playbook
│   ├── inventory/       # Hosts and connection settings
│   ├── group_vars/      # Shared variables
│   ├── pki/             # Private CA and certificates
│   └── roles/           # One role per component
└── sauvegardes/         # Database backups copied from the VM
```

## Security

This is a lab environment. Never commit `.vagrant/`, `ansible/pki/*.key` or `sauvegardes/`, and encrypt the credentials in `group_vars/all.yml` with Ansible Vault before sharing the project.
