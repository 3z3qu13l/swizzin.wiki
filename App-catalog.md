# App catalog

Every app `box` can install, grouped as in the [dashboard](Dashboard). The first column is the name to give `box`: `box install <name>`, `box remove <name>`. `box list` prints the same list on the server.

**Web address**

- `/<path>/`: a page of your main site, behind nginx: `https://<your server>/<path>/`. The site asks for your swizzin login first.
- **own HTTPS port**: the app has an HTTPS port of its own, printed at the end of the install.
- a port number: the app listens on that port itself, without nginx.
- **none**: no web page (a command-line tool, a service or a VPN).

Without nginx, most `/<path>/` apps move to a port of their own, printed by the install. Apps marked **needs nginx** cannot run without it. swizzin runs on amd64 and arm64; an app limited to one of them says so. **One per user**: each swizzin user gets their own instance, set up by `box adduser` and removed by `box deluser`.

## Download Clients

| App | What it is | Web address | Notes |
|---|---|---|---|
| `deluge` | Deluge, a lightweight BitTorrent client | `/deluge/` | Asks which version; one per user |
| `flood` | Flood, a modern web interface for rTorrent, qBittorrent and Transmission | `/flood/` | Needs a torrent client; one per user, with the user's swizzin login |
| `qbittorrent` | qBittorrent, a full-featured BitTorrent client | `/qbittorrent/` | Asks which version; one per user |
| `qui` | qui, a fast web interface for several qBittorrent instances | `/qui/` | One per user |
| `rtorrent` | rTorrent, a fast command-line BitTorrent client | none | Asks which version (0.15 or 0.16); one per user; use ruTorrent or Flood as its web interface |
| `rutorrent` | ruTorrent, the web interface for rTorrent | `/rutorrent/` | Needs nginx and rTorrent; plugins and themes with `box rtx` |
| `transmission` | Transmission, a simple and light BitTorrent client | `/transmission/` | One per user; on Ubuntu, asks Ubuntu's package or the Transmission PPA |

With nginx, what each torrent client downloaded can also be browsed and downloaded at `/rtorrent.downloads/` (with ruTorrent), `/qbittorrent.downloads/`, `/deluge.downloads/` and `/transmission.downloads/`.

## Media Management

