# Installation

## Before you start

- A server running **Debian 12 or 13**, or **Ubuntu 24.04 or 26.04**, on **amd64 or arm64**. A fresh server is best.
- **Be root, fully logged in.** Log in as root, or use `su -` or `sudo -i`. Do not use `su` or `sudo -s`: root's environment is then incomplete, and steps such as the password strength check (cracklib) fail.

## Quick start

As root, clone this fork to `/etc/swizzin`, then run the installer:

```bash
apt-get update && apt-get install -y git
git clone https://github.com/3z3qu13l/swizzin.git /etc/swizzin
bash /etc/swizzin/setup.sh && . ~/.bashrc
```

The installer asks its questions in text menus: arrow keys to move, Tab to go to the next field, Space to select, Enter to confirm. It asks for:

1. the master user and their password: this account logs in to every app;
2. the clients and core features (nginx, rTorrent, Deluge, qBittorrent, Transmission, the panel, autobrr, vsftpd, FFmpeg, quota), then a web interface for rTorrent (ruTorrent, Flood) when you picked it;
3. any other app from the [App catalog](App-catalog).

You can add or remove apps later with [`box`](The-box-commands).

> The one-line installers `bash <(wget -qO - s5n.sh)` and `bash <(curl -sL s5n.sh)` found in swizzin's own documentation install **upstream** swizzin, not this fork. Clone this fork to `/etc/swizzin` first, as above: `setup.sh` keeps it, and `box update` then follows this fork. Do not add `--local`: it turns off `box update`.

## Advanced setup

`setup.sh` takes options, for custom or unattended installs:

| Option | Effect |
|---|---|
| `--user <name>` | The master user's name |
| `--pass <password>` | The master user's password. An empty value (`--pass ""`) generates a random one, printed on screen |
| `--skip-cracklib` | Skip the password strength check |
| `--domain <name>` | Your domain, for Let's Encrypt: used in the default nginx configuration, without Cloudflare |
| `--env <file>` | Read the settings from an env file (below); implies an unattended install |
| `--unattend` | Skip the welcome screen and the app menus: only the apps you name are installed. An app that asks a question still asks it, unless its answer is in an env file |
| `--local` | Use your local clone as it is (below) |
| `--post-command "<command>"` | Run a command once the install is done |
| `--test` | Run `box test` at the end |
| any other word | An app to install, which skips the app menus |

Example: master user, password and apps given on the command line:

```bash
bash /etc/swizzin/setup.sh --unattend qbittorrent nginx panel --user <name> --pass '<password>'
```

nginx and the torrent clients (rTorrent, Deluge, qBittorrent) are installed first, whatever the order you give.

### Unattended install with an env file

To keep the settings in a file instead of a long command, use `--env`:

```bash
bash /etc/swizzin/setup.sh --env /root/swizzin.env
```

Start from [`unattended.example.env`](https://github.com/3z3qu13l/swizzin/blob/master/unattended.example.env) in the repository. The file is read by bash: quote values that hold spaces or `$` in single quotes. It holds:

- `user` and `pass`: the master user;
- `packages`: the apps to install, separated by colons, for example `packages=nginx:panel:transmission:letsencrypt`;
- the answers to each app's questions, for example `RTORRENT_VERSION`, `QBITTORRENT_VERSION`, `DELUGE_VERSION`, `TRANSMISSION_SOURCE`, the Let's Encrypt settings (`LE_HOSTNAME`, `LE_DEFAULTCONF`, Cloudflare), `DUCKDNS_SUBDOMAIN` and `DUCKDNS_TOKEN`, `PLEX_CLAIM`, `WIREGUARD_INTERFACE`, `QUOTA_MOUNT` and `QUOTA_SIZE`;
- what `box remove` does with an app's data without asking (`<APP>_PURGE=yes` deletes it, `no` keeps it), and what to do when two apps cannot run together (`MEDUSA_DISABLE_OTHER`, `EMBY_DISABLE_OTHER`...).

The example file comments each variable. An install from an env file skips the password strength check. The file holds your password: delete it, or keep it readable by root only.

### Using a local clone

`--local` uses your own clone as it is. If `/etc/swizzin` does not exist, setup links the clone's folder there; if it exists, setup keeps it and adds `/etc/swizzin/.dev.lock`. Either way, `box update` then leaves the code alone.

```bash
git clone https://github.com/3z3qu13l/swizzin.git
bash swizzin/setup.sh --local
```

## After the install

- Open `https://<your server>/` and log in with the master user. Each app's address is in the [App catalog](App-catalog). For a web page to manage the server, see [swizdash or the panel?](Dashboard#swizdash-or-the-panel): swizdash is for the master user, the panel for every user.
- Add users with `box adduser <name>`, and more apps with `box install <app>`: see [The box commands](The-box-commands).
- Check that the system's security updates are on: see [Updating and uninstalling](Updating-and-uninstalling#security-updates-of-the-system).
- For a real TLS certificate, point a domain at the server and run `box install letsencrypt`.
