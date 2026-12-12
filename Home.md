# swizzin (3z3qu13l fork)

swizzin installs, updates and removes self-hosted apps on a Debian or Ubuntu seedbox, with one command: `box`. Torrent and Usenet clients, the *arr apps, media servers, file sharing, monitoring: each one is a `box install <app>` away, set up behind an nginx web server with your swizzin login.

This wiki describes [3z3qu13l/swizzin](https://github.com/3z3qu13l/swizzin), a fork of [swizzin/swizzin](https://github.com/swizzin/swizzin). Changes are made and reviewed in this fork; nothing is pushed upstream. See [What's different in this fork](Whats-different-in-this-fork).

## Supported systems

The two latest long-term support releases of each distribution:

| Distribution | Releases |
|---|---|
| Debian | 12 (bookworm), 13 (trixie) |
| Ubuntu | 24.04 (noble), 26.04 (resolute) |

On amd64 (x86_64) and arm64 (aarch64) only. The installer stops on any other system or architecture.

[![The swizdash dashboard: storage, CPU and memory, active downloads and the apps to open](images/swizdash-home.png)](Dashboard)

*The [dashboard](Dashboard) of this fork, `box install swizdash` (made-up data).*

## Pages

- [Installation](Installation): quick start, advanced and unattended setup.
- [App catalog](App-catalog): every app `box` can install, by category, with its web address.
- [The box commands](The-box-commands): install, remove, upgrade, test, users and passwords.
- [Updating and uninstalling](Updating-and-uninstalling): `box update`, `box upgrade --all`, `box uninstall`, security updates.
- [The dashboard (swizdash)](Dashboard): the web dashboard of this fork.
- [What's different in this fork](Whats-different-in-this-fork)

## In short

```bash
# as root (su - or sudo -i), on a fresh Debian 12/13 or Ubuntu 24.04/26.04 server
apt-get update && apt-get install -y git
git clone https://github.com/3z3qu13l/swizzin.git /etc/swizzin
bash /etc/swizzin/setup.sh && . ~/.bashrc

box install sonarr radarr   # add apps
box update                  # get the latest swizzin
box upgrade --all           # upgrade the installed apps
```

The repository's [README](https://github.com/3z3qu13l/swizzin#readme) and [CHANGELOG](https://github.com/3z3qu13l/swizzin/blob/master/CHANGELOG.md) are the reference; this wiki follows them.
