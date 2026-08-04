# AGENTS.md

## Cursor Cloud specific instructions

### What this repo is
`tokyo-night-orca-theme` is a **frontend-only visual theme plugin** for the [Orca Notes](https://www.orca-studio.com/orcanote/) desktop app. There is **no backend, database, server, or API**. The "product" is a CSS theme plus a small TypeScript plugin entry (`src/main.ts`) that registers the theme with the Orca host at runtime. `react`/`valtio` are peer deps provided by the Orca host and are externalized in the Vite build, not bundled.

### Build / lint / run commands
All commands are already documented in `README.md` and `package.json` scripts; use those. The relevant ones:
- `npm run build:css` — concatenates `src/theme-css/*` into `public/tokyo-night.css` per `src/theme-css/manifest.json`.
- `npm run build` — `build:css` → `tsc` type-check → `vite build` (library mode → `dist/index.js`) → `postbuild` copies the CSS to `dist/`.
- `npm run lint:css` — Stylelint over `src/theme-css/**/*.css`.
- `npm run check` — full build + lint.
- `npm run dev` — runs `build:css` then the Vite dev server on `http://localhost:5173`.

### Non-obvious gotchas
- **No lockfile is committed** (`package-lock.json` is gitignored), so use `npm install`, not `npm ci`.
- **`npm run dev` has no `index.html`**, so the dev-server root (`/`) shows nothing useful. The compiled theme is served from `public/` at **`/tokyo-night.css`**. To visually verify the theme in the cloud VM, serve that CSS and apply it to Orca-like markup (elements using `--orca-color-*` variables and `.orca-*` class names under an `#app` / `#main` container).
- **True end-to-end testing requires the Orca Notes desktop app**, which is an external, closed-source host that is not available in the cloud VM and cannot run headlessly. In-VM verification is limited to building the plugin and rendering the compiled CSS against Orca-like markup.
- **Light/Dark switching is automatic** via `@media (prefers-color-scheme: dark)` in `src/theme-css/tokens.css`; there is no manual toggle. To preview dark mode in a browser, emulate `prefers-color-scheme: dark` (e.g. Chrome DevTools → Rendering).
- `public/tokyo-night.css` is a committed build artifact; running `build:css` regenerates it in place.
