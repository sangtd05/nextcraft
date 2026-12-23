# NextCraft (fork)

Fork of [Gamedirection/nextcraft](https://github.com/Gamedirection/nextcraft), a Nextcloud app for opening and editing Nextcloud files in the ArtCraft Craft editors (WordCraft, GridCraft, DeckCraft, PdfCraft, PhotoCraft and the rest of the suite).

## Changes in this fork

- Editor pages open fullscreen by default, without the Nextcloud header and navigation. Add `?fullscreen=0` to the editor URL to keep the Nextcloud layout.
- ArtCraft Launcher removed: the app-menu entry, submodule, install script, route, controller, template, catalog entry and related code.
- `CHANGELOG.md` removed.

Everything else is upstream. See the [upstream README](https://github.com/Gamedirection/nextcraft) for features, installation, app management and how it works.

## Install

```sh
deploy/install.sh --docker nextcloud          # Nextcloud in a container called "nextcloud"
deploy/install.sh --path /var/www/nextcloud   # or Nextcloud on this machine
```

## License

AGPL-3.0-or-later, see `LICENSE`. NextCraft is by GameDirection; the Craft apps are by storytold and contributors (MIT / Apache-2.0).
