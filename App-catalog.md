# App catalog

Every app `box` can install, grouped as in the [dashboard](Dashboard). Each app links to its project page; the name under it is the one to give `box`: `box install <name>`, `box remove <name>`. `box list` prints the same list on the server.

**Web address**

- `/<path>/`: a page of your main site, behind nginx: `https://<your server>/<path>/`. The site asks for your swizzin login first.
- **own HTTPS port**: the app has an HTTPS port of its own, printed at the end of the install.
- a port number: the app listens on that port itself, without nginx.
- **none**: no web page (a command-line tool, a service or a VPN).

Without nginx, most `/<path>/` apps move to a port of their own, printed by the install. Apps marked **needs nginx** cannot run without it. swizzin runs on amd64 and arm64; an app limited to one of them says so.

**Users**: who can use the app.

- **Every user, own instance**: each swizzin user gets their own copy of the app, set up by `box adduser` and removed by `box deluser`.
- **Every user, own account**: one copy of the app, where each user logs in with their own swizzin login and sees their own things.
- **Every user**, **every user, own login**: a tool any user can use, with their own login where it has one.
- **Master**: one copy, for the master only. Apps with their own user management (Plex, Jellyfin, Emby, Nextcloud, Seerr…) can still give other people accounts from inside the app.
- **Master, or the owner chosen at install**: the master by default, or another swizzin user named before the install (`SONARR_OWNER=<user> box install sonarr`; `RADARR_OWNER`, `LIDARR_OWNER`, `PROWLARR_OWNER`, `mylar_owner`, `CALIBRE_LIBRARY_USER`).
- **Server (root)**: part of the server itself, managed by root.

## Download Clients

