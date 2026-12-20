# Proxmox Homelab

A self-built virtualisation and infrastructure project focused on cybersecurity, networking, Linux administration and system management.

<!-- IMAGE: uncomment once the photo is added
![Homelab rack, front view](images/homelab-front.jpg)
-->

| | |
|---|---|
| **Host** | Lenovo ThinkCentre M920q Tiny, Intel Core i5-8500T, 16 GB DDR4 |
| **Hypervisor** | Proxmox VE 9.3 on Debian 13 |
| **Workloads** | 10 unprivileged LXC containers, four of them running Docker |
| **Storage** | 256 GB NVMe for system disks; 2 × 6 TB HDDs on a SAS HBA, pooled with mergerfs |
| **Networking** | Internal NAT-ed network on the host; remote access only through Tailscale |
| **Constraints** | Shared student accommodation network behind CGNAT; no router access; unmanaged switch only |
| **Status** | In active use since summer 2026; documented from the live configuration in December 2026 |

## Contents

1. [Project Overview](#1-project-overview)
2. [Infrastructure](#2-infrastructure)
3. [Containers and Services](#3-containers-and-services)
4. [Network Architecture](#4-network-architecture)
5. [Security Architecture](#5-security-architecture)
6. [Backup and Recovery](#6-backup-and-recovery)
7. [Skills Demonstrated](#7-skills-demonstrated)
8. [Lessons Learned](#8-lessons-learned)
9. [Future Improvements](#9-future-improvements)
10. [How This Documentation Was Produced](#10-how-this-documentation-was-produced)

---

## 1. Project Overview

This repository documents a homelab that I designed, built and maintain myself. It's a single Proxmox VE server housed in a 10-inch mini rack, which I've been developing since summer 2026 alongside the third year of my cybersecurity degree.

The homelab serves two purposes. In practical terms, it brings the services I use day to day, including media, file storage and personal cloud services, onto one machine that I fully control. As a learning environment, it gives me somewhere to put what I study into practice: administering Linux systems, building virtual networks, controlling what can reach each service, and finding where my own configuration falls short.

Two constraints have shaped the design more than anything else. The server is built around a small-form-factor PC, chosen so that it fits neatly into a compact rack in a cupboard, which limits both expansion and memory. It also runs on my student accommodation's shared network, which I don't manage: I have no access to the router and no ability to forward ports. A large part of the project has been working within those limits, in particular keeping every service reachable for me without exposing any of them to the internet.

### Objectives

- Run a reliable, always-on virtualisation platform on compact, modest hardware.
- Keep services separated from one another, so that a problem in one is contained rather than affecting the rest.
- Provide remote access to my services without making any of them publicly accessible.
- Apply the principle of least privilege to accounts, services and access to storage.
- Document the environment accurately, including its known weaknesses and the improvements I have planned.

---

## 2. Infrastructure

The homelab runs on a single physical server, a Lenovo ThinkCentre M920q Tiny, which I've extended with a SAS host bus adapter (HBA) and two 3.5-inch hard drives. It's installed in a 10-inch rack alongside the switch, patch panel and touchscreen display.

```mermaid
flowchart TB
    subgraph RACK["DeskPi RackMate T1 (10-inch, 8U)"]
        SW["TP-Link LS108GP<br/>unmanaged PoE+ switch"]
        PP["12-port Cat6 patch panel"]
        LCD["6.91-inch 1U touchscreen<br/>(custom status dashboard)"]
        subgraph HOST["Lenovo ThinkCentre M920q Tiny: Proxmox VE 9.3"]
            NVME["256 GB NVMe SSD<br/>Proxmox and container disks (LVM-thin)"]
            HBA["LSI SAS2308 HBA<br/>(on a PCIe riser)"]
            subgraph POOL["mergerfs pool: /mnt/storage (~11 TiB)"]
                D1["WD Red Plus 6 TB<br/>/mnt/nas1 (ext4)"]
                D2["WD Red Plus 6 TB<br/>/mnt/nas2 (ext4)"]
            end
            CT["10 unprivileged<br/>LXC containers"]
        end
    end
    HBA --> D1
    HBA --> D2
    NVME --> CT
    POOL -.->|"per-service bind mounts"| CT
    SW --- HOST
    SW --- PP
```

### 2.1 Host Hardware

| Component | Specification |
|---|---|
| System | Lenovo ThinkCentre M920q Tiny (machine type 10RR) |
| CPU | Intel Core i5-8500T: 6 cores, 6 threads, 35 W TDP, Intel VT-x |
| Integrated graphics | Intel UHD Graphics 630, with Quick Sync hardware video encoding and decoding |
| Memory | 16 GB DDR4 (2 × 8 GB), non-ECC; the board supports up to 32 GB |
| System storage | Samsung PM961 256 GB NVMe SSD |
| Storage controller | Broadcom/LSI SAS2308 HBA (SAS-2, 6 Gb/s), fitted using a PCIe riser |
| Bulk storage | 2 × WD Red Plus 6 TB (WD60EFRX, CMR) |
| Network interface | Intel I219-LM onboard Gigabit Ethernet (single port) |

I chose the M920q mainly for its size and appearance, because it fits neatly into a 10-inch rack in a cupboard. It still provides a 6-core CPU with hardware virtualisation support and an integrated GPU that can transcode video in hardware. The trade-off is very limited expansion: the chassis has a single PCIe slot, no 3.5-inch drive bays and no SATA power connectors.

### 2.2 Rack and Supporting Hardware

| Item | Purpose |
|---|---|
| DeskPi RackMate T1 (10-inch, 8U) | Compact rack that fits the available cupboard space |
| TP-Link LS108GP | 8-port Gigabit PoE+ switch (unmanaged), on a 10-inch mounting frame |
| GeeekPi 12-port Cat6 1U patch panel and short Cat6/Cat6A patch leads | Neat, traceable cabling |
| GeeekPi 6.91-inch 1U touchscreen | Displays a custom status dashboard for the host |
| ARCTIC 40 mm and 80 mm fans, with PWM hubs and controllers | Active cooling for the drives and HBA |
| Surge protector | Basic protection against power surges |

<!-- IMAGE: uncomment once the photo is added
![Rack installation showing the switch, patch panel, drives and touchscreen](images/rack-installation.jpg)
-->

### 2.3 Adding Bulk Storage to a Tiny PC

The M920q was never designed to hold 3.5-inch drives, so adding bulk storage was the main hardware challenge of the build, and I solved it in stages. To begin with, I ran a drive in a USB 3.0 enclosure. That worked as a stop-gap, but USB-to-SATA bridges are a common cause of dropped connections in always-on storage, so I wanted the drives on a proper storage controller.

The M920q's only expansion option is a single PCIe slot, reached through a riser. I fitted a riser designed for this model and installed an LSI SAS2308 HBA in it. The HBA presents each drive directly to the operating system, so Proxmox sees the individual disks along with their full SMART health data. An SFF-8087 to 4 × SATA breakout cable connects the HBA to the drives.

Power was the next problem, because the chassis has no SATA power connectors at all. The drives run from a separate 12 V supply through a DC-to-SATA splitter, which has a step-down regulator to provide the 5 V rail the drives also need. A 3D-printed mount holds the drives in the rack. HBAs are designed for the strong airflow of a server chassis, which a Tiny PC in a cupboard doesn't provide, so I added fans to keep the controller and drives cool.

<!-- IMAGE: uncomment once the photos are added
![M920q internals showing the PCIe riser and HBA](images/homelab-internal.jpg)
![3D-printed drive mount with SAS breakout and power cabling](images/drive-mount.jpg)
-->

### 2.4 Virtualisation Platform

| Item | Value |
|---|---|
| Hypervisor | Proxmox VE 9.3.1 |
| Kernel | 7.0.14-31-pve |
| Base operating system | Debian 13 (trixie) |
| Topology | Single standalone node (not clustered) |
| Hostname | `aquamarine` |

Proxmox VE installs directly onto the hardware and provides both full virtual machines, using the Linux kernel's KVM hypervisor, and lightweight Linux containers (LXC). Both are managed through one web interface and a set of command-line tools. A single node suits the hardware and the scale of the lab. Clustering would need additional machines, and nothing the lab does currently requires it.

<!-- IMAGE: uncomment once the screenshot is added
![Proxmox node summary](images/proxmox-dashboard.png)
-->

### 2.5 Storage Layout

| Storage | Type | Backing device | Used for | Capacity |
|---|---|---|---|---|
| `local` | Directory | NVMe (`/var/lib/vz`) | ISO images and container templates | ~68 GiB |
| `local-lvm` | LVM-thin | NVMe | Container system disks | ~141 GiB |
| `/mnt/storage` | mergerfs pool | 2 × 6 TB HDDs (ext4) | Media, personal files and application data | ~11 TiB |

The operating system and every container's system disk sit on the NVMe SSD, which keeps them fast. The container disks use LVM-thin provisioning, which allocates space only as data is actually written. Disks can therefore be sized generously without reserving the full amount up front. The catch is that the pool needs watching: if the space allocated to containers adds up to more than the pool can physically hold, the pool can fill completely and writes will fail for every container at once.

Bulk data lives on the two hard drives. Each drive has its own independent ext4 filesystem, mounted at `/mnt/nas1` and `/mnt/nas2`, and mergerfs combines them into a single mount point at `/mnt/storage`. New files go to whichever drive has the most free space. I chose this over RAID or ZFS for three reasons. If one drive fails, only the files on that drive are lost, whereas a striped RAID 0 array would lose everything. mergerfs is also lightweight, which matters on a host with 16 GB of memory. Finally, drives of different sizes can be added one at a time.

The trade-off is that the pool has no redundancy, so a failed drive takes the files stored on it with it. The drives are mounted by UUID with the `nofail` option, so a missing drive doesn't stop the host from booting, and a systemd mount unit assembles the pool.

### 2.6 Resource Constraints

Memory is the tightest resource. With 16 GB installed, the host has been seen using swap during normal operation, and upgrading to the board's 32 GB maximum is the most effective improvement available. Expansion is the next limit. The single PCIe slot is taken by the HBA, so adding a network card would mean giving something else up or changing hardware, even though I already own a dual-port Intel I350 and an M.2 2.5 GbE adapter for that purpose. All network traffic also passes through one Gigabit port. Finally, there's surge protection but no UPS, and the drives depend on their external 12 V supply.

---

## 3. Containers and Services

The server currently runs ten LXC containers. Each workload has a container of its own, so services can be started, stopped, resourced and rebuilt independently, and a problem in one doesn't directly affect the others.

### 3.1 Container Inventory

| ID | Name | CPU cores / memory limit | Service | Storage pool access |
|---|---|---|---|---|
| 102 | `nas` | 2 / 1 GiB | Samba file sharing | Whole pool |
| 103 | `monitoring` | 1 / 768 MiB | Uptime Kuma service monitoring | None |
| 104 | `navidrome` | 2 / 1 GiB | Navidrome music streaming | Music folder only |
| 105 | `downloader` | 2 / 1 GiB | qBittorrent, behind the Mullvad VPN client | Media folder and whole pool |
| 106 | `jellyfin` | 3 / 2 GiB | Jellyfin media server, with hardware transcoding | Media folder, read-only |
| 107 | `media-arr` | 2 / 3 GiB | Radarr, Sonarr, Lidarr, Prowlarr, Seerr and Byparr (Docker) | Whole pool |
| 108 | `homarr` | 1 / 1 GiB | Homarr service dashboard (Docker) | None |
| 109 | `nextcloud` | 2 / 2 GiB | Nextcloud with PostgreSQL 17 and Redis (Docker) | Personal folder only |
| 110 | `slskd` | 2 / 1 GiB | slskd, a Soulseek client | Its own download folder only |
| 111 | `excalidraw` | 2 / 1.5 GiB | Excalidash, a self-hosted whiteboard based on Excalidraw (Docker) | Its own data and backup folders only |

All ten containers run Debian 13. Two older containers, a Minecraft server and a modpack host (IDs 100 and 101), have been retired and shut down, and are due to be removed.

<!-- IMAGE: uncomment once the screenshots are added
![Proxmox resource tree showing the containers](images/proxmox-guests.png)
![Homarr dashboard](images/homarr.png)
![Uptime Kuma status page](images/uptime-kuma.png)
-->

### 3.2 Why LXC Rather Than Virtual Machines

The services are Linux applications that don't need a kernel of their own, so I run them in LXC containers rather than full virtual machines. A container shares the host's kernel, which means it starts in seconds and uses very little memory beyond the application itself. That matters on a host with 16 GB of RAM. A virtual machine remains the better choice for workloads that need their own kernel, a different operating system, or stronger separation from the host.

### 3.3 Docker Inside Containers

Four of the containers (`media-arr`, `homarr`, `nextcloud` and `excalidraw`) run their applications with Docker. All four are commonly distributed and deployed as Docker images, which makes Docker the simplest way to run and update them. Running Docker inside an unprivileged LXC container requires the `nesting` and `keyctl` features, which I've enabled only for the containers that need them. Giving each Docker stack its own container, rather than running everything on one shared Docker host, keeps the stacks separate from one another. The Nextcloud stack and the media stack, for example, can't interfere with each other.

The remaining services, Samba, Uptime Kuma, Navidrome, qBittorrent, Jellyfin and slskd, are installed natively and run as systemd services inside their containers.

### 3.4 Isolation and Access Decisions

Every container on the host is unprivileged. In an unprivileged container, the root user inside is mapped to an ordinary, unprivileged user ID on the host, so a process that managed to escape its container still wouldn't have root privileges on the host itself. Hardware transcoding and VPN clients are often set up in privileged containers because it's simpler, but here both run in unprivileged containers.

The same thinking applies to storage. Rather than giving every container access to the whole storage pool, I bind-mount only the folder each service actually needs. Navidrome can see only the music folder, Nextcloud only the personal folder, and slskd only its own download folder. The only services with access to the whole pool are Samba, the downloader and the media management stack, because their job is to manage files across the library. Jellyfin only ever needs to read media, so its mount is read-only. Even if Jellyfin were compromised or misbehaved, it couldn't modify, delete or encrypt the library.

Where a container needs access to hardware, I pass through only the specific device it requires. Jellyfin is given the integrated GPU's render device (`/dev/dri/renderD128`), with group permissions that match the container's user mapping, which is enough for hardware transcoding. The containers that run VPN clients are given only the `/dev/net/tun` device. This keeps each container's access as narrow as possible without resorting to privileged mode.

### 3.5 Resource Allocation

The CPU and memory figures in the inventory are limits rather than reservations. Together they add up to more than the host physically has, which is normal for containers, because services rarely peak at the same time. Each container also has a small swap allowance. All the active containers start automatically at boot, and the services that depend on others start up in a set order.

Container system disks are thin-provisioned on the NVMe SSD, ranging from 8 GB for most containers to 24 GB for the larger applications. Bulk data such as media and personal files lives on the storage pool instead, which keeps the system disks small.

### 3.6 Custom Status Dashboard

<!-- TODO: describe the custom dashboard shown on the rack touchscreen: what it displays, how it gets its data and what it's built with -->

The 1U touchscreen in the rack displays a status dashboard that I wrote myself, which runs on the Proxmox host.

<!-- IMAGE: uncomment once the photo is added
![Custom status dashboard on the rack touchscreen](images/touchscreen-dashboard.jpg)
-->

---

## 4. Network Architecture

The homelab is connected to my student accommodation's shared network, which I don't manage. I have no access to the router and no control over how the network is segmented, and the same network is used by other residents. The connection also sits behind carrier-grade NAT (CGNAT), so there's no public IPv4 address to forward ports to, even in principle. Because of this, the network design is built almost entirely inside the Proxmox host, where I do have full control.

### 4.1 Physical Connectivity

My room came with a wall-mounted access point, connected by a short Ethernet cable and powered over that same link. There was no spare network port, so to get wired connectivity I unplugged that cable from the access point and joined it to a second cable with an inline coupler, which runs into the TP-Link LS108GP switch in the rack. A cable from one of the switch's PoE+ ports then goes back to the access point, which keeps it powered and working as before. The switch now distributes the accommodation's connection to the server and any other wired devices, while the access point carries on providing Wi-Fi.

I used an unmanaged switch out of necessity rather than preference. The accommodation network automatically blocks managed switches, which rules out VLANs and any other segmentation at the switch level. This is one of the main reasons segmentation in the homelab happens in software on the host instead.

<!-- IMAGE: uncomment once the photo is added
![Network cabling showing the coupler, switch and patch panel](images/network-cabling.jpg)
-->

### 4.2 Topology

```mermaid
flowchart LR
    INET(("Internet"))
    subgraph ACC["Accommodation network (shared, provider-managed, behind CGNAT)"]
        WALL["Room Ethernet feed"]
        AP["Accommodation access point"]
    end
    subgraph RACK["Homelab rack"]
        SW["TP-Link LS108GP<br/>unmanaged PoE+ switch"]
        subgraph HOST["Proxmox host"]
            VMBR0["vmbr0<br/>bridged to nic0"]
            NAT{{"NAT and IP forwarding"}}
            VMBR1["vmbr1: 10.50.0.1/24<br/>internal only"]
            TS["tailscale0<br/>subnet router"]
        end
        CT["Containers<br/>10.50.0.0/24"]
    end
    CLIENTS["My devices<br/>(desktop, phone, streaming PC)"]
    MULLVAD(("Mullvad VPN"))

    INET --- WALL -->|"via inline coupler"| SW
    SW -->|"PoE+ power and data"| AP
    SW --- VMBR0
    VMBR0 --- NAT --- VMBR1 --- CT
    CLIENTS -.->|"Tailscale (WireGuard)"| TS
    TS --- VMBR1
    CT -.->|"download traffic"| MULLVAD
```

### 4.3 Bridges and Addressing

| Interface | Configuration | Role |
|---|---|---|
| `nic0` | Intel I219-LM, 1 GbE | The single physical uplink |
| `vmbr0` | Bridged to `nic0`, static address on the accommodation network | Host connectivity and the route out to the internet |
| `vmbr1` | `10.50.0.1/24`, no physical ports | Internal network for every container |
| `tailscale0` | Tailscale, advertising `10.50.0.0/24` | Remote access to the host and containers |

The host has two Linux bridges. `vmbr0` is bridged to the physical network port and gives the host itself an address on the accommodation network. `vmbr1` has no physical port at all. It exists only inside the host, and every container is attached to it with a static address in `10.50.0.0/24`, using the host (`10.50.0.1`) as its gateway. None of the containers is connected directly to the accommodation network.

IP forwarding is enabled on the host, which allows it to route packets between its interfaces, and it does two jobs here. It lets containers reach the internet, with the host masquerading their traffic from `10.50.0.0/24` as it leaves through `vmbr0`. It also lets traffic arriving over Tailscale be passed on to the containers on `vmbr1`. To the accommodation network, the whole homelab appears as a single device. Other devices there have no address or route for the containers, so in normal use the services can only be reached through Tailscale. NAT isn't a security control in its own right, though: it hides the internal network rather than actively blocking access to it, which is why host-level filtering also matters. The result is a private network that I fully control, with its own addressing, layered on top of a network that I don't.

### 4.4 Remote Access

With no router access and CGNAT upstream, port forwarding simply isn't possible, and I wouldn't want to expose these services directly to the internet anyway. All remote access therefore goes through Tailscale, a mesh VPN built on WireGuard. The Proxmox host is configured as a Tailscale subnet router advertising `10.50.0.0/24`, so any of my devices signed in to my tailnet can reach a container by its internal address from anywhere, as if it were on the same network. Traffic is encrypted between the device and the host. Tailscale establishes its connections outbound and handles NAT traversal itself, falling back to its relay servers when a direct path isn't possible, which is what lets it work from behind CGNAT without any inbound ports. Access to the tailnet is tied to my GitHub account, which is protected by multi-factor authentication.

A few containers also run Tailscale themselves, which gives them their own identity on the tailnet. The `excalidraw` container uses this to publish Excalidash with Tailscale Serve. The application listens only on the container's loopback interface, and Tailscale makes it available to my tailnet over HTTPS with a valid certificate, so nothing else on the network can reach the application directly.

CGNAT caused problems when I wanted to host a game server for friends, because there was no way to accept inbound connections directly. My workaround was a WireGuard tunnel to an external VPS, which had a public address and passed traffic through the tunnel to the server. That game server has since been retired, and the tunnel is no longer in use and is due to be removed.

### 4.5 VPN Routing for Downloads

Traffic from the two download services leaves through Mullvad VPN rather than directly through the accommodation's connection. The qBittorrent container runs the Mullvad client itself, while the slskd container sends its traffic through a Mullvad exit node via Tailscale. Either way, this traffic doesn't appear to come from the accommodation's internet connection, and because the VPN runs inside the container, it affects only that service rather than the whole host.

### 4.6 DNS

The Proxmox host currently uses the accommodation network's DNS resolver. There's no internal DNS server, so I reach services by their internal IP addresses or their Tailscale names.

I'm exploring other DNS options, but none of them is in place yet. Relying on the accommodation's resolver means the network operator can see every domain the homelab looks up, and I have no control over how it filters or answers queries. Running my own resolver in a container would let me forward queries upstream over encrypted DNS (DNS over HTTPS or DNS over TLS), so that they can't be read on the local network. It would also let me block known malicious and tracking domains, and give services proper internal names in place of IP addresses. A local cache would make repeated lookups faster, although whether it improves speed overall would depend on the upstream provider, which is something I'd need to measure rather than assume.

The network restrictions don't stand in the way of this. I can't change the DNS server that the accommodation network hands out, but I don't need to. The containers already use addresses I assign on `vmbr1`, so they could point at an internal resolver directly, and my own devices could use it through Tailscale's DNS settings, which push a chosen resolver to every device on the tailnet wherever it's connected. The one thing I'd need to check is whether the accommodation network allows encrypted DNS out. DNS over TLS uses a dedicated port (853) that restrictive networks sometimes block, whereas DNS over HTTPS travels on the same port as ordinary web traffic and is much harder to block.

---

## 5. Security Architecture

The homelab has no public-facing services, but that doesn't make it a closed system. It sits on a shared network alongside other residents, runs a large number of community-maintained applications, and holds personal data. This section sets out what I'm protecting against, which controls are in place, and where the gaps are. I audited my own configuration while writing this documentation, and the weaknesses it turned up are recorded here alongside the strengths.

### 5.1 Threat Model

| Threat | Why it's relevant |
|---|---|
| Other devices on the shared accommodation network | I don't control the network or who is connected to it |
| A compromised self-hosted application | Many services, built from community images, several of which track `:latest` tags |
| Theft of credentials or takeover of an account | My Tailscale and administrator credentials give access to everything |
| Loss of data through drive failure, mistakes or ransomware | The storage pool has no redundancy and holds irreplaceable personal files |
| Physical access or theft | The server is in a shared building |

### 5.2 Implemented Controls

The most significant control is that nothing is exposed to the internet. CGNAT would make port forwarding impossible anyway, but I wouldn't choose it even if it were available. Every service is reached through Tailscale, and joining my tailnet requires signing in with my GitHub account, which is protected by multi-factor authentication. The containers sit on an internal network behind NAT rather than on the accommodation network, and the Samba file share listens only on its internal address.

Inside the host, the containers are kept apart and given as little access as they need. Every container is unprivileged, so root inside a container doesn't correspond to root on the host. Storage is bind-mounted per service rather than shared wholesale, Jellyfin's media mount is read-only, and hardware access is limited to the specific device a container needs. The Homarr dashboard reads data from Proxmox through a dedicated user and a privilege-separated API token, both restricted to the read-only `PVEAuditor` role. A compromised dashboard could see the state of the hypervisor but couldn't change anything.

Excalidash is published using the pattern I'd like to extend to everything else: the application listens only on its container's loopback interface, and Tailscale Serve makes it available on the tailnet over HTTPS with a valid certificate. Download traffic is routed through Mullvad VPN, and every self-hosted service has its own login. The host's systemd journal is persistent, so logs survive a reboot.

### 5.3 Control Status

| Area | Control | Status |
|---|---|---|
| Exposure | No services exposed to the internet; all access via Tailscale | Implemented |
| Segmentation | Containers on an internal NAT network, not on the shared network | Implemented |
| Isolation | All containers unprivileged | Implemented |
| Least privilege | Per-service bind mounts; Jellyfin media mounted read-only | Implemented |
| Least privilege | Read-only Proxmox user and API token for the dashboard | Implemented |
| Least privilege | Device passthrough instead of privileged containers | Implemented |
| Authentication | Tailscale identity through GitHub with MFA; individual logins per service | Implemented |
| Secure publishing | Excalidash on loopback only, served over HTTPS with Tailscale Serve | Implemented |
| Privacy | Download traffic routed through Mullvad | Implemented |
| Logging | Persistent systemd journal on the host | Implemented |
| Monitoring | Uptime Kuma service checks; `smartd` disk monitoring | Partial (no alerts are sent) |
| Patch management | Manual updates of the host, containers and Docker images | Partial (no automation) |
| Host firewall | `iptables` forwarding rules for the internal network | Partial (written but not enforced) |
| Tailnet access control | Tailscale access policy | Partial (default allow-all policy) |
| Authentication | Two-factor authentication for Proxmox `root` | Planned |
| SSH hardening | Key-only authentication, no root password login | Planned |
| Proxmox firewall | Datacentre and host firewall rules | Planned |
| Alerting | Notifications by email, Discord or text | Planned |
| Encryption at rest | Disk encryption | Not implemented |

### 5.4 Findings From My Own Review

The most instructive finding was a firewall configuration that looked right but wasn't doing its job. The host's `FORWARD` chain has rules that allow containers to make outbound connections and accept traffic from the accommodation network into the internal network only when it belongs to an existing connection. However, the chain's default policy is `ACCEPT`, so any packet that doesn't match a rule is let through anyway, and the rule meant to block new inbound connections therefore blocks nothing. Containers are hidden from the accommodation network by NAT, but a device there that deliberately added a route through my server could still reach them. The rules show the right intent, but without a default `DROP` policy they aren't enforced.

A related issue is that the host's own management services all listen on every interface: SSH on port 22, the Proxmox web interface on 8006, SPICE on 3128 and rpcbind on 111. The Proxmox firewall is also disabled. I tested whether the web interface could be reached from another device on the accommodation network with Tailscale switched off, and it couldn't, which suggests the network isolates clients from one another. That's a genuine mitigation, but it belongs to the accommodation provider. I can't see how it's configured, I can't change it, and it could change without notice. The host should enforce its own policy and make management reachable only over Tailscale, rather than relying on a control owned by someone else.

Remote administration is also weaker than the rest of the design. SSH accepts password logins for root, X11 forwarding is enabled, and the Proxmox `root` account has no second factor. Tailscale limits who can reach these services, but the credentials themselves are the weakest layer.

Two smaller findings concern access that was broader than it needed to be. The WireGuard tunnel I used for the game server was allowed to reach the entire internal network rather than the single container it served, and it stayed configured after the game server was retired. The lesson is to scope access to one host and port, and to remove it when the service it supported goes away. Within the tailnet, meanwhile, the default policy means every device, including a streaming box, can reach every service and the Proxmox management interface.

Finally, every container runs its own SSH server, even though I administer containers from the host with `pct enter`. Several Docker images also follow `:latest` or nightly tags, which makes it harder to know exactly what is running and when it changed.

### 5.5 Encryption at Rest

The drives aren't encrypted. Encrypting the system drive would mean entering a passphrase at every boot, or setting up TPM-based or network-based unlocking, which conflicts with running the server unattended. Encrypting the personal data on the storage pool is the more worthwhile and more practical option, because that's the data that matters if the hardware is stolen.

---

## 6. Backup and Recovery

The backup arrangements are the least developed part of the homelab. Some important data is protected, but the containers themselves aren't backed up at all. This section records the current position accurately so that future improvements can be measured against it.

### 6.1 Current State

| Data | Protection | Status |
|---|---|---|
| Important documents and photos | Manual copy on a separate, offline USB device, updated roughly every two weeks | In place (manual) |
| Excalidash database | Automatic nightly SQLite backups at 04:00, written to the other physical drive | In place |
| Custom status dashboard | Backed up, with restores tested | In place |
| Container configuration and system disks | None; no Proxmox backup jobs are configured | Not in place |
| Media library (around 1.1 TiB) | None; treated as replaceable | Accepted risk |
| Storage pool | No redundancy; a failed drive loses the files stored on it | Accepted risk, reduced by the offline copy |

The data I'd actually miss, my documents and photos, has a copy on a USB device that's kept separate from the server. Because the device isn't permanently connected, ransomware or an accidental deletion on the server can't reach it. I update it roughly every two weeks, so at worst it's about a fortnight behind the server.

Excalidash is a small example of a principle I want to apply more widely. Its data lives on one drive and its nightly backups on the other, so a single drive failure can't take out both. I've also restored the status dashboard from backup, which is the only restore I've tested so far. A backup that has never been restored can't really be relied upon, so making restore tests routine is part of the plan.

The biggest gap is that no container is backed up. If the NVMe drive failed, or an update broke a container, I'd have to rebuild and reconfigure each service by hand. Scheduled `vzdump` backups to a separate disk would fix this, and they're the first priority for improvement.

### 6.2 Drive Health

`smartd` monitors the drives continuously. Their SMART data in December 2026 was:

| Drive | Health | Power-on hours | Reallocated / pending sectors |
|---|---|---|---|
| WD Red Plus 6 TB (1) | Passed | 13,850 | 0 / 0 |
| WD Red Plus 6 TB (2) | Passed | 15,050 | 0 / 0 |
| Samsung PM961 256 GB NVMe | Passed | 1,879 (6% wear) | 0 media errors |

Both hard drives are healthy, with no reallocated or pending sectors. Each has run for more than a year and a half of powered-on time, though, which is another reason not to rely on the pool alone. At the moment `smartd` has nowhere to send alerts, so a developing fault would only be noticed if I checked manually.

### 6.3 Power and Physical Resilience

The rack has surge protection but no UPS. A power cut would stop the server mid-write, which risks corrupting the ext4 filesystems or the LVM-thin pool. The hard drives also depend on their external 12 V supply, which is a single point of failure for the whole storage pool. Finally, at the time of writing, the LVM-thin pool holding the container disks is about 86% full, and the disks allocated from it add up to more than its physical size. If it filled completely, writes would fail across every container at once, so its usage needs watching.

---

## 7. Skills Demonstrated

| Area | Evidence in this project |
|---|---|
| Linux system administration | Debian host and ten Debian containers; systemd services and mount units, `fstab`, mergerfs and SMART monitoring |
| Virtualisation | Proxmox VE, unprivileged LXC containers, LVM-thin storage and resource allocation |
| Hardware integration | HBA on a PCIe riser, SAS breakout cabling, external drive power and cooling in a small-form-factor chassis |
| Networking | Linux bridges, NAT and IP forwarding, `iptables`, subnet routing and working around CGNAT |
| Secure remote access | No public exposure, Tailscale with MFA-backed identity, and Tailscale Serve with HTTPS |
| Isolation and least privilege | Unprivileged containers, scoped and read-only bind mounts, device passthrough and a read-only API token |
| Containerisation | Multi-container Docker applications, including Nextcloud with PostgreSQL and Redis |
| Security assessment | A self-audit of firewall policy, exposed services, SSH configuration and access scope, with prioritised remediation |
| Backup and resilience | Cross-drive backups, an offline copy of irreplaceable data, a tested restore and drive health monitoring |
| Technical documentation | This README, written from and checked against the live configuration |

---

## 8. Lessons Learned

Auditing the homelab for this documentation taught me as much as building it. The clearest lesson came from the firewall: a set of rules can express exactly the right intent and still enforce nothing, if the default policy behind them is wrong. I now check what a configuration actually does rather than what it appears to do, and I treat testing a control as part of implementing it.

The second lesson is about access that outlives its purpose. The WireGuard tunnel for the game server was reasonable when I set it up, but it had more access than it needed, and it stayed in place after the service it supported was gone. Scoping access tightly from the start, and removing it as part of retiring a service, would have avoided both problems.

Working within constraints has also shaped how I think about design. CGNAT, an unmanaged switch and a network I don't control ruled out the usual homelab approaches of port forwarding and VLANs. Building the segmentation and remote access in software on the host turned out to be a more contained design than port forwarding would have been. It also made clear to me the difference between a mitigation I own and one I'm relying on someone else to provide.

---

## 9. Future Improvements

Nothing in this section is implemented yet. The improvements fall into three groups: hardening what already exists, adding new services, and broader security, privacy and resilience work. The order matters. I want backups, stronger authentication and an enforced firewall policy in place before adding any service that holds sensitive data. A password manager without tested backups, for example, would create more risk than it removes.

### 9.1 Hardening the Existing Environment

These are ordered by how much risk each one removes relative to the effort involved.

| Priority | Improvement | Benefit |
|---|---|---|
| 1 | Scheduled Proxmox `vzdump` backups of every container to a separate disk, and later to an external drive, with a test restore | Containers could be recovered after a failure, a bad update or ransomware, instead of being rebuilt by hand |
| 2 | SSH hardening: key-based authentication, `PermitRootLogin prohibit-password` and X11 forwarding disabled | Removes password guessing as a way into the host |
| 3 | Two-factor authentication on Proxmox, plus a personal administrator account, with `root@pam` kept for emergencies | A stolen password alone would no longer give control of the hypervisor |
| 4 | An enforced firewall policy: `FORWARD` set to `DROP`, and the Proxmox firewall enabled to allow the web interface and SSH only over Tailscale | The host would enforce its own boundaries instead of relying on the accommodation network's client isolation |
| 5 | Removing the retired WireGuard tunnel, its forwarding rule and the two retired containers | Removes unused access and frees around 48 GB of thin-pool space |
| 6 | A Tailscale access policy, for example letting the streaming box reach only Jellyfin and restricting management access to my desktop | Applies least privilege inside the tailnet |
| 7 | Alerts from Proxmox, Uptime Kuma and `smartd`, sent by email or Discord | Outages and failing drives would be noticed when they happen, not when I next check |
| 8 | Automatic security updates with `unattended-upgrades`, and pinned or tracked Docker image versions | Shortens the gap between a fix being released and being applied, and makes it clear what's running |
| 9 | Removing SSH servers from containers, disabling `rpcbind`, and running the custom dashboard as a non-root user | Fewer listening services and less privilege |
| 10 | A UPS with automatic, graceful shutdown | Protects the filesystems and thin pool during power cuts |

### 9.2 Planned Services

| Service | Purpose | Design and security considerations |
|---|---|---|
| Nginx Proxy Manager | A single reverse proxy for every web service, with valid HTTPS certificates | Gives one consistent entry point in place of the current mix of plain HTTP ports and per-service Tailscale Serve. Certificates would be issued for a domain I own through a DNS challenge, so nothing needs to be exposed publicly. Only the proxy would be reachable from the tailnet, with backend ports closed off by firewall rules. |
| Authentik | Identity provider for single sign-on and MFA across services | Enforces MFA once rather than per application, and lets me revoke access in one place. Through forward authentication, it can also protect applications with weak or no built-in login. It becomes a high-value target and a single point of failure, so it needs its own backups, an emergency access route and enough memory. |
| Vaultwarden | Self-hosted password manager compatible with Bitwarden | The most sensitive service planned, so it comes last, once backups, HTTPS and stronger authentication are in place. It would be reachable only over Tailscale, with open registration disabled, the admin panel disabled or protected by a hashed token, and its data included in encrypted, tested backups. Vault contents are encrypted on the client, so the main risk is losing the data rather than exposing it. |
| Paperless-ngx | Scanning, OCR and a searchable archive for personal documents | Would hold identity, financial and university documents, which makes it a strong case for encryption at rest and for inclusion in the offline copy. Tailnet-only, with its own storage folder bind-mounted. |
| Linkwarden | Bookmark manager that saves archived copies of web pages | Lower sensitivity, but it fetches arbitrary web content, so it would have no storage access beyond its own folder. |

The intended end state puts every web service behind the reverse proxy and single sign-on, all reached over Tailscale and all covered by scheduled backups.

```mermaid
flowchart LR
    CLIENTS["My devices"] -->|"Tailscale (MFA via identity provider)"| NPM["Nginx Proxy Manager<br/>HTTPS for internal domain names"]
    DNS["Internal DNS resolver<br/>(pushed via Tailscale)"] -.->|"name resolution"| CLIENTS
    NPM -->|"forward authentication"| AUTH["Authentik<br/>SSO and MFA"]
    NPM --> APPS["Jellyfin, Nextcloud,<br/>Paperless-ngx, Linkwarden and others"]
    NPM --> VW["Vaultwarden"]
    BK["Scheduled backups<br/>and external drive"] -.->|"protects"| APPS
    BK -.->|"protects"| VW
    BK -.->|"protects"| AUTH
```

### 9.3 Security, Privacy and Resilience

| Improvement | Benefit |
|---|---|
| An internal DNS resolver with encrypted upstream queries and blocking of malicious and tracking domains, pushed to my devices through Tailscale | Lookups can't be read on the accommodation network, and services get proper names, which the reverse proxy and certificates rely on |
| Verifying the VPN kill switch for qBittorrent and slskd, by binding each to its VPN interface and testing for IP and DNS leaks | A VPN only protects privacy if traffic can't fall back to the normal connection when the tunnel drops; testing turns an assumption into a verified control |
| Tailscale device approval, key expiry and Tailnet Lock | A stolen or unexpected device couldn't join the tailnet, even with a valid login |
| Scanning container images with Trivy, and update notifications with Diun | Shows which images carry known vulnerabilities and when updates are available, without updating blindly |
| A hardening baseline with Lynis, repeated after each change | Gives a measurable record of improvement over time |
| Centralised logging and a SIEM such as Wazuh, once memory allows | Brings host, container and authentication logs into one place with alerting, and gives hands-on experience of the tooling used in security operations |
| Proxmox Backup Server, ideally on separate hardware | Deduplicated, encrypted and verifiable backups with restore testing built in |
| An encrypted off-site copy of irreplaceable data, for example with `restic` to cloud storage | Protects against theft, fire or loss of the building, which the local USB copy can't, and the provider couldn't read the data |
| Encrypting the personal data on the storage pool | Protects the most sensitive files if the hardware is stolen |
| An isolated security lab network: a separate internal bridge with no route to the services or the internet | Somewhere to run deliberately vulnerable machines and practise attack and defence techniques without risking personal data |
| Upgrading memory to the board's 32 GB maximum | Removes the current memory pressure and makes room for the lab network, Authentik and a SIEM |
| A dedicated network card, using the Intel I350 or the M.2 2.5 GbE adapter I already own | Would allow physically separate networks, though it would mean finding room alongside the HBA or changing hardware |
| Keeping sanitised configuration files in this repository, such as network, container and Compose definitions with secrets removed | Makes the setup reproducible and records changes over time through version control |
| A written recovery runbook for the host and each service | Makes recovery a procedure I can follow under pressure rather than something to work out at the time |

---

## 10. How This Documentation Was Produced

Every hardware, software and configuration detail in this README was taken from read-only commands run on the live host in December 2026, rather than from memory or assumptions. Representative examples include:

```bash
# Hardware
lscpu; free -h; lspci; lsblk -d -o NAME,SIZE,ROTA,TRAN,MODEL

# Proxmox configuration
pveversion; pvesm status; lvs; pveum user list; pveum acl list

# Networking
cat /etc/network/interfaces; ip -br link; iptables -S FORWARD; iptables -t nat -S; ss -tlnp

# Containers
pct list; pct exec <id> -- docker ps

# Security and resilience
sshd -T; pve-firewall status; smartctl -H /dev/sda; cat /etc/pve/jobs.cfg
```

Sensitive values, including public IP addresses, keys, email addresses, serial numbers and MAC addresses, were redacted during review and aren't included here. Where something is planned rather than implemented, it is labelled as such.
