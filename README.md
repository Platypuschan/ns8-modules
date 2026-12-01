# My NethServer 8 modules

I built these modules for my own NethServer 8 setup. They took some work, so I'm sharing them in case they save you some time too. This is a test repository, and I can't promise the modules will work in every setup. Please try them on a test system first and make a backup. Feedback and bug reports are very welcome.

## Modules

- **[Gitea Reworked](https://github.com/Platypuschan/ns8-gitea-reworked)** — A private Git service with Git over SSH, optional Active Directory login with group-based access, and a recovery administrator whose password you can view or regenerate in the NS8 settings.
- **[ntfy Reworked](https://github.com/Platypuschan/ns8-ntfy-reworked)** — Self-hosted notifications with an editor for ntfy's `server.yml`, settings for NS8's reverse proxy, and outgoing mail through the NS8 smarthost.
- **[Organizr Reworked](https://github.com/Platypuschan/ns8-organizr-reworked)** — A dashboard for services and bookmarks, packaged with NS8 HTTPS routing, persistent data, and backup/restore support. Choose at first setup: a managed setup that creates a recovery administrator and can let accounts of an NS8 Active Directory domain sign in, or Organizr's own setup wizard.
- **[Samba Reworked](https://github.com/Platypuschan/ns8-samba-reworked)** — A wizard to join a domain controller on a separate NS8 installation to an existing AD domain, plus optional ntfy alerts after repeated replication failures. It does not replicate SYSVOL; read the module's network and installation notes before using it.
- **[Fail2ban Reworked](https://github.com/Platypuschan/ns8-fail2ban-reworked)** — Watches failed logins from SSH, the NS8 admin UI, Gitea, Organizr, and Samba. It applies permanent host-wide bans, shares bans and a whitelist across NS8 installations through a coordinator, and can send ntfy alerts. Read its firewall and rootful-module notes before installing it.
- **[Obsidian LiveSync](https://github.com/Platypuschan/ns8-obsidian-livesync)** — A CouchDB server for the [Self-hosted LiveSync](https://github.com/vrtmrz/obsidian-livesync) plugin of Obsidian, with the plugin's server settings, HTTPS routing, and backup/restore support. Sync accounts each get a database of their own and can be added by hand or created automatically for the members of an NS8 Active Directory group; users who leave the group are locked out, their database is kept. The settings page shows the values to enter in the plugin and can reset a database.
- **[maubot](https://github.com/Platypuschan/ns8-maubot)** — The [maubot](https://github.com/maubot/maubot) Matrix bot system with its web management UI, HTTPS routing, and backup/restore support that keeps the bot databases consistent while maubot runs. The settings page shows the admin login and lists the Matrix homeservers that bot accounts can log in to.
- **[AdGuard Home](https://github.com/Platypuschan/ns8-adguard-home)** — The [AdGuard Home](https://github.com/AdguardTeam/AdGuardHome) DNS server that blocks ads and trackers for your whole network, with its web interface and DNS-over-HTTPS behind HTTPS routing. It answers DNS on port 53 of the node, and at first only clients from private networks get answers; add others in AdGuard Home's access settings. The settings page shows the admin login and the DNS listen addresses.
- **[Proxmox Datacenter Manager](https://github.com/Platypuschan/ns8-proxmox-datacenter-manager)** — The [Proxmox Datacenter Manager](https://pdm.proxmox.com/) for a central view of many Proxmox VE and Backup Server installations, with HTTPS routing, the Traefik certificate, and backup/restore support. The settings page sets the administrator password and interface options. This is an unofficial community module; it was not tested with real Proxmox remotes.
- **[IdP Reworked](https://github.com/Platypuschan/ns8-idp-reworked)** — Single sign-on for NS8 applications based on Keycloak, with one realm per user domain read from your Samba/OpenLDAP domain, optional per-client access groups checked live against the directory, site policies on the settings page, and optional sign-in with administrator-pinned device certificates (needs the [Traefik Reworked](https://github.com/Platypuschan/ns8-traefik-reworked) module). Read the module's notes before updating a running instance.
- **[Traefik Reworked](https://github.com/Platypuschan/ns8-traefik-reworked)** — The NS8 reverse proxy (a core module) with optional TLS client certificates per route, which IdP Reworked needs for device-certificate sign-in, and a pinned Traefik runtime with security updates. It replaces the Traefik instance of a node and is not listed as an installable app: with this repository enabled it appears as an update under core apps. Core updates then update it as well, so upstream Traefik changes arrive only through this module.
- **[No s81c](https://github.com/Platypuschan/ns8-no-s81c)** — A rootfull system module that removes the dependency of the NS8 WebGUI on the fonts hosted at s81c.com by serving them locally: it rewrites the IBM Plex font URLs in the Cluster Admin CSS and JavaScript to font files stored on the host (downloaded once over HTTPS). One instance per node; it has no app container and no port, its substitutions are reversible, and its settings page enables/disables the localization and shows the actual status. It does not remove every external NS8 request, and backup/restore was not tested.

## Add the repository

In the NS8 admin UI, open **Settings → Software repositories → Add repository**. Use `platypuschan` as the name and paste this URL:

```text
https://platypuschan.github.io/ns8-modules/ns8/updates/
```

Enable the repository, then select **Reload repositories** in the Software Center. The links above have setup details for each module. If you find a bug or have an idea, please open an issue in that module's repository and tell me what you tried.

## Catalog listing quality

The [quality review](docs/quality-review-2026-10-17.md) records the nine
[stephdl/ns8-apps listing criteria](https://github.com/stephdl/ns8-apps#quality-score),
screenshot provenance, and verified stable module images.
Run `python3 scripts/check-quality.py` to check the current public listing, or
`python3 scripts/check-quality.py --apps apps` to check prepared metadata and
assets against the labels of the currently published images. This score measures
listing completeness; it does not certify runtime or security quality.