| App | What it is | Web address | Notes |
|---|---|---|---|
| `bazarr` | Bazarr, a subtitle manager for Sonarr and Radarr | `/bazarr/` | Links to Sonarr and Radarr when installed; its own login (the master's) |
| `decluttarr` | Decluttarr, removes stalled and failed downloads from the Sonarr, Radarr, Lidarr and Sportarr queues | none | Needs one of those apps; starts in test run (removes nothing until you change it) |
| `lidarr` | Lidarr, a music collection manager for Usenet and BitTorrent | `/lidarr/` | Updates itself from its own page; its own login |
| `listenarr` | Listenarr, an audiobook manager with Audible metadata (beta) | own HTTPS port | amd64 only |
| `maintainerr` | Maintainerr, rules that find unwatched or old media in Plex, Jellyfin and Emby and remove it through Sonarr and Radarr | `/maintainerr/` | Needs nginx; no login of its own, the site password protects it; about 2.5 GB of free memory to build |
| `medusa` | Medusa, a TV show manager | `/medusa/` | Cannot run with SickChill or SickGear; its own login |
| `mylar` | Mylar, a comic book downloader | `/mylar/` | Its own login |
| `radarr` | Radarr, a movie collection manager for Usenet and BitTorrent | `/radarr/` | Updates itself from its own page; its own login |
| `shinkro` | shinkro, syncs Plex watch status with MyAnimeList | `/shinkro/` | One per user |
| `sickchill` | SickChill, a TV show manager | `/sickchill/` | Cannot run with Medusa or SickGear; its own login |
| `sickgear` | SickGear, a TV show manager | `/sickgear/` | Cannot run with Medusa or SickChill; its own login |
| `sonarr` | Sonarr, a TV show manager for Usenet and BitTorrent | `/sonarr/` | Updates itself from its own page; its own login |
| `sportarr` | Sportarr, a sports event manager in the style of Sonarr | `/sportarr/` | Its own login (the master's) |

## Indexers

| App | What it is | Web address | Notes |
|---|---|---|---|
| `autobrr` | autobrr, watches IRC announce channels and sends releases to your clients | `/autobrr/` | One per user |
| `jackett` | Jackett, turns tracker searches into a Torznab API | `/jackett/` | Its admin password is the master's |
| `nzbhydra` | NZBHydra 2, meta search across Usenet indexers and trackers | `/nzbhydra/` | Java; its own login (the master's) |
| `prowlarr` | Prowlarr, the indexer manager for the *arr apps | `/prowlarr/` | Updates itself from its own page; its own login |

## Media Servers

| App | What it is | Web address | Notes |
|---|---|---|---|
| `dispatcharr` | Dispatcharr, manages your IPTV lists and TV guides and serves them to Plex, Jellyfin, Emby and IPTV players | own HTTPS port | Needs nginx; PostgreSQL and Redis; about 1.5 GB of free memory to build |
| `emby` | Emby, a media server for your movies, shows and music | `/emby/` | Cannot run with Jellyfin; give it your library with `box media-access emby <folder>` |
| `jellyfin` | Jellyfin, a free media server for your movies, shows and music | `/jellyfin/` | Cannot run with Emby; give it your library with `box media-access jellyfin <folder>` |
| `navidrome` | Navidrome, a music server compatible with Subsonic apps | `/navidrome/` | Uses FFmpeg when installed; admin is the master |
| `plex` | Plex, a media server with apps for every device | port 32400 (`http://<your server>:32400/web`) | Claim the server at the first login (or `PLEX_CLAIM`); give it your library with `box media-access plex <folder>` |
| `superstation` | Superstation IPTV, plays your IPTV lists in the browser, with a TV guide, recordings and a profile per person | own HTTPS port | |

## Media Requests

| App | What it is | Web address | Notes |
|---|---|---|---|
| `jfago` | jfa-go, invitations and user management for Jellyfin and Emby | `/jfa-go/` | Needs Jellyfin or Emby; its first setup is done through an SSH tunnel (`ssh -L 8056:127.0.0.1:8056`) |
| `ombi` | Ombi, lets your users request movies and shows | `/ombi/` | Admin is the master |
| `requestrr` | Requestrr, a Discord bot: your server's members request movies, series and music | `/requestrr/` | Its own login only, no site password |
| `seerr` | Seerr, lets your Plex, Jellyfin and Emby users discover and request movies and series | own HTTPS port | Needs nginx; about 2.5 GB of free memory to build |

## Usenet

| App | What it is | Web address | Notes |
|---|---|---|---|
| `nzbget` | NZBGet, an efficient Usenet downloader | `/nzbget/` | One per user |
| `sabnzbd` | SABnzbd, a Usenet downloader | `/sabnzbd/` | Its own login (the master's) |

## File Management

| App | What it is | Web address | Notes |
|---|---|---|---|
| `btsync` | Resilio Sync, peer-to-peer file synchronisation | port 8888 (`https://<your server>:8888`) | Self-signed certificate: accept the browser warning; the master's login |
| `filebrowserquantum` | FileBrowser Quantum, a web file manager for your home folder, with search and previews | `/filebrowserquantum/` | Replaces File Browser |
| `nextcloud` | Nextcloud, self-hosted file sync and collaboration | `/nextcloud/` | Needs nginx; uses MariaDB; the master is its admin |
| `rclone` | rclone, syncs and mounts cloud storage | none | |
| `syncthing` | Syncthing, continuous peer-to-peer file sync | `/syncthing/` | |
| `transfersh` | transfer.sh, share files through a link, uploaded from the command line | `/transfersh/` | Needs nginx |
| `vsftpd` | vsftpd, an FTP server over TLS | FTP, port 21 | Use an FTP client with your swizzin login |

## Communication

| App | What it is | Web address | Notes |
|---|---|---|---|
| `gotify` | Gotify, push notifications to your phone, sent by your scripts and apps | `/gotify/` | |
| `lounge` | The Lounge, an always-on web IRC client | `/irc/` | One per user |
| `notifiarr` | Notifiarr, sends your *arr, Plex and download client notifications to Discord through notifiarr.com | `/notifiarr/` | Needs a notifiarr.com API key |
| `quassel` | Quassel, a distributed IRC client core | port 4242 | Use a Quassel client |
| `znc` | ZNC, an IRC bouncer | its own port, asked at install | Use an IRC client |

## Monitoring

| App | What it is | Web address | Notes |
|---|---|---|---|
| `librespeed` | LibreSpeed, a speed test between your browser and the server | `/librespeed/` | Needs nginx |
| `netdata` | Netdata, real-time performance monitoring | `/netdata/` | No login of its own: without nginx it is open to anyone |
| `netronome` | Netronome, network speed tests and monitoring | `/netronome/` | One per user |
| `panel` | The original swizzin web panel | `/` | Needs nginx |
| `swizdash` | swizdash, the web dashboard of this fork | own HTTPS port (8444 unless taken) | Needs nginx; see [The dashboard](Dashboard) |
| `tautulli` | Tautulli, statistics and history for Plex | `/tautulli/` | Needs Plex to be useful |
| `uptimekuma` | Uptime Kuma, checks that your sites and services answer, and alerts you when one goes down | own HTTPS port | |

## Remote Access

| App | What it is | Web address | Notes |
|---|---|---|---|
| `shellinabox` | Shell In A Box, an SSH terminal in the browser | `/shell/` | |
| `tailscale` | Tailscale, a mesh VPN: your devices reach the server through your tailnet, without opening a port | none | Joins with `TAILSCALE_AUTHKEY`, or run `tailscale up --reset --accept-dns=false` over SSH |
| `webmin` | Webmin, web administration of the server | `/webmin/` | Any account with sudo can log in |
| `wireguard` | WireGuard, a fast and modern VPN | none | One configuration per user |
| `x2go` | X2Go, a remote desktop over SSH | none | Use an X2Go client |

## Readers

| App | What it is | Web address | Notes |
|---|---|---|---|
| `calibre` | Calibre, ebook library management tools | none | Needed by Calibre Content Server and Calibre-Web |
| `calibrecs` | Calibre Content Server, serves your Calibre library over the web | `/calibrecs/` | Needs `calibre`; its own login |
| `calibreweb` | Calibre-Web, a web reader and manager for a Calibre library | `/calibreweb/` | Needs `calibre` |
| `kavita` | Kavita, a library and web reader for books, comics and manga | `/kavita/` | |
| `komga` | Komga, a server and web reader for comics, manga and books | `/komga/` | Java |

## Utilities

| App | What it is | Web address | Notes |
|---|---|---|---|
| `duckdns` | DuckDNS, keeps a free DuckDNS hostname pointed at the server | none | Needs a DuckDNS token |
| `ffmpeg` | FFmpeg, audio and video conversion tools | none | Cannot be removed while ruTorrent, Navidrome, Dispatcharr, Superstation or Bazarr is installed |
| `letsencrypt` | Let's Encrypt, a free TLS certificate for your domain | none | Needs a real domain name pointed at the server |
| `nginx` | nginx, the web server in front of every app | your site, `https://<your server>/` | Many apps need it; see `box remove nginx` in [The box command](The-box-command) |
| `organizr` | Organizr, a tabbed homepage for your services | `/organizr/` | Needs nginx; once its setup is done, `box adduser` gives each user an Organizr account |
| `quota` | Disk quotas per user | none | On `/` or `/home` (ext4) |

## No longer installed

`filebrowser` (File Browser, archived upstream: use `filebrowserquantum`), `rapidleech` and `xmrig` can no longer be installed. On a server that still has one, `box remove <name>` removes it.
