# The dashboard (swizdash)

swizdash is a modern web dashboard for swizzin, made for this fork. Your server, your apps and your torrents on one page, behind the swizzin login of the master user. Its code is in [3z3qu13l/swizzin-dashboard](https://github.com/3z3qu13l/swizzin-dashboard).

![swizdash home page: storage, CPU and memory, active downloads and the apps to open](images/swizdash-home.png)

## swizdash or the panel?

swizzin has two web interfaces, for two kinds of people.

| | swizdash | The swizzin panel |
|---|---|---|
| Who logs in | The master user only | Every user, with their own password |
| What they see | The whole server: every app, every user's torrents, the system | Their own apps, disk, quota and traffic |
| What they can do | Install, remove, upgrade, start and stop any app, read logs | Restart their own apps |
| Address | Its own port, `https://<your server>:8444` | `https://<your server>/` |
| Install | `box install swizdash` | `box install panel` |

- **Alone on the server?** swizdash is enough.
- **Other users?** Install both: the other users cannot log in to swizdash, and the panel is their page.
- **Why its own port?** swizdash runs actions as root. It refuses requests that do not come from its own address, and the apps on the main site (`https://<your server>/...`) must not share that address: a flaw in one of them could otherwise drive swizdash with the master's login.

## What it does

| Page | What you get |
|---|---|
| **Home** | What needs a look (failed apps, pending updates, a pending reboot, an almost full disk), disk space, CPU and memory, active torrents, and the running apps to open. |
| **System** | Live usage, the top processes by CPU and memory, 30 days of history and daily traffic. Health: hardware, CPU vulnerabilities, thermal throttling, ECC errors, RAID and S.M.A.R.T., Fail2Ban bans. Copy a diagnostic, clear the history, restart or shut down. |
| **Apps** | Every app with its status, version, port, services, files and API key. Start, stop, restart or open it, read the last lines of each service's log, remove it (its settings are saved first), and install the others with `box`, following the log live. |
| **Updates** | swizzin, swizdash, the installed apps (from apt or their latest GitHub release, checked every 6 hours) and the system packages, with the command to run. |
| **Downloads** | Every torrent of rTorrent, qBittorrent, Transmission and Deluge, for every user, read only, filtered by status or client. |
| **Your way** | Two layouts (Atelier, a side menu with your apps one click away, or Mosaïque, a board of widgets), five glass themes, panel opacity and header blur. Search any app from the header. |

| System | Apps |
|---|---|
| ![System page: live usage, processor, memory and history](images/swizdash-system.png) | ![Apps page: installed apps with their status, version and port](images/swizdash-apps.png) |

![Downloads page: the torrents of every client, with status, progress and ratio](images/swizdash-downloads.png)

The screenshots use made-up data: the user, torrents, disks and numbers are not from a real server.

## Install

On a swizzin server installed from this fork:

```bash
box install swizdash
```

It needs nginx. The address is printed at the end: `https://<your server>:8444` unless that port is taken. Log in with the master user: other users cannot (see [swizdash or the panel?](#swizdash-or-the-panel)).

- `box upgrade swizdash` installs the swizdash release this fork pins, after `box update`.
- `box remove swizdash` removes it. The settings backups it made (below) stay in `/var/backups/swizdash`.

Tested on Debian 13 and Ubuntu 26.04. It needs Node.js 24 or newer, which `box` installs if needed.

## Installing and removing apps from the page

The Apps page lists the apps of the [App catalog](App-catalog).

- **Install**: apps whose installer asks no questions can be installed from the page. The others (for example rTorrent, qBittorrent or Deluge, which ask for a version, or Notifiarr, which asks for its API key) are installed over SSH with `box install <app>`.
- **Remove**: a removal from the page first saves the app's settings to `/var/backups/swizdash`, readable by root only, and gives the restore command in its log. If the backup fails or there is not enough free space, nothing is removed. Apps whose removal asks a question, and very large settings (Plex, Jellyfin, Emby), are removed over SSH with `box remove <app>`.
- Core pieces (nginx, quota, swizdash itself) are managed with `box` over SSH only.

An install or removal from the page is stopped after 2 hours.

## How it is built, in short

swizdash runs unprivileged, as its own system account without a shell, behind nginx. The few actions that need root (starting a service, reading S.M.A.R.T., running `box`) go through a root helper that checks every request. Each action is written to its log: `journalctl -u swizdash`.
