# What's different in this fork

This fork, [3z3qu13l/swizzin](https://github.com/3z3qu13l/swizzin), is based on [swizzin/swizzin](https://github.com/swizzin/swizzin). Changes are made and reviewed here; nothing is pushed upstream. The full list is in the [CHANGELOG](https://github.com/3z3qu13l/swizzin/blob/master/CHANGELOG.md). The main differences:

- **swizdash**, a web dashboard (`box install swizdash`): see [The dashboard](Dashboard).
- **Supported systems**: Debian 12/13 and Ubuntu 24.04/26.04 (resolute), on amd64 and arm64 only.
- **More apps**: Decluttarr, Dispatcharr, FileBrowser Quantum, Gotify, Kavita, Komga, Listenarr, Maintainerr, Notifiarr, Requestrr, Seerr, shinkro, Sportarr, Superstation IPTV, Tailscale, transfer.sh and Uptime Kuma. The full list is in the [App catalog](App-catalog).
- **File Browser retired**: archived upstream, with no more security fixes, it is no longer installed. `box install filebrowserquantum` replaces it. A server that still has it gets a warning at each `box update`: move with `box remove filebrowser`, then `box install filebrowserquantum`.
- **rTorrent 0.15 and 0.16 only**, up to rTorrent / libtorrent 0.16.28. `box upgrade rtorrent` converts `.rtorrent.rc` to the renamed commands, and back. `box rtx` supports ruTorrent 5 and later, and installs plugins and themes again without svn.
- **No `/<user>` XMLRPC location**: it let every PHP app behind nginx drive each user's rTorrent. External rTorrent clients (Sonarr, Radarr, autobrr, mobile apps) use `https://<your server>/rutorrent/plugins/httprpc/action.php` with the user's login, which needs ruTorrent.
- **New `box` commands**: `box upgrade --all`, `box uninstall`, `box fix-downloads`, `box media-access`, and `box deluser` confirmed without a terminal (`DELUSER_CONFIRM`). See [The box commands](The-box-commands).
- **Organizr accounts**: once Organizr's setup is done, `box adduser` gives each user an Organizr account, `box deluser` deletes it and `box chpasswd` changes its password.
- **Transmission PPA** (Transmission 4.1 from its developers) offered on Ubuntu 24.04 and 26.04.
- **Ombi 4.53**: `box install ombi` works around the package's broken install script. After an `apt upgrade` of an existing Ombi to 4.53, run `box update` to finish it.
- **A ruTorrent theme**, club-QuickBox, installed with ruTorrent; each user can pick it in ruTorrent's settings (the default theme is unchanged).
- **Tuning for seeding**: BBR congestion control, and rTorrent closes the torrents it downloads when less than 5 GB is free on their disk. The settings left to you are in [Server tuning for seeding](https://github.com/3z3qu13l/swizzin/blob/master/docs/server-tuning.md).
