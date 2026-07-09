Codebase orientation for AI sessions. Posture and governance live in AGENTS.md (furnace-compiled); this file is the repo-specific map, read on demand.

## Overview

`obsidian-nn-tags` (manifest id `notebook-tags-plugin`, display name "Notebook Tags") is an Obsidian community plugin. It has one job: read tag metadata (icon, color, background color) that the [Notebook Navigator](https://github.com/johansan/obsidian-notebook-navigator) plugin already computes via its public API, and reapply that styling to `#tag` renders everywhere else in Obsidian — reading-view markdown, the live CM6 editor, and frontmatter property pills.

Role in the fleet: a standalone, published Obsidian community plugin (Rob's personal vault tooling), not a Forge/Pantheon service. It has no dependency on the Forge stack — no MCP, no Hades, no Docker/star deployment. `.furnace/pin.toml` (`kit = "code-repo-sdd"`, `provider = "claude"`) marks it as a furnace-tracked repo for governance-pour purposes only.

## Architecture / module map

```
src/main.ts                    Plugin entry point (NotebookTagsPlugin). onload/onunload lifecycle,
                                settings load/save, wires the editor extension + markdown renderer +
                                debounced property-pill refresh on layout-change/file-open.
src/settings.ts                NotebookTagsSettings interface, DEFAULT_SETTINGS, SettingTab
                                (single "enable notebook navigator tags" toggle).
src/tag-renderer.ts             Core rendering logic, three entry points:
                                  - renderMarkdownTags()       registerMarkdownPostProcessor;
                                                                decorates `a.tag` anchors in reading view.
                                  - notebookTagPlugin()        returns a CodeMirror 6 ViewPlugin
                                                                (class TagDecorations) that replaces
                                                                #tag tokens with HashtagWidget in the
                                                                live editor, skipping ranges under an
                                                                active selection/cursor.
                                  - updatePropertyTagPills()   decorates frontmatter `tags` property
                                                                multi-select pills; re-invoked once the
                                                                NN API becomes storage-ready if it wasn't yet.
                                Also owns cleanupPropertyTagPills() (onunload restoration).
src/utils/api-manager.ts       NotebookTagsAPIManager / apiManager singleton. Looks up
                                app.plugins.plugins["notebook-navigator"].api, validates its shape,
                                and caches the result for CHECK_INTERVAL = 5000ms to avoid re-walking
                                the plugin registry on every render call.
src/utils/tag-utils.ts         Pure string/metadata functions: normalizeTag, basenameFromTag,
                                extractTagFromHref, getParentTagLevels, and
                                getTagMetaWithInheritance() — walks parent tag segments
                                (`a/b/c` -> `a/b` -> `a`) to fill in missing color/backgroundColor
                                when a tag has no metadata of its own.
src/utils/dom-utils.ts         DOM-level decorate/restore helpers shared across all three render paths:
                                applyTagStyles, decorateTagElement, storeOriginalTagState,
                                restoreOriginalTagState, sanitizeLog (strips \r\n before logging
                                user-controlled tag text).
src/notebook-navigator.d.ts    Vendored ambient type declarations for Notebook Navigator's public API
                                (NotebookNavigatorAPI, TagMetadata, etc). Third-party file, copied from
                                NN's repo per its own doc comment — do not "fix" its style to match this
                                repo's conventions; diff against upstream if it needs updating.
```

Data flow: `apiManager.getApi()` → `NotebookNavigatorAPI` → `tag-utils.getTagMetaWithInheritance()` resolves `{color, backgroundColor, icon}` for a tag string → `dom-utils.decorateTagElement()` / `applyTagStyles()` mutate the DOM element (text content, `data-*` attributes, inline style properties, an icon `<span>`). Every decorated element gets `storeOriginalTagState()` so `cleanupPropertyTagPills()` / `restoreOriginalTagState()` can undo it on unload.

## Entry points

- **Plugin class**: `NotebookTagsPlugin` in `src/main.ts` (default export), loaded by Obsidian via `manifest.json` (`main: "main.js"`, built from `src/main.ts`).
- **No CLI, no MCP server, no public API of its own** — this plugin only *consumes* another plugin's API; it exposes nothing.
- **Settings UI**: `SettingTab` in `src/settings.ts`, registered via `this.addSettingTab(...)` in `onload()`.
- **Build output**: `main.js` at repo root (esbuild bundle, gitignored, not committed) + `manifest.json` + `styles.css` — the three files Obsidian actually loads.

## Build / Test / Run

Package manager: npm (`package-lock.json` present; `.npmrc` sets `tag-version-prefix=""`).

```bash
npm install              # install deps
npm run dev               # esbuild watch mode (node esbuild.config.mjs)
npm run build              # tsc -noEmit -skipLibCheck && node esbuild.config.mjs production
npm run lint               # eslint .
npm test                   # vitest run --passWithNoTests
npm run version            # version-bump.mjs; bumps manifest.json/versions.json, stages both
```

- Bundler: esbuild (`esbuild.config.mjs`). Entry `src/main.ts` → `main.js`, CJS format, `obsidian`/`electron`/`@codemirror/*`/Node builtins externalized (not bundled — Obsidian provides them at runtime).
- TS config (`tsconfig.json`): strict-ish (`strictNullChecks`, `noImplicitAny`, `noUncheckedIndexedAccess`, `isolatedModules`), target ES6, module ESNext, `moduleResolution: "bundler"`.
- Tests: Vitest, config in `vitest.config.ts` (`include: ["tests/**/*.test.ts"]`). Two suites: `tests/tag-utils.test.ts` (parsing + inheritance) and `tests/dom-utils.test.ts` (DOM helpers).
- Lint: `eslint.config.mts` (flat config, typescript-eslint + `eslint-plugin-obsidianmd`).
- CI runs the same four gates (typecheck → build → lint → test) in two places:
  - `.forgejo/workflows/ci.yml` — self-hosted `nas01` runner, single Node 22 job. This is the repo's real CI on the Forgejo mirror (uses full `https://github.com/...` action URLs since Forgejo has no action registry).
  - `.github/workflows/lint.yml` — GitHub mirror, Node 20/22 matrix, standard `actions/*@v6`.

## Conventions and gotchas

- Indentation is tabs (`.editorconfig`: `indent_style = tab`, `tab_width = 4`), LF line endings, final newline required.
- `src/notebook-navigator.d.ts` is vendored third-party code (GPLv3, copyright Johan Sanneblad) — don't attribute its style/quality to this repo, and re-sync it from upstream NN rather than hand-patching if the API surface changes.
- `apiManager` caches the Notebook Navigator plugin lookup for 5s (`CHECK_INTERVAL`) — a freshly-enabled NN plugin may take up to that long to be picked up by a re-render, by design (avoids re-walking `app.plugins.plugins` on every keystroke/decoration pass).
- Three independent decoration paths (markdown post-processor, CM6 widget, property pills) share `dom-utils.ts` helpers but are otherwise separate code paths — a bug fix in tag rendering usually needs checking against all three contexts, and `tests/` currently covers only the pure-function layer (`tag-utils`, `dom-utils`), not the CM6/markdown-processor integration points in `tag-renderer.ts`.
- All decorated elements are tracked in `plugin.decoratedElements: Set<HTMLElement>` and must be restorable — `cleanupPropertyTagPills()` on `onunload` walks this set and reverses every mutation (text, classes, dataset, inline styles). Any new decoration path must add itself to this set and be revertible, or the plugin will leave orphaned styling behind on disable/reload.
- Metadata inheritance (`getTagMetaWithInheritance`) walks tag segments from most-specific to least, and stops early once both `color` and `backgroundColor` are resolved — it does not merge `icon` from parents (icon is a direct-only property, unlike color/background).
- `manifest.json`'s `id` (`notebook-tags-plugin`) is stable API — never rename once released; `version` there and in `package.json` must stay in sync (enforced manually today, via `npm run version` / `version-bump.mjs`, not by CI).
- `.amazonq/rules/AGENTS.md` is Amazon Q's generic Obsidian-sample-plugin scaffolding guidance (template boilerplate for the "obsidian-sample-plugin" starter), not Forge/Pantheon governance — read it for generic Obsidian-plugin conventions if needed, but it is not this repo's fleet-governance file.

## Related repos

- Depends at runtime on [`obsidian-notebook-navigator`](https://github.com/johansan/obsidian-notebook-navigator) (external, not in this fleet) — this plugin is inert without it (`apiManager.getApi()` returns `undefined` and all render paths no-op / fall back to plain basename text).
- Canonical remote: `https://github.com/robfischer1/obsidian-nn-tags` (per `package.json` `repository`/`homepage`); Forgejo is the CI runner of record via the `.forgejo/workflows/ci.yml` mirror.
