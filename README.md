# Proxmox Homelab

A self-built virtualisation and infrastructure project focused on
cybersecurity, networking, Linux administration and system management.

## Project Overview

This repository documents a homelab that I designed, built and maintain myself. It's a single Proxmox VE server housed in a 10-inch mini rack, which I've been developing since summer 2026 alongside the third year of my cybersecurity degree.

The homelab serves two purposes. In practical terms, it brings the services I use day to day, including media, file storage and personal cloud services, onto one machine that I fully control. As a learning environment, it gives me somewhere to put what I study into practice: administering Linux systems, building virtual networks, controlling what can reach each service, and finding where my own configuration falls short.

Two constraints have shaped the design more than anything else. The server is built around a small-form-factor PC, chosen so that it fits neatly into a compact rack in a cupboard, which limits both expansion and memory. It also runs on my student accommodation's shared network, which I don't manage: I have no access to the router and no ability to forward ports. A large part of the project has been working within those limits, in particular keeping every service reachable for me without exposing any of them to the internet.

### Objectives

- Run a reliable, always-on virtualisation platform on compact, modest hardware.
- Keep services separated from one another, so that a problem in one is contained rather than affecting the rest.
- Provide remote access to my services without making any of them publicly accessible.
- Apply the principle of least privilege to accounts, services and access to storage.
- Document the environment accurately, including its known weaknesses and the improvements I have planned.

### About This Documentation

This README is being written section by section as the project develops. Everything it describes is based on the live configuration of the server rather than on memory or intentions. Where something is planned but not yet in place, it is labelled as such.

## Infrastructure

The homelab runs on a single physical server, a Lenovo ThinkCentre M920q Tiny, which I've extended with a SAS host bus adapter (HBA) and external storage. It's installed in a 10-inch rack alongside the switch and cabling that connect it to the network.

<!-- ![Homelab Rack - Front View](images/homelab-front.jpg) -->

### Host Hardware

| Component | Specification |
|---|---|
| **System** | Lenovo ThinkCentre M920q Tiny |
| **CPU** | Intel Core i5-8500T, 6 cores / 6 threads, 35 W TDP, Intel VT-x |
| **Integrated graphics** | Intel UHD Graphics 630 (Quick Sync) |
| **Memory** | 16 GB DDR4 (2 × 8 GB), non-ECC; the board supports up to 32 GB |
| **System storage** | Samsung PM961 256 GB NVMe SSD |
| **Storage controller** | Broadcom/LSI SAS2308 HBA (SAS-2, 6 Gb/s), fitted with a PCIe x16 riser |
| **Bulk storage** | 2 × WD Red Plus 6 TB (WD60EFRX, CMR) |
| **Network interface** | Intel I219-LM onboard Gigabit Ethernet (single port) |

I chose the M920q mainly for its size and appearance, because it fits neatly into a 10-inch rack in a cupboard. It still gives me a 6-core CPU with hardware virtualisation support and an integrated GPU capable of hardware video transcoding. The trade-off is very limited expansion: the chassis has one PCIe slot, no 3.5-inch drive bays and no SATA power connectors.

### Rack and Supporting Hardware

| Item | Purpose |
|---|---|
| DeskPi RackMate T1 (10-inch, 8U) | Compact rack that fits the available cupboard space |
| TP-Link LS108GP | 8-port Gigabit PoE+ switch (unmanaged), on a 10-inch mounting frame |
| GeeekPi 12-port Cat6 1U patch panel, with short Cat6/Cat6A patch leads | Neat, traceable cabling |
| GeeekPi 6.91-inch 1U touchscreen | Displays a custom status dashboard for the host |
| ARCTIC 40 mm and 80 mm fans, with PWM hubs and controllers | Active cooling for the drives and HBA |


### Adding Bulk Storage to a Tiny PC

The M920q was never designed to hold 3.5-inch drives, so adding bulk storage was the main hardware challenge of the build. I solved it in stages:

1. **Temporary solution.** At first I ran a drive in a USB 3.0 enclosure. This worked, but USB-to-SATA bridges are a common cause of disconnections in always-on storage.
2. **HBA via a riser.** I fitted a PCIe riser designed for the M920q and installed an LSI SAS2308 HBA in the single expansion slot. The HBA presents each drive directly to the operating system, including full SMART health data.
3. **Data cabling.** An SFF-8087 to 4 × SATA breakout cable connects the HBA to the drives.
4. **Power.** The chassis has no SATA power, so the drives run from a separate 12 V supply through a DC-to-SATA splitter with a step-down regulator that provides the 5 V rail.
5. **Mounting and cooling.** A 3D-printed mount holds the drives. HBAs are designed for the strong airflow of a server chassis, so I added fans to keep the controller and drives cool inside the rack.

