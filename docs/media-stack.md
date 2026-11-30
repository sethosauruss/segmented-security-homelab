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

  Service        Purpose                                    Web interface / port
  -------------- ---------------------------------------- ----------------------
  Seerr          Media request interface                                  `5055`
  Radarr         Movie management and automation                          `7878`
  Prowlarr       Indexer management and synchronisation                   `9696`
  qBittorrent    Download client                                          `8080`
  Gluetun        VPN gateway and network firewall              Container network
  FlareSolverr   Cloudflare challenge handling                            `8191`
  Plex           Media library and playback                   Plex-managed ports

Ports shown are the configured service ports; actual access depends on
the Docker and host network configuration.

## Storage Configuration

A dedicated 1.8 TB drive is formatted with ext4 and mounted at:

``` text
/mnt/movies/
```

The main directory structure is:

``` text
/mnt/movies/
├── appdata/
│   ├── seerr/
│   ├── radarr/
│   ├── prowlarr/
│   ├── qbittorrent/
│   ├── gluetun/
│   └── ...
├── downloads/
└── HDD_Movies/
```

Application configuration and database files are stored on the external
drive under `/mnt/movies/appdata/`. This reduces unnecessary writes to
the Raspberry Pi's SD card and keeps service data together.

The downloads directory is used by qBittorrent, while the movie library
directory is used by Radarr and Plex. Docker volume mappings and
permissions must remain consistent so that Radarr can access completed
downloads and import them into the library.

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

VPN routing and interface binding should be tested after container
restarts and configuration changes.

### Container hardening

The Docker services use security controls where compatible with each
container, including:

-   `no-new-privileges:true`
-   `cap_drop: ALL`
-   Only adding capabilities required by a service.
-   Keeping API keys, credentials and VPN configuration out of tracked
    source files.
-   Using environment files for sensitive configuration.

Gluetun requires additional permissions to manage the VPN interface. Its
configuration requires the `NET_ADMIN` capability and access to
`/dev/net/tun`. These requirements mean that identical hardening
settings should not be applied blindly to every container.

During setup, the `no-new-privileges` setting on Gluetun itself caused a
default-route issue and was removed from that container to restore
operation. The setting can remain enabled on other compatible services.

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

## Service Integration

The services communicate through their configured Docker networking and
application integrations:

-   Prowlarr is connected to Radarr using Radarr's API integration.
-   Prowlarr manages indexers and synchronises them with Radarr.
-   FlareSolverr is configured for indexers that require Cloudflare
    challenge handling.
-   Radarr uses qBittorrent as its download client.
-   Radarr is responsible for organising and importing completed
    downloads into the movie library.
-   Plex accesses the media library through its configured storage
    mount.

API keys and service credentials should be stored locally in environment
files or service configuration. They must not be committed to the public
GitHub repository.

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

The download workflow has been brought online. Automatic importing and
the complete Plex library update process should be treated as items for
continued end-to-end testing rather than assumed to be fully verified.

## Troubleshooting and Lessons Learned

### Storage permissions

Docker containers need compatible permissions to read and write their
mapped directories. Incorrect ownership or permissions can prevent
downloads, imports or library scans from completing.

### Docker network namespaces

Services using `network_mode: service:gluetun` or
`network_mode: container:gluetun` depend on the Gluetun container's
network namespace. When Gluetun is recreated, dependent containers may
need to be recreated as well so that they attach to the current
namespace.

### VPN routing

VPN connectivity, firewall rules, port forwarding and qBittorrent
interface binding all need to work together. A running container does
not necessarily mean that its traffic is using the intended VPN route.

### Container capabilities

Security restrictions must be compatible with the job each container
performs. Gluetun needs network administration access to establish and
manage the tunnel, while other services can use a more restrictive
capability configuration.

### Download quality and file size

A release's resolution does not guarantee a small file size.
High-bitrate releases and remux files can be very large, including some
1080p releases. Radarr quality profiles and size limits should be
configured to match the available storage and expected quality.

### Application integration

API keys, correct service URLs, Docker networking and matching download
paths are all important for reliable communication between Seerr,
Radarr, Prowlarr and qBittorrent.

## Security and Repository Hygiene

This repository documents the architecture and configuration approach.
It should not contain:

-   `.env` files containing real credentials.
-   Proton VPN WireGuard private keys or configuration secrets.
-   Radarr, Prowlarr or Seerr API keys.
-   qBittorrent usernames or passwords.
-   Private access tokens or other personal credentials.

If an example environment file is included, use placeholder values and
clearly label it as an example. Review files before committing them to
GitHub.

The project is intended to document the self-hosted infrastructure and
its security controls. Do not publish copyrighted media, download
contents or private credentials in the repository.

## What This Project Demonstrates

This part of the homelab demonstrates practical experience with:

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

## Further Testing

The following areas should be verified and documented as the setup is
refined:

-   Complete a request in Seerr and confirm that it reaches Radarr.
-   Confirm that Prowlarr indexers synchronise correctly with Radarr.
-   Confirm that qBittorrent traffic stops if the VPN tunnel is
    unavailable.
-   Verify qBittorrent remains bound to `tun0` after container restarts.
-   Confirm completed downloads are imported by Radarr into the movie
    library.
-   Confirm Plex detects newly imported media.
-   Test Seerr access from the intended home Wi-Fi network.
-   Review file-size limits and quality profiles to avoid unexpectedly
    large downloads.
-   Confirm that no secrets or private configuration files are included
    in Git commits.

------------------------------------------------------------------------

*This documentation describes the current design and setup work. Items
listed under Further Testing should only be marked complete once they
have been tested successfully.*
