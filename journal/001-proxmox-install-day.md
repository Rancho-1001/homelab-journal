# Lab Journal — Entry 001: Install Day

**Date:** December 8–9, 2026
**Milestone:** Proxmox VE 9.3 installed and running on the lab's first machine.

## Why this lab exists

I'm building a small homelab to get hands-on networking experience on the way to the CCNA: virtualization first, then a firewall VM, VLANs, and network emulation for labs. Everything gets documented here as I build it.

## Hardware

| Item | Detail |
|---|---|
| Host | Dell OptiPlex 7070 Micro (used, manufactured 2020) |
| CPU | Intel Core i5-8500T, 6 cores @ 2.10 GHz |
| RAM | 32 GB DDR4-2666 (2×16 GB, dual channel) |
| Storage | 512 GB KIOXIA NVMe SSD (M.2 PCIe) |
| Switch | TP-Link TL-SG108E 8-port gigabit managed switch *(Phase 2)* |
| 2nd NIC | TP-Link UE300 USB 3.0 gigabit adapter *(for the firewall VM)* |
| Install media | SanDisk Ultra Dual Drive 64 GB (USB-C/USB-A) |

## What I did

1. **Verified the hardware in BIOS before wiping anything.** CPU, RAM, and drive all matched the seller's listing exactly.
2. **Flashed the installer.** Downloaded the Proxmox VE 9.3 ISO on my MacBook and wrote it to the dual USB drive with balenaEtcher — the ISO was the only thing that ever went on the USB; everything else downloads onto the host itself later.
3. **Installed Proxmox** to the internal NVMe (target: `/dev/nvme0n1`), static IP **192.168.50.2/24**, gateway/DNS 192.168.50.1, hostname `pve`.
4. **Confirmed the web UI** at `https://192.168.50.2:8006` from both my phone and laptop.

## Problems I hit — and how I worked them

**1. My keyboard wouldn't control the machine at all.**
My Logitech keyboard's USB-C cable is charge-only — it connects by Bluetooth or a USB receiver only, and I had no receiver for it. Windows' setup screen also never offered Bluetooth pairing. Fix: switched to a mechanical keyboard with a USB receiver. Its F-keys live on an Fn layer, which I had to work out without a manual: F2 = Fn+2, F12 = Fn+=.

**2. Virtualization was switched off in the BIOS.**
Intel Virtualization Technology was disabled, which would have blocked every VM Proxmox tried to run. I enabled VT-x and VT for Direct I/O (VT-d), and deliberately left Trusted Execution off — Proxmox doesn't need it.

**3. The installer's default IP was on the wrong network.**
The installer suggested 192.168.100.2, but my home LAN is 192.168.50.0/24. I caught it before installing by checking my phone's IP address in its Wi-Fi settings. Accepting the default would have left the server unreachable.

**4. First boot went to Windows instead of the USB.**
Fixed with the F12 one-time boot menu, selecting the UEFI USB entry explicitly.

**5. The web UI wouldn't load on my laptop — but worked on my phone.**
Testing a second device isolated the fault to the laptop's browser (Chrome/Brave returned ERR_ADDRESS_UNREACHABLE; Safari worked). The server and network were fine all along.

## Lessons

- Verify used hardware against the listing *before* you wipe it.
- Never trust installer defaults — check them against your actual network.
- Isolate faults by changing one variable at a time: different device, different browser, different cable.

## Next steps

- Switch Proxmox updates to the no-subscription repository and run updates.
- Reserve 192.168.50.2 for the host in the router so the address can't be handed to another device.
- First services: Pi-hole and Uptime Kuma containers.
- Phase 2: bring in the managed switch and VLANs, build the OPNsense firewall VM with the USB adapter as its second NIC, then GNS3 for CCNA labs.
