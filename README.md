# NextCraft (fork)

Fork of [Gamedirection/nextcraft](https://github.com/Gamedirection/nextcraft), a Nextcloud app for opening and editing Nextcloud files in the ArtCraft Craft editors (WordCraft, GridCraft, DeckCraft, PdfCraft, PhotoCraft and the rest of the suite).

## Changes in this fork

- Editor pages open fullscreen by default, without the Nextcloud header and navigation. Add `?fullscreen=0` to the editor URL to keep the Nextcloud layout.
- ArtCraft Launcher removed: the app-menu entry, submodule, install script, route, controller, template, catalog entry and related code.
- `CHANGELOG.md` removed.
- GitHub Actions builds and tests on every push and pull request, and publishes release `v<version>` with `nextcraft.tar.gz` and `SHA256SUMS.txt` from `main`.
- NextCraft updates itself from the latest release of this fork: Administration settings ▸ NextCraft shows the available version with an Update button, `occ nextcraft:self-update` does the same, and the daily background job notifies admins or updates automatically when auto-update is on. Bump `<version>` in `appinfo/info.xml` before pushing to publish a new release.

Everything else is upstream. See the [upstream README](https://github.com/Gamedirection/nextcraft) for features, installation, app management and how it works.

## Install

```sh
deploy/install.sh --docker nextcloud          # Nextcloud in a container called "nextcloud"
deploy/install.sh --path /var/www/nextcloud   # or Nextcloud on this machine
```

## License

AGPL-3.0-or-later, see `LICENSE`. NextCraft is by GameDirection; the Craft apps are by storytold and contributors (MIT / Apache-2.0).
