# Media Request & Automation Stack

## Overview

This project extends the **Segmented Security Homelab** with a
self-hosted media request and automation stack running on a Raspberry Pi
5.

The stack allows users on the home network to request media through
Seerr, while Radarr and Prowlarr handle the automation and indexer
management. qBittorrent performs downloads through a Proton VPN
connection managed by Gluetun. Plex provides the media library interface
once media has been organised and made available in the library.

The services are deployed with Docker Compose and use a dedicated
storage drive for application data, downloads and the media library.

## Architecture

### Media workflow

1.  A user submits a media request through **Seerr**.
2.  **Radarr** manages the movie request and searches for suitable
    releases.
3.  **Prowlarr** manages indexers and provides them to Radarr.
4.  **qBittorrent** downloads the selected release.
5.  qBittorrent's network traffic is routed through **Gluetun**, which
    provides the Proton VPN connection.
6.  Radarr manages the completed download and imports it into the
    configured movie library.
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
                            Radarr
                           :7878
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
                       Radarr Import
                              |
                        Movie Library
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
| Prowlarr | Indexer management and synchronisation | `9696` |
| qBittorrent | Download client | `8080` |
| Gluetun | VPN gateway and network firewall | Container network |
| FlareSolverr | Cloudflare challenge handling | `8191` |
| Plex | Media library and playback | Plex-managed ports |

Ports shown are the configured service ports; actual access depends on the Docker and host network configuration.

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
