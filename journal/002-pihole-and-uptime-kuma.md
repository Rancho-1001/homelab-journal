# Lab Journal — Entry 002: Repo Fix, Pi-hole, and Uptime Kuma

**Date:** December 9–10, 2026
**Milestone:** First real services live — Pi-hole blocking ads for my Mac, Uptime Kuma watching the lab.

## What I did

1. **Fixed the Proxmox update channel.** The "Update package database" task was failing with a 401 because the host was pointed at the paid enterprise repos. In the web UI (node `pve` → Updates → Repositories) I disabled both enterprise rows (`pve-enterprise` and `ceph-tentacle`) and added the **No-Subscription** repo. Refresh then ended **TASK OK**, the upgrade installed a new kernel, and the reboot came back clean with all shutdown/startup tasks OK.
2. **Parked the DHCP reservation.** I don't have the ASUS router admin login — someone else set the router up, and the default `admin` / `admin` didn't work. The reservation for `192.168.50.2` waits until I can ask whoever set it up. Not a blocker: the Dell's address is set statically on the Dell itself, so it always comes up on `.2`. I won't reset someone else's router.
3. **Built Pi-hole (CT 100).** Downloaded the `debian-13-standard` template, created the container (1 core, 512 MB, static `192.168.50.3/24`, gateway `192.168.50.1`, start after created), then ran the installer inside it with Cloudflare (DNSSEC) as upstream, the StevenBlack default blocklist, and query logging on.
4. **Verified it live.** Pointed my Mac's Wi-Fi DNS at `192.168.50.3` and browsed BBC and Al Jazeera in Safari. The dashboard showed **349 queries, 108 blocked (30.9%)** — a third of those two pages' lookups were ads and trackers that never resolved.
5. **Built Uptime Kuma (CT 101)** the next day — details below.

## Problems I hit — and how I worked them

**1. The template list was empty on the first Create CT attempt.**
The template download hadn't actually landed. Fix: close the wizard, open `local (pve)` storage (double-click the row to open it) → CT Templates → Templates → download `debian-13-standard` and wait for TASK OK, then create the container again.

**2. I couldn't find "CT Templates" in the node menu.**
It lives under storage, not under the node: double-click the `local (pve)` storage row, then CT Templates appears in the storage menu.

**3. No router login, so no DHCP reservation and no house-wide Pi-hole yet.**
Parked, not forgotten. Pi-hole still works — it's just pointed at one device (my Mac) instead of the whole house until the login is sorted.

**4. Browser choice matters for the DNS test.**
Safari follows the Mac's DNS setting directly, so it's the clean test. Firefox and Chrome/Brave have their own "secure DNS" that can route around the system setting and sneak past Pi-hole — worth switching off later if I want them covered too.

## Uptime Kuma (CT 101)

Same recipe as Pi-hole with two twists. Created the container (1 core, 1024 MB, static `192.168.50.4/24`, gateway `192.168.50.1`) but deliberately left **Start after created** unchecked, because Docker inside an unprivileged LXC needs **both nesting and keyctl** enabled (Options → Features) — nesting alone gets you a keyctl error and a reinstall. Enabled both, set start-at-boot so monitoring survives a host reboot, then started it.

Inside the container: installed Docker from Debian's `docker.io` package (26.1.5), then ran Uptime Kuma v2 as a Docker container (`louislam/uptime-kuma:2`, `--restart=always`, port 3001, named volume for its data). First-run setup picked the embedded MariaDB database and created the admin account.

First two monitors: **Pi-hole** (`http://192.168.50.3/admin`) and **Proxmox** (`https://192.168.50.2:8006`, with "Ignore TLS/SSL errors" ticked for the self-signed certificate). Both came up **100% / Up** within a minute, ~20 ms response. The lab now watches itself.

## Lessons

- A 401 on updates usually means the repo, not the network — check which channel you're on before anything else.
- Static IPs on the guest are a fine stand-in for a DHCP reservation you can't make yet.
- Verify a DNS service with real browsing, not just a green dashboard — the query count is the proof.
- Docker in an unprivileged LXC needs nesting **and** keyctl. Check container features before first boot, not after the error.
