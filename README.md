# Vite plugin favicon

Generate browser and Apple touch icons from one local image. The plugin serves them in Vite dev, emits them in production builds, and inserts the relevant links into Vite’s HTML. App icons and web app manifests are opt-in.

## Quick start

Install the 2.x release from npm.

```sh
npm install --save-dev vite-plugin-favicon@^2
```

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import { ViteFaviconsPlugin as favicons } from 'vite-plugin-favicon'

export default defineConfig({
  plugins: [favicons({ source: './src/brand.svg' })],
})
```

Use Node 22.12 or later and Vite 7.3+ or 8.3+ within those majors. The release matrix covers Node 22 and 24, with a Node 26 compatibility job. The plugin also exports a callable CommonJS entry with `.default` and `.ViteFaviconsPlugin` aliases.

If a Vite starter already includes `<link rel="icon" href="/vite.svg">`, remove it to display generated icons. Existing favicon and Apple touch links take precedence independently. A public `favicon.ico` can coexist with the generated, namespaced icons.

`favicons()` discovers `assets/logo.svg` or `assets/logo.png` when exactly one exists. Explicit paths are relative to Vite’s `root`, and absolute local paths work for shared assets. Supply a self-contained SVG with outlined text, or a static PNG, JPEG, or WebP. Choose a square SVG or a PNG of at least 512 × 512 for app icons.

## Profiles and output

| Target IDs | Files |
| --- | --- |
| `favicon.ico`, `favicon.32`, `favicon.48`, `touch.180` | Default `web` profile. A 16/32/48 px ICO, two PNG favicons, and a 180 px Apple touch PNG. |
| `app.any.192`, `app.any.512`, `app.maskable.192`, `app.maskable.512` | Added in the `pwa` profile. App icons for a manifest owner. |

- `ids` selects specific targets from the profile. `render` sets common fit, crop, padding, background, resampling and trim. `variants` overrides a role, and `targets` overrides a target ID. Each can use separate source artwork at the role or target level.
- `outputDir` defaults to `<build.assetsDir>/favicons`, relative to the output directory. Target `name` sets the logical name. Emitted filenames include a content digest. `rootIco: true` adds the selected ICO at the stable path `favicon.ico` in place of its digested copy.
- `cache` uses Vite’s cache directory by default. Pass a custom directory or `false`. URL or output-name changes reuse cached pixel work.
- `inject: false` leaves links to the app. Emitted assets and configured manifest or fragment files remain available.
- URLs follow Vite’s `base` and the referencing HTML or manifest location. With `experimental.renderBuiltUrl`, supply a synchronous `resolveIconUrl({ outputFileName, referrerFile, defaultUrl })` that returns a static URL.

A dev source error preserves the last working icon set. On initial failure, fix the path or image in the logged diagnostic to restore generated links. Build errors fail the command. A late Vite failure can clear `dist`, so stage deployments separately when preserving the previous tree matters. Public or pipeline-owned paths that collide with generated outputs produce a diagnostic.

## App manifests and backend HTML

```ts
favicons({
  source: './src/brand.svg',
  manifest: { mode: 'basic', name: 'Shop', themeColor: '#182230' },
  variants: { favicon: { source: './src/small-mark.png', trim: true } },
})
```

The basic helper enables the `pwa` profile by default and emits one `manifest.webmanifest`. Its launch and scope default to the app root. For a full CDN base, set `manifest.appBase` to the absolute app deployment directory and serve the manifest from that origin. The helper remaps launch and scope to the local Vite mount in dev. Service workers remain the app’s responsibility.

Use `profile: 'pwa'` with the default `manifest: false` when a companion such as Vite PWA emits the manifest. A companion that needs the generated icon URLs can read `plugin.api.favigen` from the `vite-plugin-favicon` producer in `configResolved`. In dev, await `getDevIcons()`. In build, put the companion after the producer in normal plugin order. Call `resolveBuildIcons({ referrerFile, readAsset })` in its post-ordered `generateBundle` before the plugin’s post-enforced validator. Pass the output-relative path of the companion’s manifest as `referrerFile` and read the current asset bytes from the bundle. A companion can declare `plugin.api.favigenManifest = { version: 1, owner: 'name' }` to detect a competing manifest owner. See the [companion example](docs/vite-favicon-plan.md#manifest-and-backend-integrations).

### Laravel and Rails templates

Use `inject: false` to leave your HTML alone. Add `htmlFragment` to generate a partial containing the icon links and, if enabled, the basic manifest link. This works with a JavaScript-only client entry.

```ts
import { defineConfig } from 'vite'
import { ViteFaviconsPlugin as favicons } from 'vite-plugin-favicon'

export default defineConfig({
  base: '/build/',
  publicDir: false,
  build: { outDir: 'public/build', rollupOptions: { input: 'src/main.js' } },
  plugins: [favicons({
    source: './src/brand.svg',
    inject: false,
    htmlFragment: { file: 'meta/icons.html', referrerFile: 'index.html' },
  })],
})
```

Deploy `public/build/meta/icons.html` with the icons from the same build. Include it inside the layout’s `<head>` using one of the following examples. Both render raw HTML, so read only a trusted build artifact at a fixed path.

**Laravel Blade**

```blade
{!! file_get_contents(public_path('build/meta/icons.html')) !!}
```

**Rails ERB**

```erb
<%= raw File.read(Rails.public_path.join("build", "meta", "icons.html")) %>
```

In development, Vite serves the partial over HTTP without writing a file. Have the backend fetch `/build/meta/icons.html` from your configured Vite server when rendering the layout. Proxy the linked `/build/` asset requests to Vite too, preserving the prefix. Skip the filesystem include in this mode.

The root-relative base above works across routes. With `base: './'`, set `referrerFile` to the consuming document’s output path. For example, `shop/help/index.html` needs links starting with `../../` even when the partial lives in `meta/`. Use a shared root-relative base if the layout serves pages at different depths.

## Upgrading from 1.0.8

| 1.x usage | 2.x equivalent |
| --- | --- |
| Default or named import, positional logo, `{ logo }`, `inject` | Still supported. Prefer `{ source }` for new configs. Paths now use Vite’s `root`. |
| `projectRoot`, inferred app name | Set Vite’s `root` for the app or set an absolute image path. Set the app name in your manifest config. |
| `favicons` renderer options | Use `profile`, `ids`, `render`, `variants` and `targets`. Keep authored assets for legacy vendor formats and startup screens. |
| `outputPath`, `publicPath`, `prefix` | Use `outputDir` for output filenames and Vite’s `base` for serving paths. |
| Automatically generated manifest or hardcoded URLs | Enable basic mode or configure a manifest owner. Use the generated links or companion API for content-digested paths. |
| Vite below 7.3 or Node below 22.12 | Stay on 1.x while upgrading the application. |

The plugin uses the published [`@jo-hemphill/favigen` 2.0.2](https://www.npmjs.com/package/@jo-hemphill/favigen/v/2.0.2). It processes raster images with Jimp and uses WebAssembly codecs for SVG and WebP. The plugin loads Favigen through Vite’s async configuration hook, so CommonJS Vite configs can still call the plugin factory directly.

## Verify locally

```sh
npm ci
npm test
npm run test:package
```
