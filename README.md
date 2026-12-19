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

The homelab has no public-facing services, but that doesn't make it a closed system. It sits on a shared network alongside other residents, runs a large number of community-maintained applications, and holds personal data. This section sets out what I'm protecting against, which controls are in place, and where the gaps are. I audited my own configuration while writing this documentation, and the weaknesses it turned up are recorded here alongside the strengths.

### Threat Model

| Threat | Why it's relevant |
|---|---|
| Other devices on the shared accommodation network | I don't control the network or who is connected to it |
| A compromised self-hosted application | Many services, built from community images, several of which track `:latest` tags |
| Theft of credentials or takeover of an account | My Tailscale and administrator credentials give access to everything |
| Loss of data through drive failure, mistakes or ransomware | The storage pool has no redundancy and holds irreplaceable personal files |
| Physical access or theft | The server is in a shared building |

### Implemented Controls

The most significant control is that nothing is exposed to the internet. CGNAT would make port forwarding impossible anyway, but I wouldn't choose it even if it were available. Every service is reached through Tailscale, and joining my tailnet requires signing in with my GitHub account, which is protected by multi-factor authentication. The containers sit on an internal network behind NAT rather than on the accommodation network, and the Samba file share listens only on its internal address.

Inside the host, the containers are kept apart and given as little access as they need. Every container is unprivileged, so root inside a container doesn't correspond to root on the host. Storage is bind-mounted per service rather than shared wholesale, and Jellyfin's media mount is read-only. Hardware access is limited to the specific device a container needs. The Homarr dashboard reads data from Proxmox through a dedicated user and a privilege-separated API token, both restricted to the read-only `PVEAuditor` role. A compromised dashboard could see the state of the hypervisor but couldn't change anything.

Excalidraw is published using the pattern I'd like to extend to everything else. The application listens only on its container's loopback interface, and Tailscale Serve makes it available on the tailnet over HTTPS with a valid certificate. Download traffic is routed through Mullvad VPN, and every self-hosted service has its own login. The host's systemd journal is persistent, so logs survive a reboot.

### Control Status

| Area | Control | Status |
|---|---|---|
| Exposure | No services exposed to the internet; all access via Tailscale | Implemented |
| Segmentation | Containers on an internal NAT network, not on the shared network | Implemented |
| Isolation | All containers unprivileged | Implemented |
| Least privilege | Per-service bind mounts; Jellyfin media mounted read-only | Implemented |
| Least privilege | Read-only Proxmox user and API token for the dashboard | Implemented |
| Least privilege | Device passthrough instead of privileged containers | Implemented |
| Authentication | Tailscale identity through GitHub with MFA; individual logins per service | Implemented |
| Secure publishing | Excalidraw on loopback only, served over HTTPS with Tailscale Serve | Implemented |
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

### Findings From My Own Review

The most instructive finding was a firewall configuration that looked right but wasn't doing its job. The host's `FORWARD` chain has rules allowing containers to make outbound connections, and accepting traffic from the accommodation network into the internal network only when it belongs to an existing connection. However, the chain's default policy is `ACCEPT`, so any packet that doesn't match a rule is let through anyway. The rule that was meant to block new inbound connections therefore blocks nothing. Containers are hidden from the accommodation network by NAT, but a device there that deliberately added a route through my server could still reach them. The rules show the right intent. Without a default `DROP` policy, they aren't enforced.

A related issue is that the host's own management services, SSH on port 22, the Proxmox web interface on 8006, SPICE on 3128 and rpcbind on 111, all listen on every interface, and the Proxmox firewall is disabled. I tested whether the web interface could be reached from another device on the accommodation network with Tailscale switched off, and it couldn't, which suggests the network isolates clients from one another. That's a genuine mitigation, but it belongs to the accommodation provider. I can't see how it's configured, I can't change it, and it could change without notice. The host should enforce its own policy and make management reachable only over Tailscale, rather than relying on a control owned by someone else.

Remote administration is also weaker than the rest of the design. SSH accepts password logins for root, X11 forwarding is enabled, and the Proxmox `root` account has no second factor. Tailscale limits who can reach these services, but the credentials themselves are the weakest layer.

