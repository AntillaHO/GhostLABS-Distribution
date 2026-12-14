# GhostLABS Distribution

The Portal reads `catalog.json` every ten minutes. Plugin archives belong in GitHub Releases; square cover images belong in `covers/`.

Each plugin entry uses: `id`, `name`, `description`, `version`, `coverUrl`, `downloadUrl`, `sha256`, `format` (VST3), `platform` (windows-x64), and `changelog`. Use stable IDs and semantic versions. Publish release assets before updating the catalog. Keep license keys and publisher credentials out of this public repository.

The empty catalog is intentional until actual plugin builds are published.
