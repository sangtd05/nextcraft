# NextCraft (fork)

Fork of [Gamedirection/nextcraft](https://github.com/Gamedirection/nextcraft), a Nextcloud app for opening and editing Nextcloud files in the ArtCraft Craft editors (WordCraft, GridCraft, DeckCraft, PdfCraft, PhotoCraft and the rest of the suite).

## Deploy to a Nextcloud container

Nextcloud in a container named `nextcloud`. The example uses podman; use docker instead if that is what the server runs. Requires Nextcloud 34–35 and outbound HTTPS to `api.github.com` and `github.com`.

```sh
V=0.2.2
T=/tmp/nextcraft.tar.gz
D=/var/www/html/custom_apps/nextcraft
curl -fL -o $T https://github.com/sangtd05/nextcraft/releases/download/v$V/nextcraft.tar.gz
curl -fL -o /tmp/SHA256SUMS.txt https://github.com/sangtd05/nextcraft/releases/download/v$V/SHA256SUMS.txt
(cd /tmp && sha256sum -c SHA256SUMS.txt)
podman cp $T nextcloud:/tmp/nextcraft.tar.gz
podman exec nextcloud mkdir -p $D
podman exec nextcloud tar -xzf /tmp/nextcraft.tar.gz -C $D --strip-components=1
podman exec nextcloud chown -R www-data:www-data $D
podman exec nextcloud rm -f /tmp/nextcraft.tar.gz
podman exec -u www-data nextcloud php occ app:enable nextcraft
APPS="wordcraft gridcraft deckcraft pdfcraft photocraft"
podman exec -u www-data nextcloud php occ nextcraft:install $APPS
```

- Replace `V=0.2.2` with the release to install (see the releases page). The tarball is a plain copy of the app folder; it keeps the installed Craft builds in `craft/` when extracted over an existing install.
- For a clean overwrite of an existing install, delete everything in the app folder except `craft/` before extracting, then run `occ upgrade` instead of `occ app:enable`.
- Without a GitHub token the server may hit GitHub's 60 requests/hour limit while installing or checking apps. Set a token with no scopes in Administration settings ▸ NextCraft, or run `podman exec -u www-data nextcloud php occ config:app:set nextcraft github_token --value='<token>'`.
- Apps can also be installed from Administration settings ▸ NextCraft after enabling the app.

## Update

NextCraft checks its own latest release and can update itself (same flow also covers the Craft apps):

```sh
podman exec -u www-data nextcloud php occ nextcraft:self-update --check
podman exec -u www-data nextcloud php occ nextcraft:self-update
```

In Administration settings ▸ NextCraft the "Update NextCraft" button does the same, and "Install new releases automatically" lets the daily background job update NextCraft and the Craft apps.

For a manual copy from a newer release, repeat the deploy commands with the new `V`, run `occ upgrade`, and keep `craft/`.

## Deploy from a checkout

For development or a Nextcloud running directly on the machine:

```sh
deploy/install.sh --docker nextcloud          # Nextcloud in a container called "nextcloud"
deploy/install.sh --path /var/www/nextcloud   # or Nextcloud installed on this machine
```

## License

AGPL-3.0-or-later, see `LICENSE`. NextCraft is by GameDirection; this fork is maintained by [sangtd05](https://github.com/sangtd05). The Craft apps are by storytold and contributors (MIT / Apache-2.0).
