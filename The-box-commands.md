# The box commands

`box` manages your seedbox once swizzin is installed. Run it as root. `box help` prints the list below on the server; `box` alone opens a menu to install or remove apps.

```
box [ install | remove | upgrade ] <app1> [ <app2> ... ]
box [ adduser | deluser | chpasswd ] <user> [ <password> ]
box fix-downloads <user>
box media-access <app> <folder>
box test [ <app1> ... ]
box [ list | update | rtx | uninstall ]
```

## Apps

| Command | What it does |
|---|---|
| `box list` | Lists every app `box` can install, with a description. The [App catalog](App-catalog) groups them by category. |
| `box install <app> [<app>...]` | Installs one or more apps. Example: `box install sonarr radarr plex`. Some apps ask questions (a version, a key); their answers can also come from environment variables, see [Installation](Installation#unattended-install-with-an-env-file). |
| `box remove <app> [<app>...]` | Removes one or more apps. Apps that keep data (a library, a database, settings) ask before deleting it, default no; `<APP>_PURGE=yes` or `no` answers without asking. |
| `box upgrade <app> [<app>...]` | Runs `box update`, then the app's upgrade script. Example: `box upgrade nginx`. Not every app has one (`box upgrade` then says so): Sonarr, Radarr, Lidarr and Prowlarr update themselves from their own page, and Tailscale comes from its apt repository, updated with the system's packages. |
| `box upgrade --all` | Upgrades every installed app that has an upgrade script, except rTorrent, qBittorrent, Deluge, nginx and Syncthing: see [Updating and uninstalling](Updating-and-uninstalling). |
| `box test [<app>...]` | Checks that the given installed apps, or all of them, run and answer. An app without a test of its own gets a generic one (its service runs, its page answers through nginx). The log path is printed at the end. |
| `box rtx` (or `rtx`) | Installs or removes ruTorrent plugins and themes, from a menu, or directly: `box rtx install-plugin <name>`, `remove-plugin`, `install-theme`, `remove-theme`. |

## Users and passwords

swizzin has one **master** user, created by the installer, and any number of other users. Each user logs in to the site and to the apps with their swizzin name and password. Some apps run one instance per user (see "One per user" in the [App catalog](App-catalog)).

| Command | What it does |
|---|---|
| `box adduser <user> [<password>]` | Creates a user, with their web login, and sets up their own instance of the per-user apps installed (torrent clients, Flood, The Lounge...). With quota installed, also sets their disk quota. Once Organizr's setup is done, also creates their Organizr account. |
| `box deluser <user>` | Deletes a user, their per-user app instances and their home folder with its files. It asks for confirmation; without a terminal (cron, `ssh` without `-t`), confirm with the user's name: `DELUSER_CONFIRM=<user> box deluser <user>`. The master cannot be deleted. |
| `box chpasswd <user> [<password>]` | Changes a user's password for the site and for the apps that use it. |
| `sudo box fix-downloads <user>` | Makes files moved (`mv`) into a user's download folders openable from the web again: a moved file keeps its own permissions. Each user can run it with sudo and their own name. |
| `box media-access <app> <folder>` | Lets a media server (`plex`, `emby`, `jellyfin`, `calibreweb`) read a library folder and what is added to it later, and nothing else in the home. Calibre-Web may also write there. Run it again after moving files in from elsewhere. Example: `box media-access plex /home/<user>/media`. |

## swizzin itself

| Command | What it does |
|---|---|
| `box update` | Updates swizzin to the latest version of this fork and runs its update steps. See [Updating and uninstalling](Updating-and-uninstalling). |
| `box uninstall` | Removes every installed app, nginx last, then swizzin itself. Cannot be undone. See [Updating and uninstalling](Updating-and-uninstalling#uninstalling-swizzin). |

## Removing nginx

`box remove nginx` takes the main site away. What happens to each app:

- most apps with a `/<path>/` address go back to a port of their own, printed with a warning: their passwords then cross the network without encryption;
- ruTorrent and Organizr are removed with nginx (Organizr's files are kept in `/root/organizr-saved`);
- apps that need nginx (Dispatcharr, Seerr, Maintainerr, Nextcloud, transfer.sh, Netdata, the panel, swizdash) keep running but can no longer be reached, and say so.

`box install nginx` puts the apps back behind the site.
