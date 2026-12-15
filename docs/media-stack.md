# Media Request & Automation Stack

## Overview

This project extends the **Segmented Security Homelab** with a
self-hosted media request and automation stack running on a Raspberry Pi
5.

The stack allows users on the home network to request media through
Seerr, while Radarr (movies), Sonarr (TV shows) and Prowlarr handle the
automation and indexer management. qBittorrent performs downloads through a Proton VPN
connection managed by Gluetun. Plex provides the media library interface
once media has been organised and made available in the library.

The services are deployed with Docker Compose and use a dedicated
storage drive for application data, downloads and the media library.

## Architecture

### Media workflow

1.  A user submits a media request through **Seerr**.
2.  **Radarr** (movies) or **Sonarr** (TV shows) manages the request and
    searches for suitable releases.
3.  **Prowlarr** manages indexers and provides them to Radarr and Sonarr.
4.  **qBittorrent** downloads the selected release.
5.  qBittorrent's network traffic is routed through **Gluetun**, which
    provides the Proton VPN connection.
6.  Radarr or Sonarr manages the completed download and imports it into
    the movie or TV library.
7.  **Plex** scans the library and makes available media accessible to
    users.

### Network layout

qBittorrent shares Gluetun's network namespace. Prowlarr and
FlareSolverr are also configured to use Gluetun's network namespace.
This places their network traffic behind the VPN container rather than
giving each service an independent network route.

``` text
                         Home Network
                              |
                            Seerr
                           :5055
                              |
                 +------------+------------+
                 |                         |
               Radarr                    Sonarr
               :7878                     :8989
                 |                         |
                 +------------+------------+
                              |
                           Prowlarr
                           :9696
                              |
                       Gluetun / Proton VPN
                              |
                         qBittorrent
                           :8080
                              |
                       Download Storage
                              |
                  Radarr / Sonarr Import
                              |
                   Movie and TV Libraries
                              |
                            Plex
```

FlareSolverr is used alongside Prowlarr to assist with indexers that
require Cloudflare challenge handling.

## Services

| Service | Purpose | Web interface / port |
|---|---|---|
| Seerr | Media request interface | `5055` |
| Radarr | Movie management and automation | `7878` |
| Sonarr | TV show management and automation | `8989` |
| Prowlarr | Indexer management and synchronisation | `9696` |
| qBittorrent | Download client | `8080` |
| Gluetun | VPN gateway and network firewall | Container network |
| FlareSolverr | Cloudflare challenge handling | `8191` |
| Plex | Media library and playback | Plex-managed ports |

Ports shown are the configured service ports; actual access depends on the Docker and host network configuration. Each service is published on the Pi's own LAN address rather than on every interface. qBittorrent, Prowlarr and FlareSolverr live inside Gluetun's network namespace, so their ports are published by the Gluetun container.

### Sonarr

Sonarr was added after Radarr to handle TV shows. It uses the same
layout and hardening as Radarr:

-   `lscr.io/linuxserver/sonarr` image, its own Compose project.
-   Separate config, TV library and shared downloads folders on the
    media drive.
-   `no-new-privileges`, all capabilities dropped and only `CHOWN`,
    `SETUID`, `SETGID` and `DAC_OVERRIDE` added back.
-   `restart: unless-stopped` and Forms login.
-   qBittorrent as the download client, using its own `tv-sonarr`
    category so TV downloads stay separate from movies.
-   Indexers synced from Prowlarr, and connected to Seerr under Seerr's
    **Sonarr** settings.

One mistake worth recording: I first added Sonarr under Seerr's
**Radarr** section. Seerr then logged `No Sonarr server configured` and
tried to read a Radarr queue from Sonarr. Adding it under the Sonarr
section fixed it. A test request for a TV season then showed up
downloading in qBittorrent under `tv-sonarr`.

## VPN and Network Security

### Gluetun and Proton VPN

Gluetun provides the VPN gateway for the download-related services and
connects using Proton VPN WireGuard configuration.

The setup includes:

-   Proton VPN WireGuard connectivity.
-   An Australian VPN server configuration.
-   VPN port forwarding where supported by the selected server.
-   Gluetun firewall controls.
-   qBittorrent sharing Gluetun's network namespace.
-   Prowlarr and FlareSolverr sharing Gluetun's network namespace.
-   LAN access allowances configured through Gluetun's outbound subnet
    settings where required.