<!-- ![HBA and Riser](images/homelab-internal.jpg) -->
<!-- ![Drive Mount and Cabling](images/drive-mount.jpg) -->

### Virtualisation Platform

| Item | Value |
|---|---|
| Hypervisor | Proxmox VE 9.3.1 |
| Kernel | 7.0.14-31-pve |
| Base operating system | Debian 13 (trixie) |
| Topology | Single standalone node (not clustered) |
| Hostname | `aquamarine` |

Proxmox VE runs directly on the hardware as a type 1 hypervisor. It supports both full virtual machines (KVM) and lightweight Linux containers (LXC), managed through a single web interface and command-line tools. A single node suits the hardware and the scale of the lab. Clustering would need additional machines and it isn't required for what the lab does.

### Storage Layout

| Storage | Type | Backing device | Used for | Capacity |
|---|---|---|---|---|
| `local` | Directory | NVMe (`/var/lib/vz`) | ISO images and container templates | ~68 GiB |
| `local-lvm` | LVM-thin | NVMe | Virtual machine and container disks | ~141 GiB |
| `/mnt/storage` | mergerfs pool | 2 × 6 TB HDDs (ext4) | Media, personal files and application data | ~11 TiB |

**Fast storage for system disks.** The operating system and every guest's system disk sit on the NVMe SSD. LVM-thin provisioning allocates space only as it's written, so disks can be sized generously without reserving the full amount up front. The catch is that the space has to be monitored. If the total allocated exceeds what the pool can actually hold, a full pool can halt writes for every guest at once.

**Pooled bulk storage with mergerfs.** Each 6 TB drive has its own independent ext4 filesystem (`/mnt/nas1` and `/mnt/nas2`), and mergerfs combines them into a single mount point at `/mnt/storage`. New files go to whichever drive has the most free space. I chose this over RAID or ZFS because:

- if one drive fails, only the files on that drive are lost, not the whole pool, unlike striped RAID 0
- it's lightweight, which matters on a host with 16 GB of non-ECC memory
- drives of different sizes can be added one at a time

The trade-off is that the pool has **no redundancy**: a failed drive means the files on it are gone. The drives are mounted by UUID with the `nofail` option, so a missing drive doesn't stop the host from booting and the pool is assembled by a systemd mount unit.

### Resource Constraints

The main limits of the current hardware are:

- **Memory:** 16 GB is the tightest resource and the host has been seen using swap during normal operation. Upgrading to the board's 32 GB maximum is the most effective improvement available.
- **Expansion:** the single PCIe slot is taken by the HBA, so adding network cards (I have a dual-port Intel I350 and an M.2 2.5 GbE adapter for this) would mean giving up something else or changing hardware.
- **Network throughput:** all traffic goes through one Gigabit port.
- **Power:** there's surge protection but no UPS and the drives depend on their external 12 V supply.

## Virtual Machines and Containers

The server currently runs ten LXC containers. Each workload has a container of its own, so services can be started, stopped, resourced and rebuilt independently, and a problem in one doesn't directly affect the others.

### Guest Inventory

| ID | Name | Type | vCPU / RAM | Purpose | Storage pool access |
|---|---|---|---|---|---|
| 102 | nas | LXC | 2 / 1 GiB | Samba file sharing | Whole pool |
| 103 | monitoring | LXC | 1 / 768 MiB | Uptime Kuma service monitoring | None |
| 104 | navidrome | LXC | 2 / 1 GiB | Navidrome music streaming | Music folder only |
| 105 | downloader | LXC | 2 / 1 GiB | qBittorrent, running behind the Mullvad VPN client | Media folder and whole pool |
| 106 | jellyfin | LXC | 3 / 2 GiB | Jellyfin media server with hardware transcoding | Media folder, **read-only** |
| 107 | media-arr | LXC (Docker) | 2 / 3 GiB | Radarr, Sonarr, Lidarr, Prowlarr, Seerr and Byparr | Whole pool |
| 108 | homarr | LXC (Docker) | 1 / 1 GiB | Homarr service dashboard | None |
| 109 | nextcloud | LXC (Docker) | 2 / 2 GiB | Nextcloud with PostgreSQL 17 and Redis | Personal folder only |
| 110 | slskd | LXC | 2 / 1 GiB | slskd (Soulseek client) | Its own download folder only |
| 111 | excalidraw | LXC (Docker) | 2 / 1.5 GiB | Excalidash collaborative whiteboard | Its own data and backup folders only |

