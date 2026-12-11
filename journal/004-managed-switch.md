# Lab Journal — Entry 004: The Managed Switch Goes In

**Date:** December 11, 2026
**Milestone:** The TL-SG108E is wired in, managed at `192.168.50.6`, and 802.1Q is on — the physical layer of the segmentation phase is ready.

## What I did

1. **Wired it in:** ASUS router LAN → switch port 1 (uplink), Dell → switch port 2. A switch is transparent out of the box, so nothing re-addressed — Uptime Kuma never missed a single 60-second check during the swap.
2. **Hunted for its admin page, the wrong way first.** A ping sweep of `192.168.50.0/24` from the Proxmox shell (`ip neigh`) showed the router, my three containers, and the house's phones — but no switch. The reason: the SG108E ships with a **factory static `192.168.0.1` and DHCP off**, so it never asked my router for an address.
3. **Reached it the workaround way:** gave my Mac a temporary second address on that subnet (`sudo ifconfig en0 alias 192.168.0.2 255.255.255.0`), opened `http://192.168.0.1`, logged in with the defaults — where the firmware immediately forced a password change. Correct behavior; did it.
4. **Gave it a proper home:** static `192.168.50.6/24`, gateway `192.168.50.1`, DHCP off. Removed the Mac's temporary alias afterwards.
5. **Proved the config persists.** This firmware has no Save Config page (older models did), so instead of guessing: I downloaded a config backup to the Mac, then rebooted the switch from its own UI. It came back at `.6` with the new password — settings write through automatically.
6. **Enabled 802.1Q VLAN mode.** All 8 ports stay untagged members of VLAN 1 for now, so today's traffic is untouched; real segmentation lands when OPNsense arrives to route between VLANs.
7. **Added a Kuma monitor** (Ping, `192.168.50.6`) — Proxmox, Pi-hole, and the switch are all watched now.

## Facts for future me

- Switch: TL-SG108E hardware v6.0, firmware 1.0.0 (Build 20250710), MAC `AC:A7:F1:41:3B:50`, management `192.168.50.6`.
- A config backup file from today is saved on the Mac.

## Lessons

- "It's not on the network" usually means it's on a *different* network. Factory management defaults — static IP, DHCP off — decide where a device lives out of the box. Check them before sweeping your own subnet twice.
- Don't trust a setting you haven't reboot-tested. Persistence is a claim; a reboot is the evidence.