The purpose of this arrangement is to ensure that the services assigned
to the Gluetun network namespace use the VPN network path.

### qBittorrent network binding

qBittorrent is configured to use the VPN network interface (`tun0`).
Binding the client to the VPN interface provides an additional
safeguard: if the expected VPN interface is unavailable, qBittorrent
should not continue transferring through an alternative interface.

## Home Network Access

The media stack is hosted on the Trusted VLAN as part of the wider
segmented homelab.

Access to Seerr from the home Wi-Fi network was configured using a
pfSense NAT rule restricted to the relevant source network. The
intention is to make the request interface available to trusted home
devices without exposing the service publicly.

The rule is a port forward on the pfSense WAN interface: TCP 5055,
source limited to the Deco Wi-Fi subnet, redirected to Seerr on the Pi.
Wi-Fi devices open Seerr at pfSense's WAN address on port 5055. That
address is a DHCP lease from the Deco, so it should be reserved on the
Deco to stop bookmarks breaking if it changes.

One Android phone on the Wi-Fi gets `ERR_CONNECTION_ABORTED` at the same
address that works from an iPhone. The cause is not known yet.

The network rules should be reviewed and tested whenever VLANs, firewall
rules or service ports change. Do not assume that a service is reachable
from every VLAN simply because it is running on the Raspberry Pi.

## Automation Workflow

The intended end-to-end workflow is:

1.  Open Seerr from an authorised device on the home network.
2.  Search for a movie and submit a request.
3.  Radarr receives and manages the request.
4.  Radarr uses the indexers supplied by Prowlarr to find a release.
5.  The selected release is sent to qBittorrent.
6.  qBittorrent transfers the release through Gluetun and Proton VPN.
7.  Radarr detects the completed download and imports it into the movie
    library.
8.  Plex scans the library and makes the media available.

## Recovering After a Pi Reboot

After an unplanned reboot (or power loss) of the Pi, Plex, Uptime Kuma
and Vaultwarden came back, but Gluetun went into a crash loop with
`ERROR default route not found` and every container sharing its network
namespace failed with `cannot join network namespace of container ... is
restarting`. Seerr and Radarr were also down. Nobody noticed for about
32 hours.

Every Compose file already had `restart: unless-stopped`, so the restart
policy was not the problem. The cause was boot order: Gluetun came up
before the host network was ready, and the containers that joined its
old network namespace had nothing to attach to once it was recreated.

The fix, in order:

``` bash
# 1. Recreate Gluetun and qBittorrent together
cd ~/homelab/qbittorrent && docker compose down && docker compose up -d

# 2. Recreate everything else that depends on Gluetun's network
cd ~/homelab/prowlarr && docker compose up -d --force-recreate
cd ~/homelab/radarr   && docker compose up -d --force-recreate
cd ~/homelab/seerr    && docker compose up -d --force-recreate
```

**Lesson:** after recreating Gluetun, recreate every container that uses
its network, even ones that look like they are running. Radarr looked
fine but was unreachable until it was recreated.

### Still to do

-   Put Gluetun and everything routed through it into one Compose
    project with `depends_on` and `condition: service_healthy`, so the
    boot order is enforced.
-   Add Uptime Kuma monitors for Seerr, Radarr, Sonarr, Prowlarr and
    qBittorrent so a down stack raises an alert.
-   Find where Gluetun's port-forwarding command gets a malformed
    `http://127.0.0/` URL from.
-   Confirm the Plex TV library points at Sonarr's TV folder, and look
    into Seerr's `Failed to process Plex media` errors on the movie
    library scan.

## What This Demonstrates

This part of my homelab demonstrates practical experience with:

-   Deploying and managing Docker Compose services.
-   Building an integrated media automation workflow.
-   Configuring VPN-based container networking.
-   Using Gluetun as a VPN gateway.
-   Managing application data on external Linux storage.
-   Configuring service-to-service API integrations.
-   Applying Docker container security controls.
-   Troubleshooting Linux permissions and Docker networking.
-   Integrating application access with a segmented home network.
-   Documenting infrastructure and operational security decisions.
