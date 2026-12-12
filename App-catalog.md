# App catalog

Every app `box` can install, grouped as in the [dashboard](Dashboard). Each app links to its project page; the name under it is the one to give `box`: `box install <name>`, `box remove <name>`. `box list` prints the same list on the server.

**Web address**

- `/<path>/`: a page of your main site, behind nginx: `https://<your server>/<path>/`. The site asks for your swizzin login first.
- **own HTTPS port**: the app has an HTTPS port of its own, printed at the end of the install.
- a port number: the app listens on that port itself, without nginx.
- **none**: no web page (a command-line tool, a service or a VPN).

Without nginx, most `/<path>/` apps move to a port of their own, printed by the install. Apps marked **needs nginx** cannot run without it. swizzin runs on amd64 and arm64; an app limited to one of them says so. **One per user**: each swizzin user gets their own instance, set up by `box adduser` and removed by `box deluser`.

## Download Clients

| | App | What it is | Web address | Notes |
|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/deluge.png" alt="" width="28" height="28"> | [**Deluge**](https://github.com/deluge-torrent/deluge)<br>`deluge` | A lightweight BitTorrent client | `/deluge/` | Asks which version; one per user |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/flood.png" alt="" width="28" height="28"> | [**Flood**](https://github.com/jesec/flood)<br>`flood` | A modern web interface for rTorrent, qBittorrent and Transmission | `/flood/` | Needs a torrent client; one per user, with the user's swizzin login |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/qbittorrent.png" alt="" width="28" height="28"> | [**qBittorrent**](https://github.com/qbittorrent/qBittorrent)<br>`qbittorrent` | A full-featured BitTorrent client | `/qbittorrent/` | Asks which version; one per user |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/qui.png" alt="" width="28" height="28"> | [**qui**](https://github.com/autobrr/qui)<br>`qui` | A fast web interface for several qBittorrent instances | `/qui/` | One per user |
|  | [**rTorrent**](https://github.com/rakshasa/rtorrent)<br>`rtorrent` | A fast command-line BitTorrent client | none | Asks which version (0.15 or 0.16); one per user; use ruTorrent or Flood as its web interface |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/rutorrent.png" alt="" width="28" height="28"> | [**ruTorrent**](https://github.com/Novik/ruTorrent)<br>`rutorrent` | The web interface for rTorrent | `/rutorrent/` | Needs nginx and rTorrent; plugins and themes with `box rtx` |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/transmission.png" alt="" width="28" height="28"> | [**Transmission**](https://github.com/transmission/transmission)<br>`transmission` | A simple and light BitTorrent client | `/transmission/` | One per user; on Ubuntu, asks Ubuntu's package or the Transmission PPA |

With nginx, what each torrent client downloaded can also be browsed and downloaded at `/rtorrent.downloads/` (with ruTorrent), `/qbittorrent.downloads/`, `/deluge.downloads/` and `/transmission.downloads/`.

## Media Management

| | App | What it is | Web address | Notes |
|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/bazarr.png" alt="" width="28" height="28"> | [**Bazarr**](https://github.com/morpheus65535/bazarr)<br>`bazarr` | A subtitle manager for Sonarr and Radarr | `/bazarr/` | Links to Sonarr and Radarr when installed; its own login (the master's) |
|  | [**Decluttarr**](https://github.com/ManiMatter/decluttarr)<br>`decluttarr` | Removes stalled and failed downloads from the Sonarr, Radarr, Lidarr and Sportarr queues | none | Needs one of those apps; starts in test run (removes nothing until you change it) |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/lidarr.png" alt="" width="28" height="28"> | [**Lidarr**](https://github.com/Lidarr/Lidarr)<br>`lidarr` | A music collection manager for Usenet and BitTorrent | `/lidarr/` | Updates itself from its own page; its own login |
| <img src="https://raw.githubusercontent.com/selfhst/icons/main/png/listenarr.png" alt="" width="28" height="28"> | [**Listenarr**](https://github.com/Listenarrs/Listenarr)<br>`listenarr` | An audiobook manager with Audible metadata (beta) | own HTTPS port | amd64 only |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/maintainerr.png" alt="" width="28" height="28"> | [**Maintainerr**](https://github.com/maintainerr/Maintainerr)<br>`maintainerr` | Rules that find unwatched or old media in Plex, Jellyfin and Emby and remove it through Sonarr and Radarr | `/maintainerr/` | Needs nginx; no login of its own, the site password protects it; about 2.5 GB of free memory to build |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/medusa.png" alt="" width="28" height="28"> | [**Medusa**](https://github.com/pymedusa/Medusa)<br>`medusa` | A TV show manager | `/medusa/` | Cannot run with SickChill or SickGear; its own login |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/mylar.png" alt="" width="28" height="28"> | [**Mylar**](https://github.com/MylarComics/mylar3)<br>`mylar` | A comic book downloader | `/mylar/` | Its own login |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/radarr.png" alt="" width="28" height="28"> | [**Radarr**](https://github.com/Radarr/Radarr)<br>`radarr` | A movie collection manager for Usenet and BitTorrent | `/radarr/` | Updates itself from its own page; its own login |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/shinkro.png" alt="" width="28" height="28"> | [**shinkro**](https://github.com/shinkro/shinkro)<br>`shinkro` | Syncs Plex watch status with MyAnimeList | `/shinkro/` | One per user |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/sickchill.png" alt="" width="28" height="28"> | [**SickChill**](https://github.com/SickChill/SickChill)<br>`sickchill` | A TV show manager | `/sickchill/` | Cannot run with Medusa or SickGear; its own login |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/sickgear.png" alt="" width="28" height="28"> | [**SickGear**](https://github.com/SickGear/SickGear)<br>`sickgear` | A TV show manager | `/sickgear/` | Cannot run with Medusa or SickChill; its own login |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/sonarr.png" alt="" width="28" height="28"> | [**Sonarr**](https://github.com/Sonarr/Sonarr)<br>`sonarr` | A TV show manager for Usenet and BitTorrent | `/sonarr/` | Updates itself from its own page; its own login |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/sportarr.png" alt="" width="28" height="28"> | [**Sportarr**](https://github.com/Sportarr/Sportarr)<br>`sportarr` | A sports event manager in the style of Sonarr | `/sportarr/` | Its own login (the master's) |

## Indexers

| | App | What it is | Web address | Notes |
|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/autobrr.png" alt="" width="28" height="28"> | [**autobrr**](https://github.com/autobrr/autobrr)<br>`autobrr` | Watches IRC announce channels and sends releases to your clients | `/autobrr/` | One per user |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/jackett.png" alt="" width="28" height="28"> | [**Jackett**](https://github.com/Jackett/Jackett)<br>`jackett` | Turns tracker searches into a Torznab API | `/jackett/` | Its admin password is the master's |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/nzbhydra2.png" alt="" width="28" height="28"> | [**NZBHydra 2**](https://github.com/theotherp/nzbhydra2)<br>`nzbhydra` | Meta search across Usenet indexers and trackers | `/nzbhydra/` | Java; its own login (the master's) |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/prowlarr.png" alt="" width="28" height="28"> | [**Prowlarr**](https://github.com/Prowlarr/Prowlarr)<br>`prowlarr` | The indexer manager for the *arr apps | `/prowlarr/` | Updates itself from its own page; its own login |

## Media Servers

| | App | What it is | Web address | Notes |
|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/dispatcharr.png" alt="" width="28" height="28"> | [**Dispatcharr**](https://github.com/Dispatcharr/Dispatcharr)<br>`dispatcharr` | Manages your IPTV lists and TV guides and serves them to Plex, Jellyfin, Emby and IPTV players | own HTTPS port | Needs nginx; PostgreSQL and Redis; about 1.5 GB of free memory to build |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/emby.png" alt="" width="28" height="28"> | [**Emby**](https://emby.media/)<br>`emby` | A media server for your movies, shows and music | `/emby/` | Cannot run with Jellyfin; give it your library with `box media-access emby <folder>` |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/jellyfin.png" alt="" width="28" height="28"> | [**Jellyfin**](https://github.com/jellyfin/jellyfin)<br>`jellyfin` | A free media server for your movies, shows and music | `/jellyfin/` | Cannot run with Emby; give it your library with `box media-access jellyfin <folder>` |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/navidrome.png" alt="" width="28" height="28"> | [**Navidrome**](https://github.com/navidrome/navidrome)<br>`navidrome` | A music server compatible with Subsonic apps | `/navidrome/` | Uses FFmpeg when installed; admin is the master |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/plex.png" alt="" width="28" height="28"> | [**Plex**](https://www.plex.tv/)<br>`plex` | A media server with apps for every device | port 32400 (`http://<your server>:32400/web`) | Claim the server at the first login (or `PLEX_CLAIM`); give it your library with `box media-access plex <folder>` |
|  | [**Superstation IPTV**](https://github.com/austin-72/superstation-iptv)<br>`superstation` | Plays your IPTV lists in the browser, with a TV guide, recordings and a profile per person | own HTTPS port |  |

## Media Requests

| | App | What it is | Web address | Notes |
|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/selfhst/icons/main/png/jfa-go.png" alt="" width="28" height="28"> | [**jfa-go**](https://github.com/hrfee/jfa-go)<br>`jfago` | Invitations and user management for Jellyfin and Emby | `/jfa-go/` | Needs Jellyfin or Emby; its first setup is done through an SSH tunnel (`ssh -L 8056:127.0.0.1:8056`) |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/ombi.png" alt="" width="28" height="28"> | [**Ombi**](https://github.com/Ombi-app/Ombi)<br>`ombi` | Lets your users request movies and shows | `/ombi/` | Admin is the master |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/requestrr.png" alt="" width="28" height="28"> | [**Requestrr**](https://github.com/thomst08/requestrr)<br>`requestrr` | A Discord bot: your server's members request movies, series and music | `/requestrr/` | Its own login only, no site password |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/seerr.png" alt="" width="28" height="28"> | [**Seerr**](https://github.com/seerr-team/seerr)<br>`seerr` | Lets your Plex, Jellyfin and Emby users discover and request movies and series | own HTTPS port | Needs nginx; about 2.5 GB of free memory to build |

## Usenet

| | App | What it is | Web address | Notes |
|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/nzbget.png" alt="" width="28" height="28"> | [**NZBGet**](https://github.com/nzbgetcom/nzbget)<br>`nzbget` | An efficient Usenet downloader | `/nzbget/` | One per user |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/sabnzbd.png" alt="" width="28" height="28"> | [**SABnzbd**](https://github.com/sabnzbd/sabnzbd)<br>`sabnzbd` | A Usenet downloader | `/sabnzbd/` | Its own login (the master's) |

## File Management

| | App | What it is | Web address | Notes |
|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/selfhst/icons/main/png/resilio-sync.png" alt="" width="28" height="28"> | [**Resilio Sync**](https://www.resilio.com/sync/)<br>`btsync` | Peer-to-peer file synchronisation | port 8888 (`https://<your server>:8888`) | Self-signed certificate: accept the browser warning; the master's login |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/filebrowser-quantum.png" alt="" width="28" height="28"> | [**FileBrowser Quantum**](https://github.com/gtsteffaniak/filebrowser)<br>`filebrowserquantum` | A web file manager for your home folder, with search and previews | `/filebrowserquantum/` | Replaces File Browser |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/nextcloud.png" alt="" width="28" height="28"> | [**Nextcloud**](https://github.com/nextcloud/server)<br>`nextcloud` | Self-hosted file sync and collaboration | `/nextcloud/` | Needs nginx; uses MariaDB; the master is its admin |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/rclone.png" alt="" width="28" height="28"> | [**rclone**](https://github.com/rclone/rclone)<br>`rclone` | Syncs and mounts cloud storage | none |  |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/syncthing.png" alt="" width="28" height="28"> | [**Syncthing**](https://github.com/syncthing/syncthing)<br>`syncthing` | Continuous peer-to-peer file sync | `/syncthing/` |  |
|  | [**transfer.sh**](https://github.com/dutchcoders/transfer.sh)<br>`transfersh` | Share files through a link, uploaded from the command line | `/transfersh/` | Needs nginx |
|  | [**vsftpd**](https://security.appspot.com/vsftpd.html)<br>`vsftpd` | An FTP server over TLS | FTP, port 21 | Use an FTP client with your swizzin login |

## Communication

| | App | What it is | Web address | Notes |
|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/gotify.png" alt="" width="28" height="28"> | [**Gotify**](https://github.com/gotify/server)<br>`gotify` | Push notifications to your phone, sent by your scripts and apps | `/gotify/` |  |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/thelounge.png" alt="" width="28" height="28"> | [**The Lounge**](https://github.com/thelounge/thelounge)<br>`lounge` | An always-on web IRC client | `/irc/` | One per user |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/notifiarr.png" alt="" width="28" height="28"> | [**Notifiarr**](https://github.com/Notifiarr/notifiarr)<br>`notifiarr` | Sends your *arr, Plex and download client notifications to Discord through notifiarr.com | `/notifiarr/` | Needs a notifiarr.com API key |
|  | [**Quassel**](https://github.com/quassel/quassel)<br>`quassel` | A distributed IRC client core | port 4242 | Use a Quassel client |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/znc.png" alt="" width="28" height="28"> | [**ZNC**](https://github.com/znc/znc)<br>`znc` | An IRC bouncer | its own port, asked at install | Use an IRC client |

## Monitoring

| | App | What it is | Web address | Notes |
|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/librespeed.png" alt="" width="28" height="28"> | [**LibreSpeed**](https://github.com/librespeed/speedtest)<br>`librespeed` | A speed test between your browser and the server | `/librespeed/` | Needs nginx |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/netdata.png" alt="" width="28" height="28"> | [**Netdata**](https://github.com/netdata/netdata)<br>`netdata` | Real-time performance monitoring | `/netdata/` | No login of its own: without nginx it is open to anyone |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/netronome.png" alt="" width="28" height="28"> | [**Netronome**](https://github.com/autobrr/netronome)<br>`netronome` | Network speed tests and monitoring | `/netronome/` | One per user |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/swizzin.png" alt="" width="28" height="28"> | [**swizzin panel**](https://github.com/swizzin/swizzin_dashboard)<br>`panel` | The original swizzin web panel | `/` | Needs nginx |
| <img src="https://raw.githubusercontent.com/3z3qu13l/swizzin-dashboard/main/web/public/favicon.svg" alt="" width="28" height="28"> | [**swizdash**](https://github.com/3z3qu13l/swizzin-dashboard)<br>`swizdash` | The web dashboard of this fork | own HTTPS port (8444 unless taken) | Needs nginx; see [The dashboard](Dashboard) |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/tautulli.png" alt="" width="28" height="28"> | [**Tautulli**](https://github.com/Tautulli/Tautulli)<br>`tautulli` | Statistics and history for Plex | `/tautulli/` | Needs Plex to be useful |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/uptime-kuma.png" alt="" width="28" height="28"> | [**Uptime Kuma**](https://github.com/louislam/uptime-kuma)<br>`uptimekuma` | Checks that your sites and services answer, and alerts you when one goes down | own HTTPS port |  |

## Remote Access

| | App | What it is | Web address | Notes |
|---|---|---|---|---|
|  | [**Shell In A Box**](https://github.com/shellinabox/shellinabox)<br>`shellinabox` | An SSH terminal in the browser | `/shell/` |  |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/tailscale.png" alt="" width="28" height="28"> | [**Tailscale**](https://github.com/tailscale/tailscale)<br>`tailscale` | A mesh VPN: your devices reach the server through your tailnet, without opening a port | none | Joins with `TAILSCALE_AUTHKEY`, or run `tailscale up --reset --accept-dns=false` over SSH |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/webmin.png" alt="" width="28" height="28"> | [**Webmin**](https://github.com/webmin/webmin)<br>`webmin` | Web administration of the server | `/webmin/` | Any account with sudo can log in |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/wireguard.png" alt="" width="28" height="28"> | [**WireGuard**](https://www.wireguard.com/)<br>`wireguard` | A fast and modern VPN | none | One configuration per user |
|  | [**X2Go**](https://wiki.x2go.org/)<br>`x2go` | A remote desktop over SSH | none | Use an X2Go client |

## Readers

| | App | What it is | Web address | Notes |
|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/calibre.png" alt="" width="28" height="28"> | [**Calibre**](https://github.com/kovidgoyal/calibre)<br>`calibre` | Ebook library management tools | none | Needed by Calibre Content Server and Calibre-Web |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/calibre.png" alt="" width="28" height="28"> | [**Calibre Content Server**](https://github.com/kovidgoyal/calibre)<br>`calibrecs` | Serves your Calibre library over the web | `/calibrecs/` | Needs `calibre`; its own login |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/calibre-web.png" alt="" width="28" height="28"> | [**Calibre-Web**](https://github.com/janeczku/calibre-web)<br>`calibreweb` | A web reader and manager for a Calibre library | `/calibreweb/` | Needs `calibre` |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/kavita.png" alt="" width="28" height="28"> | [**Kavita**](https://github.com/Kareadita/Kavita)<br>`kavita` | A library and web reader for books, comics and manga | `/kavita/` |  |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/komga.png" alt="" width="28" height="28"> | [**Komga**](https://github.com/gotson/komga)<br>`komga` | A server and web reader for comics, manga and books | `/komga/` | Java |

## Utilities

| | App | What it is | Web address | Notes |
|---|---|---|---|---|
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/duckdns.png" alt="" width="28" height="28"> | [**DuckDNS**](https://www.duckdns.org/)<br>`duckdns` | Keeps a free DuckDNS hostname pointed at the server | none | Needs a DuckDNS token |
|  | [**FFmpeg**](https://ffmpeg.org/)<br>`ffmpeg` | Audio and video conversion tools | none | Cannot be removed while ruTorrent, Navidrome, Dispatcharr, Superstation or Bazarr is installed |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/lets-encrypt.png" alt="" width="28" height="28"> | [**Let's Encrypt**](https://letsencrypt.org/)<br>`letsencrypt` | A free TLS certificate for your domain | none | Needs a real domain name pointed at the server |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/nginx.png" alt="" width="28" height="28"> | [**nginx**](https://nginx.org/)<br>`nginx` | The web server in front of every app | your site, `https://<your server>/` | Many apps need it; see `box remove nginx` in [The box commands](The-box-commands) |
| <img src="https://raw.githubusercontent.com/homarr-labs/dashboard-icons/main/png/organizr.png" alt="" width="28" height="28"> | [**Organizr**](https://github.com/causefx/Organizr)<br>`organizr` | A tabbed homepage for your services | `/organizr/` | Needs nginx; once its setup is done, `box adduser` gives each user an Organizr account |
|  | [**Quota**](https://sourceforge.net/projects/linuxquota/)<br>`quota` | Disk quotas per user | none | On `/` or `/home` (ext4) |

---

App icons from [Dashboard Icons](https://github.com/homarr-labs/dashboard-icons) (Apache-2.0) and [selfh.st/icons](https://github.com/selfhst/icons) (CC BY 4.0). Logos are trademarks of their owners.
