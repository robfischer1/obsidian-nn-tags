# Notebook Tags

An Obsidian plugin that renders [Notebook Navigator](https://github.com/johansan/obsidian-notebook-navigator) tag metadata (icons, colors, background colors) inline throughout Obsidian — in markdown body tags, frontmatter property tag pills, and the live editor.

## What it does

Notebook Navigator stores per-tag metadata (icon, color, background color) for its own sidebar UI. This plugin reads that metadata through Notebook Navigator's public API and reapplies it everywhere else a tag renders:

- Replaces rendered tag text with the Notebook Navigator icon plus the tag basename (the segment after the last `/`).
- Applies `color` and `backgroundColor` metadata from Notebook Navigator to tag pills.
- Inherits color and background from parent tags when a child tag has no metadata of its own (e.g. `#project/sub` falls back to `#project`'s styling).
- Works in three rendering contexts:
  - **Reading view** — markdown `#tag` anchors in rendered notes.
  - **Live editor** — CodeMirror 6 widget decorations replacing `#tag` tokens.
  - **Frontmatter property pills** — the `tags` property's multi-select pills in the properties panel.
- Cleans up all decorated elements on plugin unload (restores original tag text/classes, clears applied styles).

This is a small, focused companion plugin — it has no settings surface beyond a single on/off toggle and does no vault scanning or network I/O of its own; it only reads metadata Notebook Navigator already computed.

## Requirements

- [Obsidian](https://obsidian.md/) v0.17.0 or later.
- [Notebook Navigator](https://github.com/johansan/obsidian-notebook-navigator) plugin installed and enabled (provides the tag metadata API this plugin depends on).

## Installation

### From Obsidian Community Plugins (when available)

1. Open **Settings → Community plugins → Browse**.
2. Search for **Notebook Tags**.
3. Select **Install**, then **Enable**.

### Manual installation

1. Download `main.js`, `manifest.json`, and `styles.css` from the [latest release](https://github.com/robfischer1/obsidian-nn-tags/releases).
2. Create a folder at `<YourVault>/.obsidian/plugins/notebook-tags-plugin/`.
3. Copy the three downloaded files into that folder.
4. Restart Obsidian (or reload plugins) and enable **Notebook Tags** in **Settings → Community plugins**.

## Usage

Once both this plugin and Notebook Navigator are enabled, tags throughout your vault render with their Notebook Navigator styling automatically. No configuration is needed beyond assigning tag metadata in Notebook Navigator's own settings.

### Settings

- **Enable notebook navigator tags** — toggle inline tag rendering on or off without disabling the plugin entirely.

## Project structure

```
src/
  main.ts                    plugin lifecycle: load/unload, settings, event registration
  settings.ts                settings interface, defaults, settings tab UI
  tag-renderer.ts            markdown post-processor, CM6 editor decorations, property-pill updates
  notebook-navigator.d.ts    ambient type declarations for Notebook Navigator's public API (vendored)
  utils/
    api-manager.ts           cached lookup of the Notebook Navigator plugin instance/API
    tag-utils.ts             tag string parsing + parent-tag metadata inheritance
    dom-utils.ts             DOM decoration/restoration helpers shared by all render paths
tests/
  tag-utils.test.ts          unit tests for tag parsing and inheritance
  dom-utils.test.ts          unit tests for DOM helper behavior
styles.css                   plugin CSS (icon sizing, pill layout)
```

## Development

```bash
# Install dependencies
npm install

# Development build (watch mode)
npm run dev

# Production build
npm run build

# Lint
npm run lint

# Run tests
npm test
```

`npm run build` type-checks (`tsc -noEmit`) before bundling with esbuild into `main.js`. CI (`.forgejo/workflows/ci.yml` on the self-hosted `nas01` runner, mirrored by `.github/workflows/lint.yml` on GitHub) runs typecheck, build, lint, and test on every push/PR.

## License

[Apache 2.0](LICENSE)