Two smaller findings concern access that was broader than it needed to be. The WireGuard tunnel I used for a game server was allowed to reach the entire internal network rather than the single container it served, and it stayed configured after the game server was retired. The lesson is to scope access to one host and port, and to remove it when the service it supported goes away. Within the tailnet, the default policy means every device, including a streaming box, can reach every service and the Proxmox management interface.

Finally, every container runs its own SSH server, even though I administer containers from the host with `pct enter`. Several Docker images also follow `:latest` or nightly tags, which makes it harder to know exactly what is running and when it changed.

### Encryption at Rest

The drives aren't encrypted. Encrypting the system drive would mean entering a passphrase at every boot, or setting up TPM-based or network-based unlocking, which conflicts with running the server unattended. Encrypting the personal data on the storage pool is the more worthwhile and more practical option, because that's the data that matters if the hardware is stolen.


## Backup and Recovery

The backup arrangements are the least developed part of the homelab. Some important data is protected, but the containers themselves aren't backed up at all. This section records the current position accurately so that it can be measured against as it improves.

### Current State

| Data | Protection | Status |
|---|---|---|
| Important documents and photos | Manual copy kept on a separate, offline USB device | In place (manual) |
| Excalidraw database | Automatic nightly SQLite backups at 04:00, written to the other physical drive | In place |
| Custom touchscreen dashboard | Backed up, with restores tested | In place |
| Container configuration and system disks | None, as no Proxmox backup jobs are configured | Not in place |
| Media library (around 1.1 TiB) | None, treated as replaceable | Accepted risk |
| Storage pool | No redundancy; a failed drive loses the files stored on it | Accepted risk, reduced by the offline copy |

The data I'd actually miss, my documents and photos, has a copy on a USB device that's kept separate from the server. Because that device isn't permanently connected, ransomware or an accidental deletion on the server can't reach it. I update it roughly every two weeks, so at worst it's about a fortnight behind the server.

Excalidraw is a small example of a principle I want to apply more widely. Its data lives on one drive and its nightly backups on the other, so a single drive failure can't take out both. I've also restored the touchscreen dashboard from backup, which is the only restore I've tested so far. A backup that has never been restored can't be relied upon, so testing restores is something I want to make routine.

The biggest gap is that no container is backed up. If the NVMe drive failed, or an update broke a container, I'd have to rebuild and reconfigure each service by hand. Scheduled `vzdump` backups to a separate disk would fix this, and they're the first priority for improvement.

### Drive Health

`smartd` monitors the drives continuously. Their SMART data in December 2026 was:

| Drive | Health | Power-on hours | Reallocated / pending sectors |
|---|---|---|---|
| WD Red Plus 6 TB (1) | Passed | 13,850 | 0 / 0 |
| WD Red Plus 6 TB (2) | Passed | 15,050 | 0 / 0 |
| Samsung PM961 256 GB NVMe | Passed | 1,879 (6% wear) | 0 media errors |

Both hard drives are healthy, with no reallocated or pending sectors. With over 13,000 hours each, though, neither is new, which is another reason not to rely on the pool alone. At the moment `smartd` has nowhere to send alerts, so a developing fault would only be noticed if I checked manually.

### Power and Physical Resilience

The rack has surge protection but no UPS. A power cut would stop the server mid-write, which risks corrupting the ext4 filesystems or the LVM-thin pool. The hard drives also depend on their external 12 V supply, which is a single point of failure for the whole storage pool. Finally, the LVM-thin pool holding the container disks is about 86% full, and its disks are provisioned beyond its physical size. If it filled completely, writes would stop across every container at once, so its usage needs watching.


## Future Improvements

Nothing in this section is implemented yet. The improvements fall into three groups: hardening what already exists, adding new services, and broader security, privacy and resilience work. The order matters. I want backups, stronger authentication and an enforced firewall policy in place before adding any service that holds sensitive data. A password manager without tested backups, for example, would create more risk than it removes.

### Hardening the Existing Environment

These are ordered by how much risk each one removes against the effort involved.