| App | What it is | Web address | Users | Notes |
|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/deluge.png" alt="" width="20">&nbsp;[**Deluge**](https://github.com/deluge-torrent/deluge)<br>`deluge` | A lightweight BitTorrent client | `/deluge/` | Every user, own instance | Asks which version |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/flood.png" alt="" width="20">&nbsp;[**Flood**](https://github.com/jesec/flood)<br>`flood` | A modern web interface for rTorrent, qBittorrent and Transmission | `/flood/` | Every user, own instance | Needs a torrent client |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/qbittorrent.png" alt="" width="20">&nbsp;[**qBittorrent**](https://github.com/qbittorrent/qBittorrent)<br>`qbittorrent` | A full-featured BitTorrent client | `/qbittorrent/` | Every user, own instance | Asks which version |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/qui.png" alt="" width="20">&nbsp;[**qui**](https://github.com/autobrr/qui)<br>`qui` | A fast web interface for several qBittorrent instances | `/qui/` | Every user, own instance | |
| [**rTorrent**](https://github.com/rakshasa/rtorrent)<br>`rtorrent` | A fast command-line BitTorrent client | none | Every user, own instance | Asks which version (0.15 or 0.16); use ruTorrent or Flood as its web interface |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/rutorrent.png" alt="" width="20">&nbsp;[**ruTorrent**](https://github.com/Novik/ruTorrent)<br>`rutorrent` | The web interface for rTorrent | `/rutorrent/` | Every user, own rTorrent | Needs nginx and rTorrent; plugins and themes with `box rtx` |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/transmission.png" alt="" width="20">&nbsp;[**Transmission**](https://github.com/transmission/transmission)<br>`transmission` | A simple and light BitTorrent client | `/transmission/` | Every user, own instance | On Ubuntu, asks Ubuntu's package or the Transmission PPA |

With nginx, what each torrent client downloaded can also be browsed and downloaded at `/rtorrent.downloads/` (with ruTorrent), `/qbittorrent.downloads/`, `/deluge.downloads/` and `/transmission.downloads/`.

## Media Management

| App | What it is | Web address | Users | Notes |
|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/bazarr.png" alt="" width="20">&nbsp;[**Bazarr**](https://github.com/morpheus65535/bazarr)<br>`bazarr` | A subtitle manager for Sonarr and Radarr | `/bazarr/` | Master | Links to Sonarr and Radarr when installed; its own login (the master's) |
| [**Decluttarr**](https://github.com/ManiMatter/decluttarr)<br>`decluttarr` | Removes stalled and failed downloads from the Sonarr, Radarr, Lidarr and Sportarr queues | none | Master | Needs one of those apps; starts in test run (removes nothing until you change it) |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/lidarr.png" alt="" width="20">&nbsp;[**Lidarr**](https://github.com/Lidarr/Lidarr)<br>`lidarr` | A music collection manager for Usenet and BitTorrent | `/lidarr/` | Master, or the owner chosen at install | Updates itself from its own page; its own login |
| <img src="https://raw.githubusercontent.com/selfhst/icons/main/png/listenarr.png" alt="" width="20">&nbsp;[**Listenarr**](https://github.com/Listenarrs/Listenarr)<br>`listenarr` | An audiobook manager with Audible metadata (beta) | own HTTPS port | Master | Amd64 only |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/maintainerr.png" alt="" width="20">&nbsp;[**Maintainerr**](https://github.com/maintainerr/Maintainerr)<br>`maintainerr` | Rules that find unwatched or old media in Plex, Jellyfin and Emby and remove it through Sonarr and Radarr | `/maintainerr/` | Master | Needs nginx; no login of its own, the site password protects it; about 2.5 GB of free memory to build |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/medusa.png" alt="" width="20">&nbsp;[**Medusa**](https://github.com/pymedusa/Medusa)<br>`medusa` | A TV show manager | `/medusa/` | Master | Cannot run with SickChill or SickGear; its own login |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/mylar.png" alt="" width="20">&nbsp;[**Mylar**](https://github.com/MylarComics/mylar3)<br>`mylar` | A comic book downloader | `/mylar/` | Master, or the owner chosen at install | Its own login |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/radarr.png" alt="" width="20">&nbsp;[**Radarr**](https://github.com/Radarr/Radarr)<br>`radarr` | A movie collection manager for Usenet and BitTorrent | `/radarr/` | Master, or the owner chosen at install | Updates itself from its own page; its own login |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/shinkro.png" alt="" width="20">&nbsp;[**shinkro**](https://github.com/shinkro/shinkro)<br>`shinkro` | Syncs Plex watch status with MyAnimeList | `/shinkro/` | Every user, own instance | |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/sickchill.png" alt="" width="20">&nbsp;[**SickChill**](https://github.com/SickChill/SickChill)<br>`sickchill` | A TV show manager | `/sickchill/` | Master | Cannot run with Medusa or SickGear; its own login |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/sickgear.png" alt="" width="20">&nbsp;[**SickGear**](https://github.com/SickGear/SickGear)<br>`sickgear` | A TV show manager | `/sickgear/` | Master | Cannot run with Medusa or SickChill; its own login |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/sonarr.png" alt="" width="20">&nbsp;[**Sonarr**](https://github.com/Sonarr/Sonarr)<br>`sonarr` | A TV show manager for Usenet and BitTorrent | `/sonarr/` | Master, or the owner chosen at install | Updates itself from its own page; its own login |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/sportarr.png" alt="" width="20">&nbsp;[**Sportarr**](https://github.com/Sportarr/Sportarr)<br>`sportarr` | A sports event manager in the style of Sonarr | `/sportarr/` | Master | Its own login (the master's) |

## Indexers

| App | What it is | Web address | Users | Notes |
|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/autobrr.png" alt="" width="20">&nbsp;[**autobrr**](https://github.com/autobrr/autobrr)<br>`autobrr` | Watches IRC announce channels and sends releases to your clients | `/autobrr/` | Every user, own instance | |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/jackett.png" alt="" width="20">&nbsp;[**Jackett**](https://github.com/Jackett/Jackett)<br>`jackett` | Turns tracker searches into a Torznab API | `/jackett/` | Master | Its admin password is the master's |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/nzbhydra2.png" alt="" width="20">&nbsp;[**NZBHydra 2**](https://github.com/theotherp/nzbhydra2)<br>`nzbhydra` | Meta search across Usenet indexers and trackers | `/nzbhydra/` | Master | Java; its own login (the master's) |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/prowlarr.png" alt="" width="20">&nbsp;[**Prowlarr**](https://github.com/Prowlarr/Prowlarr)<br>`prowlarr` | The indexer manager for the *arr apps | `/prowlarr/` | Master, or the owner chosen at install | Updates itself from its own page; its own login |

## Media Servers

| App | What it is | Web address | Users | Notes |
|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/dispatcharr.png" alt="" width="20">&nbsp;[**Dispatcharr**](https://github.com/Dispatcharr/Dispatcharr)<br>`dispatcharr` | Manages your IPTV lists and TV guides and serves them to Plex, Jellyfin, Emby and IPTV players | own HTTPS port | Master | Needs nginx; PostgreSQL and Redis; about 1.5 GB of free memory to build |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/emby.png" alt="" width="20">&nbsp;[**Emby**](https://emby.media/)<br>`emby` | A media server for your movies, shows and music | `/emby/` | Master | Cannot run with Jellyfin; give it your library with `box media-access emby <folder>` |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/jellyfin.png" alt="" width="20">&nbsp;[**Jellyfin**](https://github.com/jellyfin/jellyfin)<br>`jellyfin` | A free media server for your movies, shows and music | `/jellyfin/` | Master | Cannot run with Emby; give it your library with `box media-access jellyfin <folder>` |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/navidrome.png" alt="" width="20">&nbsp;[**Navidrome**](https://github.com/navidrome/navidrome)<br>`navidrome` | A music server compatible with Subsonic apps | `/navidrome/` | Master | Uses FFmpeg when installed; admin is the master |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/plex.png" alt="" width="20">&nbsp;[**Plex**](https://www.plex.tv/)<br>`plex` | A media server with apps for every device | port 32400 (`http://<your server>:32400/web`) | Master | Claim the server at the first login (or `PLEX_CLAIM`); give it your library with `box media-access plex <folder>` |
| [**Superstation IPTV**](https://github.com/austin-72/superstation-iptv)<br>`superstation` | Plays your IPTV lists in the browser, with a TV guide, recordings and a profile per person | own HTTPS port | Master | |

## Media Requests

| App | What it is | Web address | Users | Notes |
|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/selfhst/icons/main/png/jfa-go.png" alt="" width="20">&nbsp;[**jfa-go**](https://github.com/hrfee/jfa-go)<br>`jfago` | Invitations and user management for Jellyfin and Emby | `/jfa-go/` | Master | Needs Jellyfin or Emby; its first setup is done through an SSH tunnel (`ssh -L 8056:127.0.0.1:8056`) |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/ombi.png" alt="" width="20">&nbsp;[**Ombi**](https://github.com/Ombi-app/Ombi)<br>`ombi` | Lets your users request movies and shows | `/ombi/` | Master | Admin is the master |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/requestrr.png" alt="" width="20">&nbsp;[**Requestrr**](https://github.com/thomst08/requestrr)<br>`requestrr` | A Discord bot: your server's members request movies, series and music | `/requestrr/` | Master | Its own login only, no site password |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/seerr.png" alt="" width="20">&nbsp;[**Seerr**](https://github.com/seerr-team/seerr)<br>`seerr` | Lets your Plex, Jellyfin and Emby users discover and request movies and series | own HTTPS port | Master | Needs nginx; about 2.5 GB of free memory to build |

## Usenet

| App | What it is | Web address | Users | Notes |
|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/nzbget.png" alt="" width="20">&nbsp;[**NZBGet**](https://github.com/nzbgetcom/nzbget)<br>`nzbget` | An efficient Usenet downloader | `/nzbget/` | Every user, own instance | Each user's NZBGet has its own random password, which nginx sends for you after the site password |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/sabnzbd.png" alt="" width="20">&nbsp;[**SABnzbd**](https://github.com/sabnzbd/sabnzbd)<br>`sabnzbd` | A Usenet downloader | `/sabnzbd/` | Master | Its own login (the master's), asked after the site password |

## File Management

| App | What it is | Web address | Users | Notes |
|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/selfhst/icons/main/png/resilio-sync.png" alt="" width="20">&nbsp;[**Resilio Sync**](https://www.resilio.com/sync/)<br>`btsync` | Peer-to-peer file synchronisation | port 8888 (`https://<your server>:8888`) | Master | Self-signed certificate: accept the browser warning; the master's login |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/filebrowser-quantum.png" alt="" width="20">&nbsp;[**FileBrowser Quantum**](https://github.com/gtsteffaniak/filebrowser)<br>`filebrowserquantum` | A web file manager for your home folder, with search and previews | `/filebrowserquantum/` | Master | Replaces File Browser |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/nextcloud.png" alt="" width="20">&nbsp;[**Nextcloud**](https://github.com/nextcloud/server)<br>`nextcloud` | Self-hosted file sync and collaboration | `/nextcloud/` | Master | Needs nginx; uses MariaDB; the master is its admin |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/rclone.png" alt="" width="20">&nbsp;[**rclone**](https://github.com/rclone/rclone)<br>`rclone` | Syncs and mounts cloud storage | none | Every user, own mount (enabled by hand) | |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/syncthing.png" alt="" width="20">&nbsp;[**Syncthing**](https://github.com/syncthing/syncthing)<br>`syncthing` | Continuous peer-to-peer file sync | `/syncthing/` | Master | |
| [**transfer.sh**](https://github.com/dutchcoders/transfer.sh)<br>`transfersh` | Share files through a link, uploaded from the command line | `/transfersh/` | Master | Needs nginx |
| [**vsftpd**](https://security.appspot.com/vsftpd.html)<br>`vsftpd` | An FTP server over TLS | FTP, port 21 | Every user, own login | Use an FTP client with your swizzin login |

## Communication

| App | What it is | Web address | Users | Notes |
|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/gotify.png" alt="" width="20">&nbsp;[**Gotify**](https://github.com/gotify/server)<br>`gotify` | Push notifications to your phone, sent by your scripts and apps | `/gotify/` | Master | |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/thelounge.png" alt="" width="20">&nbsp;[**The Lounge**](https://github.com/thelounge/thelounge)<br>`lounge` | An always-on web IRC client | `/irc/` | Every user, own account | |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/notifiarr.png" alt="" width="20">&nbsp;[**Notifiarr**](https://github.com/Notifiarr/notifiarr)<br>`notifiarr` | Sends your *arr, Plex and download client notifications to Discord through notifiarr.com | `/notifiarr/` | Master | Needs a notifiarr.com API key |
| [**Quassel**](https://github.com/quassel/quassel)<br>`quassel` | A distributed IRC client core | port 4242 | Master | Use a Quassel client |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/znc.png" alt="" width="20">&nbsp;[**ZNC**](https://github.com/znc/znc)<br>`znc` | An IRC bouncer | its own port, asked at install | Master | Use an IRC client |

## Monitoring

| App | What it is | Web address | Users | Notes |
|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/librespeed.png" alt="" width="20">&nbsp;[**LibreSpeed**](https://github.com/librespeed/speedtest)<br>`librespeed` | A speed test between your browser and the server | `/librespeed/` | Every user | Needs nginx |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/netdata.png" alt="" width="20">&nbsp;[**Netdata**](https://github.com/netdata/netdata)<br>`netdata` | Real-time performance monitoring | `/netdata/` | Master | No login of its own: without nginx it is open to anyone |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/netronome.png" alt="" width="20">&nbsp;[**Netronome**](https://github.com/autobrr/netronome)<br>`netronome` | Network speed tests and monitoring | `/netronome/` | Every user, own instance | |
| <img src="https://raw.githubusercontent.com/3z3qu13l/swizzin-dashboard/main/web/public/favicon.svg" alt="" width="20">&nbsp;[**swizdash**](https://github.com/3z3qu13l/swizzin-dashboard)<br>`swizdash` | The web dashboard of this fork; every user logs in, the master manages the server | own HTTPS port (8444 unless taken) | Every user, own account | Needs nginx; see [The dashboard](Dashboard) |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/tautulli.png" alt="" width="20">&nbsp;[**Tautulli**](https://github.com/Tautulli/Tautulli)<br>`tautulli` | Statistics and history for Plex | `/tautulli/` | Master | Needs Plex to be useful |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/uptime-kuma.png" alt="" width="20">&nbsp;[**Uptime Kuma**](https://github.com/louislam/uptime-kuma)<br>`uptimekuma` | Checks that your sites and services answer, and alerts you when one goes down | own HTTPS port | Master | |

## Remote Access

| App | What it is | Web address | Users | Notes |
|---|---|---|---|---|
| [**Shell In A Box**](https://github.com/shellinabox/shellinabox)<br>`shellinabox` | An SSH terminal in the browser | `/shell/` | Master | |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/tailscale.png" alt="" width="20">&nbsp;[**Tailscale**](https://github.com/tailscale/tailscale)<br>`tailscale` | A mesh VPN: your devices reach the server through your tailnet, without opening a port | none | Server (root) | Joins with `TAILSCALE_AUTHKEY`, or run `tailscale up --reset --accept-dns=false` over SSH |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/webmin.png" alt="" width="20">&nbsp;[**Webmin**](https://github.com/webmin/webmin)<br>`webmin` | Web administration of the server | `/webmin/` | Master | Any account with sudo can log in |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/wireguard.png" alt="" width="20">&nbsp;[**WireGuard**](https://www.wireguard.com/)<br>`wireguard` | A fast and modern VPN | none | Every user, own instance | One configuration per user |
| [**X2Go**](https://wiki.x2go.org/)<br>`x2go` | A remote desktop over SSH | none | Every user, own login | Use an X2Go client |

## Readers

| App | What it is | Web address | Users | Notes |
|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/calibre.png" alt="" width="20">&nbsp;[**Calibre**](https://github.com/kovidgoyal/calibre)<br>`calibre` | Ebook library management tools | none | Master, or the owner chosen at install | Needed by Calibre Content Server and Calibre-Web |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/calibre.png" alt="" width="20">&nbsp;[**Calibre Content Server**](https://github.com/kovidgoyal/calibre)<br>`calibrecs` | Serves your Calibre library over the web | `/calibrecs/` | Master, or the owner chosen at install | Needs `calibre`; its own login |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/calibre-web.png" alt="" width="20">&nbsp;[**Calibre-Web**](https://github.com/janeczku/calibre-web)<br>`calibreweb` | A web reader and manager for a Calibre library | `/calibreweb/` | Master, or the owner chosen at install | Needs `calibre` |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/kavita.png" alt="" width="20">&nbsp;[**Kavita**](https://github.com/Kareadita/Kavita)<br>`kavita` | A library and web reader for books, comics and manga | `/kavita/` | Master | |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/komga.png" alt="" width="20">&nbsp;[**Komga**](https://github.com/gotson/komga)<br>`komga` | A server and web reader for comics, manga and books | `/komga/` | Master | Java |

## Utilities

| App | What it is | Web address | Users | Notes |
|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/duckdns.png" alt="" width="20">&nbsp;[**DuckDNS**](https://www.duckdns.org/)<br>`duckdns` | Keeps a free DuckDNS hostname pointed at the server | none | Server (root) | Needs a DuckDNS token |
| [**FFmpeg**](https://ffmpeg.org/)<br>`ffmpeg` | Audio and video conversion tools | none | Every user | Cannot be removed while ruTorrent, Navidrome, Dispatcharr, Superstation or Bazarr is installed |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/lets-encrypt.png" alt="" width="20">&nbsp;[**Let's Encrypt**](https://letsencrypt.org/)<br>`letsencrypt` | A free TLS certificate for your domain | none | Server (root) | Needs a real domain name pointed at the server |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/nginx.png" alt="" width="20">&nbsp;[**nginx**](https://nginx.org/)<br>`nginx` | The web server in front of every app | your site, `https://<your server>/` | Server (root) | Many apps need it; see `box remove nginx` in [The box commands](The-box-commands) |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/organizr.png" alt="" width="20">&nbsp;[**Organizr**](https://github.com/causefx/Organizr)<br>`organizr` | A tabbed homepage for your services | `/organizr/` | Every user, own account | Needs nginx; once its setup is done, `box adduser` gives each user an Organizr account |
| [**Quota**](https://sourceforge.net/projects/linuxquota/)<br>`quota` | Disk quotas per user | none | Server (root) | On `/` or `/home` (ext4) |

---

App icons from [Dashboard Icons](https://github.com/homarr-labs/dashboard-icons) (Apache-2.0) and [selfh.st/icons](https://github.com/selfhst/icons) (CC BY 4.0). Logos are trademarks of their owners.
