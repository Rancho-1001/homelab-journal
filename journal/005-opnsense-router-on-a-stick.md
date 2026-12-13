# Lab Journal — Entry 005: OPNsense, Router-on-a-Stick

**Date:** December 13, 2026
**Milestone:** OPNsense is live as VM 103 with VLAN segmentation — WAN untagged on the house network, lab LAN on VLAN 60, both over the Dell's built-in Intel NIC. The USB adapter plan was abandoned after systematic fault isolation condemned it.

## What I did

1. **Built the VM as planned first:** OPNsense 26.7 on VM 103 (2 cores, 4 GiB, 16 GiB ZFS disk), UE300 USB adapter passed through as the WAN (`ue0`, DHCP `192.168.50.136/24`), LAN `192.168.60.1/24` with a DHCP pool of `.100–.200`. Install, first boot, and web UI all worked. One self-inflicted incident along the way: I detached the install ISO while the live installer was still running from it — the console fell into a `vm_fault: pager read error` loop. The disk install was already complete and unharmed; a hard stop and a boot from disk proved it. Lesson inside the lesson: detach install media only after the installed system has booted, never while the live environment is still standing on it.
2. **Chased a flapping WAN.** Firmware checks failed, then DNS, then raw pings — intermittently. The shell told the story: a ping to `8.8.8.8` got one reply, then "No route to host" mid-command. The kernel log showed the link going DOWN/UP roughly eighteen times in a single second; the interface kept dropping and re-acquiring its DHCP address.
3. **Isolated the fault properly, one variable at a time:** forced `100baseTX` full-duplex (still flapped), moved switch ports 3 → 4, replaced the cable with a fresh Cat6, moved the adapter to a rear USB port, and finally plugged the UE300 directly into the ASUS router, bypassing the switch entirely — still 76.7% packet loss. Every component except the adapter was exonerated. Verdict: the UE300 path was done.
4. **Pivoted to router-on-a-stick.** Before touching interfaces, I added a WAN firewall rule passing TCP from `192.168.50.0/24` to the WAN address on HTTPS, so I'd have a way back into the UI. On the switch I created VLAN 60 ("LAB") with port 2 (the Dell) as its only member, tagged; all PVIDs stayed 1. Then in the OPNsense console I reassigned: WAN = `vtnet0` untagged (DHCP `192.168.50.204/24`), LAN = `vtnet0_vlan60` at `192.168.60.1/24`.
5. **Fixed three management traps in sequence.** (a) No default route after reassignment — a manual `route add default 192.168.50.1` gave 10/10 pings at 0% loss, proving the datapath; the permanent fix was checking **Upstream Gateway** on `WAN_DHCP` (plus enabling gateway monitoring: RTT 0.8 ms, 0.0% loss). (b) The WAN "Block private networks" guard blocked my own Mac — unchecked it. (c) pf's automatic **reply-to** force-sent UI replies via the ASUS gateway, which won't hairpin them back to its own LAN — disabled reply-to in Firewall → Settings → Advanced. After that the UI loaded from the house network with the filter on.
6. **Proved egress and removed the adapter.** The firmware check pulled the full repository catalogue ("Your packages are up to date") — the same check that failed all afternoon. Then: shut down VM 103, removed the USB passthrough from its hardware config, restarted, confirmed the UI at `https://192.168.50.204`, unplugged the UE300, and removed the Mac's temporary `192.168.60.2` alias.

## Final wiring

ASUS router → switch port 1 · Dell built-in NIC → switch port 2 (untagged VLAN 1 + tagged VLAN 60) · ports 3–4 empty · UE300 in the spares box.

## Where it stands — one open problem

The routing proof is still outstanding, and the failure is interesting enough to record properly. A test container on VLAN 60 (CT 104, `tag=60`, set to DHCP) gets **no lease**: `dhclient` broadcasts DISCOVERs and hears nothing. With a static `192.168.60.10/24` it can't even ARP the gateway (`ip neigh` shows FAILED). A packet capture on OPNsense's LAN interface during a DISCOVER burst records **zero packets** — the frames never arrive. Established so far: the container's client works (six DISCOVERs, sent correctly), the Proxmox bridge is not VLAN-filtering (`vlan_filtering=0`), and the untagged side of the same virtual NIC is flawless. Prime suspect, not yet convicted: both guests have the Proxmox NIC firewall enabled (`firewall=1`), which inserts Proxmox's own filter bridges into each path — a layer known to mishandle tagged frames. Disabling it on both NICs was attempted and the retest still failed (whether the edits rebuilt the filter bridges is unconfirmed), so the next session opens by verifying the guests' net config lines, then a hop-by-hop `tcpdump` bisect on the host to watch where the frames stop. Also queued: an Uptime Kuma HTTPS monitor for the OPNsense UI.

## Lessons

- Intermittent faults lie to snapshot tools. A 30-packet ping and the kernel log caught what the dashboard couldn't: the address existed, then didn't, then did.
- Change one variable, record the result. Five failed tests weren't wasted time — they were the evidence that justified abandoning the design instead of tweaking it forever.
- When you reassign interfaces, build your way back in *first*. The management rule, added before the surgery, is the only reason the later fixes were UI clicks instead of console work.
- Same-subnet management and reply-to don't mix, and a gateway that exists is not a gateway that's *upstream*. Defaults that are right for an edge firewall are wrong for a lab firewall behind NAT.