All ten containers run Debian 13. Two older containers, a Minecraft server and a modpack host (IDs 100 and 101), have been retired and shut down temporarily due to out of use.

<!-- ![Proxmox List](images/proxmox-list.png) -->

### Why LXC Containers?

The services are Linux applications that don't need a kernel of their own, so I run them in **LXC containers** rather than full virtual machines. A container shares the host's kernel, which means it starts in seconds and uses very little memory beyond the application itself. That matters on a host with 16 GB of RAM. A virtual machine remains the better choice for workloads that need their own kernel, a different operating system, or stronger separation from the host.

### Docker Inside Containers

Four containers (media-arr, homarr, nextcloud and excalidraw) run their applications with Docker, because those projects are distributed and maintained primarily as Docker images. Running Docker inside an LXC container needs the `nesting` and `keyctl` features enabled for that container only. This keeps each Docker stack inside its own container rather than sharing a single Docker host, so the Nextcloud stack and the media stack, for example, stay separate.

The remaining services (Samba, Uptime Kuma, Navidrome, qBittorrent, Jellyfin and slskd) are installed natively as systemd services inside their containers.

### Isolation and Access Decisions

Every container on the host is unprivileged. In an unprivileged container, the root user inside is mapped to an ordinary, unprivileged user ID on the host, so a process that managed to escape its container still wouldn't have root privileges on the host itself. Some services, such as hardware transcoding and VPN clients, would have been easier to set up in privileged containers, but I chose to keep them all unprivileged and work around the restrictions instead.

The same thinking applies to storage. Rather than giving every container access to the whole storage pool, I bind-mount only the folder each service actually needs. Navidrome can see only the music folder, Nextcloud only the personal folder, and slskd only its own download folder. The only services with access to the whole pool are Samba, the downloader and the media management stack, because their job is to manage files across the library. Jellyfin only ever needs to read media, so its mount is read-only. Even if Jellyfin were compromised or misbehaved, it couldn't modify, delete or encrypt the library.

Where a container needs access to hardware, I pass through only the specific device it requires. Jellyfin is given the integrated GPU's render device (`/dev/dri/renderD128`), with group permissions that match the container's user mapping, which is enough for hardware transcoding. The containers that run VPN clients are given only the `/dev/net/tun` device. This keeps each container's access as narrow as possible without resorting to privileged mode.

### Resource Allocation

The CPU and memory figures above are limits rather than reservations. Together they add up to more than the host physically has, which is normal for containers, because services rarely peak at the same time. Each container has a small swap allowance. All the active containers start automatically at boot, and the services that depend on others start up in a set order.

Container system disks are thin-provisioned on the NVMe SSD, with sizes ranging from 8 GB for most containers to 24 GB for the larger applications. Bulk data such as media and personal files lives on the storage pool instead, which keeps the system disks small.

## Network Architecture

The homelab is connected to my student accommodation's shared network, which I don't manage. I have no access to the router and no control over how the network is segmented, and the same network is used by other residents. The connection also sits behind carrier-grade NAT (CGNAT), so there's no public IPv4 address to forward ports to, even in principle. Because of this, the network design is built almost entirely inside the Proxmox host, where I do have full control.

### Physical Connectivity

My room came with a wall-mounted access point, connected by a short Ethernet cable and powered over that same link. There was no spare network port, so to get wired connectivity I unplugged that cable from the access point and joined it to a second cable with an inline coupler, which runs into the TP-Link LS108GP switch in the rack. A cable from one of the switch's PoE+ ports then goes back to the access point, which keeps it powered and working as before. The switch now distributes the accommodation's connection to the server and any other wired devices, while the access point carries on providing Wi-Fi.

I used an unmanaged switch out of necessity rather than preference. The accommodation network automatically blocks managed switches, which rules out VLANs and any other segmentation at the switch level. This is one of the main reasons segmentation in the homelab happens in software on the host instead.

<!-- ![Rack Network Cabling](images/network-cabling.jpg) -->

### Topology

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


### Bridges and Addressing