| Priority | Improvement | Benefit |
|---|---|---|
| 1 | Scheduled Proxmox `vzdump` backups of every container to a separate disk, and later to an external drive, with a test restore | Containers could be recovered after a failure, a bad update or ransomware, instead of being rebuilt by hand |
| 2 | SSH hardening: key-based authentication, `PermitRootLogin prohibit-password` and X11 forwarding disabled | Removes password guessing as a way into the host |
| 3 | Two-factor authentication on Proxmox, and a personal administrator account, with `root@pam` kept for emergencies | A stolen password alone would no longer give control of the hypervisor |
| 4 | An enforced firewall policy: `FORWARD` set to `DROP`, and the Proxmox firewall enabled to allow the web interface and SSH only over Tailscale | The host would enforce its own boundaries instead of relying on the accommodation network's client isolation |
| 5 | Removing the retired WireGuard tunnel, its forwarding rule and the two retired containers | Removes unused access and frees around 48 GB of thin-pool space |
| 6 | A Tailscale access policy, for example letting the streaming box reach only Jellyfin and restricting management access to my desktop | Applies least privilege inside the tailnet |
| 7 | Alerts from Proxmox, Uptime Kuma and `smartd`, sent by email or Discord | Outages and failing drives would be noticed when they happen, not when I next check |
| 8 | Automatic security updates with `unattended-upgrades`, and pinned or tracked Docker image versions | Shortens the gap between a fix being released and being applied, and makes it clear what's running |
| 9 | Removing SSH servers from containers, disabling `rpcbind`, and running the custom dashboard as a non-root user | Fewer listening services and less privilege |
| 10 | A UPS with automatic, graceful shutdown | Protects the filesystems and thin pool during power cuts |

### Planned Services

| Service | Purpose | Design and security considerations |
|---|---|---|
| Nginx Proxy Manager | A single reverse proxy for every web service, with valid HTTPS certificates | Gives one consistent entry point in place of the current mix of plain HTTP ports and per-service Tailscale Serve. Certificates would be issued through a DNS challenge, so nothing needs to be exposed publicly. Only the proxy would be reachable from the tailnet, with backend ports closed off by firewall rules. |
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

### Security, Privacy and Resilience

| Improvement | Benefit |
|---|---|
| An internal DNS resolver with encrypted upstream queries and blocking of malicious and tracking domains, pushed to my devices through Tailscale | Lookups can't be read on the accommodation network, and services get proper names, which the reverse proxy and certificates rely on |
| Verifying the VPN kill switch for qBittorrent and slskd, by binding each to its VPN interface and testing for IP and DNS leaks | A VPN only protects privacy if traffic can't fall back to the normal connection when the tunnel drops. Testing turns an assumption into a verified control |
| Tailscale device approval, key expiry and Tailnet Lock | A stolen or unexpected device couldn't join the tailnet, even with a valid login |
| Scanning container images with Trivy, and update notifications with Diun | Shows which images carry known vulnerabilities and when updates are available, without updating blindly |
| A hardening baseline with Lynis, repeated after each change | Gives a measurable record of improvement over time |
| Centralised logging and a SIEM such as Wazuh, once memory allows | Brings host, container and authentication logs into one place with alerting, and gives hands-on experience of the tooling used in security operations |
| Proxmox Backup Server, ideally on separate hardware | Deduplicated, encrypted and verifiable backups with restore testing built in |
| An encrypted off-site copy of irreplaceable data, for example with `restic` to cloud storage | Protects against theft, fire or loss of the building, which the local USB copy can't. The provider couldn't read the data |
| Encrypting the personal data on the storage pool | Protects the most sensitive files if the hardware is stolen |
| An isolated security lab network: a separate internal bridge with no route to the services or the internet | Somewhere to run deliberately vulnerable machines and practise attack and defence techniques without risking personal data |
| Upgrading memory to the board's 32 GB maximum | Removes the current memory pressure and makes room for the lab network, Authentik and a SIEM |
| A dedicated network card, using the Intel I350 or the M.2 2.5 GbE adapter I already own | Would allow physically separate networks, though it would mean finding room alongside the HBA or changing hardware |
| Keeping sanitised configuration files in this repository, such as network, container and Compose definitions with secrets removed | Makes the setup reproducible and documents changes over time through version control |
| A written recovery runbook for the host and each service | Makes recovery a procedure I can follow under pressure rather than something to work out at the time |

