# Homelab Journal

A hands-on networking lab I'm building to prepare for the CCNA — documented as I go, including the problems I hit and how I worked them. The lab runs on a used Dell OptiPlex 7070 Micro (i5-8500T, 32GB RAM, 512GB NVMe) with Proxmox VE as the hypervisor.

**Host:** Proxmox VE 9.3 · `pve` · 192.168.50.2 (home LAN)
**Gear waiting its turn:** TP-Link UE300 USB gigabit adapter (shelved Dec 13 — condemned as the flapping-WAN fault; kept as a spare)

## Journal entries

| # | Entry | Date |
|---|---|---|
| 001 | [Install Day — Proxmox VE on the OptiPlex 7070 Micro](journal/001-proxmox-install-day.md) | Dec 8–9, 2026 |
| 002 | [Repo Fix, Pi-hole, and Uptime Kuma](journal/002-pihole-and-uptime-kuma.md) | Dec 9–10, 2026 |
| 003 | [Tailscale Subnet Router](journal/003-tailscale-subnet-router.md) | Dec 11, 2026 |
| 004 | [The Managed Switch Goes In](journal/004-managed-switch.md) | Dec 11, 2026 |
| 005 | [OPNsense, Router-on-a-Stick](journal/005-opnsense-router-on-a-stick.md) | Dec 13, 2026 |

## Roadmap

- [x] Verify hardware, enable virtualization, install Proxmox VE
- [x] Switch updates to the no-subscription repository
- [ ] Reserve the host IP in the router (waiting on the router admin login)
- [x] First services: Pi-hole + Uptime Kuma containers
- [x] Tailscale subnet router — secure remote access to the whole lab
- [x] Managed switch installed and managed at 192.168.50.6 (802.1Q enabled)
- [x] VLAN segmentation (VLAN 60 "LAB" trunked to the Dell, Dec 13)
- [x] OPNsense firewall VM (router-on-a-stick over the built-in NIC; UE300 abandoned after fault isolation, Dec 13)
- [ ] GNS3 for CCNA labs
