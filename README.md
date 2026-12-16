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

To be documented.

## Network Architecture

To be documented.

## Security Architecture

To be documented.

## Backup and Recovery

To be documented.

## Future Improvements

To be documented.
