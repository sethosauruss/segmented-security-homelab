# Testing and known gaps

Isolation test results and what's still open. For the network design behind these tests, see `network-security.md`. For DVWA-specific tests, see `dvwa-pentest.md`.

## Testing

I tested each zone from a laptop on a test switch port, then retested the Lab from the Kali VM itself.

| Test | Expected | Result |
|------|----------|--------|
| Internet and DNS from Lab, IoT, Management | Works | Pass |
| Ping to other zones from Lab, IoT, Management | Blocked | Pass |
| Ping to the firewall's own address from restricted zones | Blocked | Pass |
| From Kali: reach the Pi (Trusted) | Blocked | Pass (timeout) |
| From Kali: reach the Proxmox web UI (Management) | Blocked | Pass (timeout) |
| From Kali: reach the Deco | Blocked | Pass (timeout) |
| From Kali: reach the JetKVM (Management) | Blocked | Pass (timeout) |
| From the DVWA VM: reach Proxmox and pfSense | Blocked | Pass (timeout) |
| From the DVWA VM: reach the internet | Works | Pass |
| From Kali: reach the DVWA web app (same VLAN) | Works, by design | Pass |
| After moving Kali to `pve2`: Lab address, DVWA on `pve` reachable, Management blocked | As before | Pass |
| Proxmox SSH: key login | Works | Pass |
| Proxmox SSH: forced password login | Refused | Pass (`Permission denied (publickey)`) |
| Switch audit: each port's VLAN membership matches the design | Match | Fixed two leftovers (Proxmox port in VLAN 1, test port in Management), then Pass |
| Vaultwarden backup restored into a clean container | Data intact | Pass |
| Pi reboot: drive, Docker, Plex and Samba return on their own | Yes | Pass |
| Unplanned Pi reboot: VPN media stack (Gluetun and the services behind it) returns on its own | No | Fail. Gluetun crash-looped and its dependents stayed down; recovered by recreating them. See [`media-stack.md`](media-stack.md) |

Note: Management also blocks ping to everything, because the `PRIVATE_NETS` block comes before any pass rule. That is intended.

## Known gaps and next steps

- **Home Wi-Fi is outside the firewall.** The Deco is upstream of pfSense, so phones, TVs and guests are not segmented by it.
- **Trusted is allow-all.** It is the most trusted zone, but a compromised device there could reach everything. Outbound limits may follow.
- **Lab VMs can reach the internet.** The vulnerable DVWA VM could make outbound connections. A tighter rule, or a separate attack-only network, may follow.
- **Trusted can start connections into the Lab.** That is intended, because I work on the lab from my PC, but a compromised PC could reach the lab.
- **Same-VLAN VMs trust each other.** Kali and DVWA talk directly without passing through the firewall. Now that they are on different hosts, that traffic crosses the switch on VLAN 20, but the firewall still never sees it.
- **The switch's web page uses plain HTTP.** The TL-SG108E has no HTTPS, and its page is reachable from Trusted through the firewall, so its login could be sniffed by a compromised device on the path.
- **Port 7 is an open VLAN 1 port.** It is the recovery port (it moved from port 6 when `pve2` took that port). Physical access is out of scope, but I leave it unplugged.
- **Proxmox web login has no second factor yet.** Two-factor on the root login is planned.
- **`pve2` SSH isn't hardened yet.** It needs the same key-only drop-in file and both-way test as `pve`.
- **The cluster has no QDevice.** With two votes, it loses quorum while either node is off.
- **The 1TB drive in `pve` isn't Proxmox storage yet.** It is installed but not in `storage.cfg`, so no backups can go to it.
- **Uptime Kuma is published on all of the Pi's interfaces.** Only the Trusted VLAN can reach it, but binding it to one address is planned.
- **pfSense is on 2.7.2.** An upgrade is planned at a quiet time, after saving a configuration backup.
- **No detection yet.** Wazuh is planned to collect logs from the Lab.
- **Backups are on the Pi's drive only.** Copies to another machine are planned.
- **Plex and Seerr forwards** expose TCP 32400 and TCP 5055 to the Deco subnet. They are limited by source, but they are still services on the Pi reachable from Wi-Fi devices.
- **The VPN media stack doesn't survive a reboot on its own.** Gluetun can start before the network is ready, and the containers sharing its network don't recover. One Compose project with health-checked `depends_on` is planned.
- **Uptime Kuma doesn't watch the media stack.** It was down for about 32 hours before I noticed. Monitors for each service are planned.

## Lessons

- Change one variable at a time, and test before blaming the software.
- The error code tells you which layer is at fault (`REFUSED` pointed at Unbound, not the firewall).
- Read a verification error before bypassing it, and keep any exception as narrow as it can be.
- A restart policy only restarts a container. It can't fix a container that depends on another container's network: after recreating Gluetun, recreate everything that uses its network.
