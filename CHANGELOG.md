## 2.0.1

- Update `@jo-hemphill/favigen` to 2.0.2. Rendering fixes can change icon hashes. Deploy generated icons and HTML together.
- Document how to include generated icon links in Laravel Blade and Rails ERB templates using `inject: false` and `htmlFragment`.
- Expand Vite 7 and 8 tests for backend builds, relative links, development proxies and conflicting output paths. Verify the installed renderer version in packed npm consumers.
- Update development tooling and group routine npm dependency updates.

## 2.0.0

- Generate browser and Apple touch icons with `@jo-hemphill/favigen` 2.0.0 from the npm registry, including filesystem-backed render caching.
- Serve generated icons in dev, recover from source edits or deletion, and resolve final build URLs for root, subpath, relative, and CDN deployments.
- Add optional app icons, basic manifest generation, typed companion handoff, and backend HTML fragments.
- Preserve authored icon links and detect conflicting output paths. See the README for migration from the legacy configuration.
- Require Node 22.12+ and Vite 7.3+ or 8.3+ within those majors.

## [1.0.8](https://github.com/josh-hemphill/vite-plugin-favicon/compare/v1.0.7...v1.0.8) (2021-05-13)


### Bug Fixes

* :bug: don't fail on missing options ([e19a01e](https://github.com/josh-hemphill/vite-plugin-favicon/commit/e19a01ed7fe84bba040f88cc260b479e4d276c94))

## [1.0.7](https://github.com/josh-hemphill/vite-plugin-favicon/compare/v1.0.6...v1.0.7) (2021-05-06)


### Bug Fixes

* :bug: files html refs were not being updated ([7c9c534](https://github.com/josh-hemphill/vite-plugin-favicon/commit/7c9c5348aa2cdd873ac622daee6fc95f0c868645))

## [1.0.6](https://github.com/josh-hemphill/vite-plugin-favicon/compare/v1.0.5...v1.0.6) (2021-05-05)


### Bug Fixes

* :bug: favicons-webpack-plugin config compat ([f148f16](https://github.com/josh-hemphill/vite-plugin-favicon/commit/f148f16ba8e70938ce225053784e54afd0745024))

## [1.0.5](https://github.com/josh-hemphill/vite-plugin-favicon/compare/v1.0.4...v1.0.5) (2021-05-05)

### Bug Fixes

  * :bug: fix spelling of config ([81339dc](https://github.com/josh-hemphill/vite-plugin-favicon/commit/81339dc29838b90b7b2e280c40420daba9ec233d))

## [1.0.4](https://github.com/josh-hemphill/vite-plugin-favicon/compare/v1.0.3...v1.0.4) (2021-05-05)

### Bug Fixes

  * :bug: Fix types inclusion ([643eedc](https://github.com/josh-hemphill/vite-plugin-favicon/commit/643eedc1944abc73c05d371869eb60c493142fdb))

## [1.0.3](https://github.com/josh-hemphill/vite-plugin-favicon/compare/v1.0.2...v1.0.3) (2021-05-05)

### Bug Fixes

  * :bug: fix external type inclusion ([c75c979](https://github.com/josh-hemphill/vite-plugin-favicon/commit/c75c979c192126fffd3a46dc98a60e265eb3972b))

## [1.0.2](https://github.com/josh-hemphill/vite-plugin-favicon/compare/v1.0.1...v1.0.2) (2021-05-05)

### Bug Fixes

  * :bug: fix publish ci and description ([d425edd](https://github.com/josh-hemphill/vite-plugin-favicon/commit/d425edd85ceab784da6d3bc5967c0cc9e1a30af5))

## [1.0.1](https://github.com/josh-hemphill/vite-plugin-favicon/compare/v1.0.0...v1.0.1) (2021-05-05)

### Bug Fixes

  * fix ci script ([0a83111](https://github.com/josh-hemphill/vite-plugin-favicon/commit/0a831116640aa2ce15ce78de7151873c24b87870))

# 1.0.0 (2021-05-04)

### Features

  * :sparkles: Intial commit ([ff5b5a0](https://github.com/josh-hemphill/vite-plugin-favicon/commit/ff5b5a0d64b073f36c5a1e767de25e58b373453c))