| Interface | Configuration | Role |
|---|---|---|
| `nic0` | Intel I219-LM, 1 GbE | The single physical uplink |
| `vmbr0` | Bridged to `nic0`, static address on the accommodation network | Host connectivity and the route out to the internet |
| `vmbr1` | `10.50.0.1/24`, no physical ports | Internal network for every container |
| `tailscale0` | Tailscale, advertising `10.50.0.0/24` | Remote access to the host and containers |

The host has two Linux bridges. `vmbr0` is bridged to the physical network port and gives the host itself an address on the accommodation network. `vmbr1` has no physical port at all. It exists only inside the host, and every container is attached to it with a static address in `10.50.0.0/24` and the host (`10.50.0.1`) as its gateway. None of the containers are connected directly to the accommodation network.

IP forwarding is enabled on the host, which allows it to route packets between its interfaces. It does two jobs here. It lets containers reach the internet, with the host masquerading their traffic from `10.50.0.0/24` as it leaves through `vmbr0`. It also lets traffic arriving over Tailscale be passed on to the containers on `vmbr1`. To the accommodation network, the whole homelab appears as a single device. Other devices there have no address or route for the containers, so in normal use the services can only be reached through Tailscale. NAT isn't a security control in its own right, though. It hides the internal network rather than actively blocking access to it, which is why host-level filtering also matters. This gives me a private network that I fully control, with its own addressing, layered on top of a network that I don't.

### Remote Access

With no router access and CGNAT upstream, port forwarding simply isn't possible, and I wouldn't want to expose these services directly to the internet anyway. All remote access therefore goes through Tailscale, a mesh VPN built on WireGuard. The Proxmox host is configured as a Tailscale subnet router advertising `10.50.0.0/24`. Any of my devices signed in to my tailnet can reach a container by its internal address from anywhere, as if it were on the same network, and the traffic is encrypted between the device and the host. Tailscale establishes its connections outbound and handles NAT traversal itself, falling back to its relay servers when a direct path isn't possible. That's what makes it work from behind CGNAT without any inbound ports. Access to the tailnet itself is tied to my GitHub account, which is protected by multi-factor authentication.

A few containers also run Tailscale themselves, which gives them their own identity on the tailnet. Excalidraw uses this to publish its web interface with Tailscale Serve. The application listens only on the container's loopback interface, and Tailscale makes it available to my tailnet over HTTPS with a valid certificate. Nothing else on the network can reach the application directly.

CGNAT caused problems when I wanted to host a game server for friends, because there was no way to accept inbound connections directly. My workaround was a WireGuard tunnel to an external VPS, which had a public address and passed traffic through the tunnel to the server. That game server has since been retired. The tunnel is no longer in use and is due to be removed.

### VPN Routing for Downloads

Traffic from the two download services leaves through Mullvad VPN rather than directly through the accommodation's connection. The qBittorrent container runs the Mullvad client itself, while the slskd container sends its traffic through a Mullvad exit node via Tailscale. Both approaches mean this traffic doesn't appear to come from the accommodation's internet connection and running the VPN inside the container affects only that service rather than the whole host.

### DNS

The Proxmox host currently uses the accommodation network's DNS resolver. There's no internal DNS server, so I reach services by their internal IP addresses or their Tailscale names.

I'm exploring other DNS options, but none of them is in place yet. Relying on the accommodation's resolver means the network operator can see every domain the homelab looks up, and I have no control over how it filters or answers queries. Running my own resolver in a container would let me forward queries upstream over encrypted DNS (DNS over HTTPS or TLS), so that they can't be read on the local network. It would also let me block known malicious and tracking domains, and give services proper internal names in place of IP addresses. A local cache would make repeated lookups faster, although whether this improves speed overall would depend on the upstream provider and is something I'd need to measure rather than assume.

The network restrictions don't stand in the way of this. I can't change the DNS server that the accommodation network hands out, but I don't need to. The containers already use addresses I assign on `vmbr1`, so they could point at an internal resolver directly. My own devices could use it through Tailscale's DNS settings, which push a chosen resolver to every device on the tailnet wherever it's connected. The one thing I'd need to check is whether the accommodation network allows encrypted DNS to leave the network. DNS over TLS uses a dedicated port that restrictive networks sometimes block, whereas DNS over HTTPS travels on the same port as ordinary web traffic and is much harder to block.


## Security Architecture

To be documented.

## Backup and Recovery

To be documented.

## Future Improvements

To be documented.
