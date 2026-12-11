# Lab Journal — Entry 003: Tailscale Subnet Router

**Date:** December 11, 2026
**Milestone:** The lab is reachable from anywhere — securely, with no ports opened to the internet.

## What I did

1. **Created a dedicated container, CT 102** (1 core, 512 MB, static `192.168.50.5/24`) for Tailscale, and made a free personal Tailscale account. Dedicated on purpose: the VPN gateway gets its own container, not a corner of another service — if a service breaks, remote access survives, and remote access is how I'd fix the broken service.
2. **Attached the TUN device before first boot** (Resources → Add → Device Passthrough → `/dev/net/tun`). A container can't build a tunnel without the tunnel device — the same lesson as keyctl for Docker: check what the software needs from the host *before* it starts.
3. **Installed Tailscale 1.106.4** with the official install script, then enabled IP forwarding (`net.ipv4.ip_forward = 1` plus the IPv6 equivalent in `/etc/sysctl.d/99-tailscale.conf`). A subnet router has to *forward* traffic, not just connect.
4. **Brought it up advertising the home network:** `tailscale up --advertise-routes=192.168.50.0/24`, authenticated in the browser, then in the admin console **approved the subnet route** and **disabled key expiry** — a server that quietly logs itself out in 180 days is a trap. The node joined as `100.105.219.2`.
5. **Verified from outside.** Installed Tailscale on my iPhone, turned Wi-Fi **off**, and loaded Pi-hole's admin page over cellular data. Proxmox and Uptime Kuma are reachable from anywhere the same way.

## Notes

- The installer printed a UDP GRO warning about forwarding performance. It's a throughput optimization for heavy router traffic — cosmetic at home-lab levels, so I noted it and moved on.
- Nothing on the router changed and **no ports were forwarded**. The container makes an outbound connection to Tailscale's coordination service and devices talk over WireGuard — there is no open door on my network for anyone to knock on. That's the security model, and it's why this beats port-forwarding the Proxmox UI to the internet.

## Lessons

- Give infrastructure its own container — isolation is what keeps one failure from becoming every failure.
- Verify a VPN from *outside* the network it's meant to reach. Testing from home Wi-Fi proves nothing.
