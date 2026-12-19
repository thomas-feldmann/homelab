# My homelab

I run many of the services at home that others use the cloud for: files, calendars, contacts, documents and media. It is also where I try out new things and learn what really matters in operations: that everything keeps running when a device fails.

This page describes how it is built. It contains no code.

```mermaid
flowchart TB
    I((Internet))
    V[Rented server<br>websites, game servers, sign-in]
    subgraph home [Home network]
        M[Main server, Unraid<br>about 85 containers, virtual machines]
        S[Synology NAS<br>standby services, second DNS server]
        P[Proxmox server<br>virtual machines, Kubernetes, copies]
        C[PC, laptop, phone]
    end
    B[(Encrypted backup<br>in a data centre)]
    I --- V
    V -- encrypted tunnel --- M
    C --- M
    M -- every night --> S
    M -- every night --> P
    M -- every day --> B
```

## Machines

| Machine | What it does |
|---|---|
| **Main server** | Unraid on an Intel Core i5-12600K with 64 GB of RAM. Eight data disks with 128 TB in total, plus two parity disks, so two disks can fail at the same time. It runs about 85 Docker containers and several virtual machines. |
| **Standby server** | A Synology NAS. If the main server does not answer for more than ten minutes, it starts the most important services on its own. |
| **Virtualisation** | Proxmox VE on an AMD Ryzen 5 1600 with 32 GB of RAM. It runs test systems and a small Kubernetes cluster, and holds copies of 23 more services that I can start by hand. |
| **Server on the internet** | A rented server with Debian. It runs my websites, the game servers of [Ant Wars](https://ant-wars.org/?ref=github) and a central sign-in for my services. |

## Services

| Area | Programs |
|---|---|
| Files, calendars, contacts | Nextcloud, Baikal, Syncthing |
| Documents and mail | Paperless-ngx, a mail archive, Roundcube |
| Media | Jellyfin, Audiobookshelf, Calibre-Web, RomM |
| Network | AdGuard Home, NetBird, SWAG (nginx), NetAlertX, netboot.xyz |
| Sign-in and protection | Authelia, CrowdSec |
| Monitoring | Uptime Kuma, Scrutiny, Glances, messages to my phone |
| Development | Git, Gitea, a package cache and my own package repository |

## Network

- My internet connection has no public IPv4 address of its own. Anything that should be reachable from outside goes through encrypted tunnels. Everything else stays in the home network or the VPN.
- My own DNS server with an ad filter runs on two devices. The second one copies the settings of the first every 15 minutes. If one fails, the internet keeps working.
- New systems are installed over the network. Ansible sets up my test systems with different Linux distributions.

## What happens when something fails

| Failure | What happens |
|---|---|
| One or two disks in the main server | Everything keeps running. The parity disks replace the missing data until new disks are in. |
| The main server | The Synology starts the most important services on its own, for example Nextcloud, document management and the calendar. Other copies on the Proxmox server are started by hand. |
| A DNS server | The second one answers. |
| A Kubernetes node | The other two keep the cluster running. |
| Deleted files, fire or theft | The encrypted backup outside my home is still there. |

The standby copies are as old as the last night. Changes since then are missing during an outage, and I decide afterwards which version to keep. Data from an outage is never overwritten automatically.

## Backups

Parity is not a backup: it helps when a disk fails, but not with deleted files or a fire. So there is also a daily encrypted backup with [restic](https://restic.net) to a data centre.

- **Scope:** documents, photos, projects, application data and the settings of the server
- **Databases:** exported one by one first, and the exports are checked
- **Retention:** 7 daily, 4 weekly and 6 monthly versions
- **Checks:** every week, restic checks the repository and reads back a sample. If something fails, I get a message.
- **Not included:** films, games and anything else that can be downloaded again

## Kubernetes

Three virtual machines form a full cluster, installed with kubeadm and Ansible. Any one of them may fail. I use it for learning, so nothing important depends on it.

## Who does what

I plan and decide what runs and how it fits together. Claude Code helps me with scripts and setup.

More about me: [feldmann-thomas.de](https://feldmann-thomas.de/?ref=github)
