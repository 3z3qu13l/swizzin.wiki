# Updating and uninstalling

## Updating swizzin: `box update`

```bash
box update
```

`box update` brings swizzin to the latest version of this fork, then runs its update steps: they fix or migrate what earlier versions installed (configurations, nginx files, services). Run it from time to time, and before upgrading an app; `box upgrade <app>` runs it first anyway.

Good to know:

- It replaces the code in `/etc/swizzin` with the fork's: local changes made there are lost.
- It does not update when `/etc/swizzin` is a link, or has a `.dev.lock` file (`setup.sh --local`): your own clone is left alone.
- On a release swizzin no longer supports, it warns and stays on the last version that supported it. Move to a supported release (Debian 12/13, Ubuntu 24.04/26.04).
- It does not upgrade the apps, nor the system's packages: see below.

## Upgrading the apps

```bash
box upgrade <app> [<app>...]
box upgrade --all
```

`box upgrade <app>` runs the app's upgrade script, after `box update`. `box upgrade --all` does it for every installed app that has one. It skips the apps whose upgrade asks questions, rebuilds for a long time or migrates their data to a new major version: **rTorrent, qBittorrent, Deluge, nginx and Syncthing**. It names them; upgrade them on their own with `box upgrade <app>`, when you have time to answer.

A failed upgrade does not stop the others: they are listed at the end, and the command exits with an error. Some upgrade scripts do not report every error, so check the app if something looks off.

Some apps have no upgrade script: Sonarr, Radarr, Lidarr and Prowlarr update themselves from their own page, and apps from an apt repository (Tailscale) are updated with the system's packages.

## Security updates of the system

swizzin upgrades the system once, at install, then only updates its apps: `box update` and `box upgrade` do not apply Debian or Ubuntu security fixes. The `unattended-upgrades` package applies them every day, and swizzin does not install it. Ubuntu ships it turned on; many Debian servers lack it. To check, this must print `"1"`:

```bash
apt-config dump APT::Periodic::Unattended-Upgrade
```

Otherwise, install it, and turn it on if the check still fails:

```bash
apt-get install -y unattended-upgrades
dpkg-reconfigure -plow unattended-upgrades
```

What to expect:

- It installs security fixes, and on Debian also the stable point releases every few months. Packages from other repositories (Plex, Jellyfin, Node.js...) are not included.
- It never reboots the server. A kernel fix takes effect at the next reboot, and so may a library fix (OpenSSL) for services the update does not restart.
- The services it updates restart for a few seconds. On Ubuntu, `needrestart` can also restart services using an updated library, torrent clients included.
- The installer and `box` commands wait for it, up to 10 minutes.

## Uninstalling swizzin

```bash
box uninstall
```

`box uninstall` removes swizzin from the server, in this order:

1. every installed app. Most removals ask before deleting the app's data, as `box remove` does; The Lounge, NZBGet, Tailscale and swizdash delete theirs without asking;
2. nginx, once every other app is gone;
3. swizzin itself: `/etc/swizzin`, the `box` command, `/install`, the logs in `/root/logs`, swizzin's database in `/var/lib/swizzin`, the web passwords, the password files in `/root`, swizzin's sudo rules and system settings. Let's Encrypt's renewal (acme.sh) stops for swizzin's certificates, and is removed when it renews nothing else.

**It cannot be undone.** It asks for confirmation first.

Run it as root **in a terminal over SSH**. It refuses to run without a terminal, and from a web terminal (Shell In A Box, Webmin), which it would remove while you use it.

What stays:

- the users, their homes and files; the master keeps sudo;
- the packages swizzin installs for itself (sudo, git, curl, fail2ban, cron...), which the server may have had before. The command lists them at the end, so you can `apt purge` those you no longer need.

If an app fails to uninstall, it stops before removing nginx and swizzin, so `box remove` still works: fix the app, then run `box uninstall` again.
