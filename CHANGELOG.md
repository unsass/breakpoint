# Changelog

All notable changes to this project will be documented in this file. See [Conventional Commits](https://conventionalcommits.org) for commit guidelines.

## [2.8.1](https://github.com/unsass/breakpoint/compare/v2.8.0...v2.8.1) (2026-12-16)

### Bug Fixes

* **mixins:** handle zero-width tokens in down(), only() and between() ([a6ac10d](https://github.com/unsass/breakpoint/commit/a6ac10dc9fdfcfbe0e269442d5cbdaa0f38c48fd))

## [2.8.0](https://github.com/unsass/breakpoint/compare/v2.7.0...v2.8.0) (2026-09-18)

### Bug Fixes

* replace deprecated if() syntax in get-prev ([79104ed](https://github.com/unsass/breakpoint/commit/79104ed1b83f0da6137c78f11505fd1cb5bd3bb7))

### Dependencies

* **deps:** require node >=22 ([f4c4db5](https://github.com/unsass/breakpoint/commit/f4c4db506a4df5c8df38fd762cc5a4e197178e28))

## [2.7.0](https://github.com/unsass/breakpoint/compare/v2.6.0...v2.7.0) (2026-06-13)

### Features

* **functions:** add get-prev() to retrieve the preceding token ([c793006](https://github.com/unsass/breakpoint/commit/c79300626636fe76bc4030674b812cd2c613fd14))
* **functions:** sub-pixel precision for max-width bounds ([1803910](https://github.com/unsass/breakpoint/commit/18039109cad2f3c97223c44be5097a3d452f8cff))

### Bug Fixes

* **between:** error when `$min` is not smaller than `$max` ([a0f302c](https://github.com/unsass/breakpoint/commit/a0f302c9fbc4df7565aeb2c2d1414fea42615521))
* **functions:** return null from `get-next()` for unknown token ([e38f1e7](https://github.com/unsass/breakpoint/commit/e38f1e7f42f2d7176b3b7dd66f0b05d79fc0af9e))
* sort breakpoints by value so order-dependent helpers stay correct ([161ab93](https://github.com/unsass/breakpoint/commit/161ab934753a3f7b0565808de5f620537fdc39b3))

## [2.6.0](https://github.com/unsass/breakpoint/compare/v2.5.1...v2.6.0) (2026-01-05)

### Features

* use the plain-CSS if() syntax ([5c4a1ab](https://github.com/unsass/breakpoint/commit/5c4a1ab1c2a74a987d399cfbcc923d23a5cdd062))

### Dependencies

* **deps:** bump to `sass` 1.97.1 ([3a17ad6](https://github.com/unsass/breakpoint/commit/3a17ad616fad9d87aa097b8fa6f8da823894cde8))

## [2.5.1](https://github.com/unsass/breakpoint/compare/v2.5.0...v2.5.1) (2025-06-13)

* fix: don't use global built-in function call ([32ae4ad](https://github.com/unsass/breakpoint/commit/32ae4ad))
* chore(deps): bump to `vitest` 3.2.3 ([2cc12d9](https://github.com/unsass/breakpoint/commit/2cc12d9))

## [2.5.0](https://github.com/unsass/breakpoint/compare/v2.4.0...v2.5.0) (2025-05-02)

* build(deps): bump to `sass` 1.71.1 ([a86523c](https://github.com/unsass/breakpoint/commit/a86523c))
* feat(deps): drop node 16 for node 18 ([3e0e13e](https://github.com/unsass/breakpoint/commit/3e0e13e))

## [2.4.0](https://github.com/unsass/breakpoint/compare/v2.3.0...v2.4.0) (2023-09-11)


### Features

* **function:** add `get-next()` to public ([95eb60b](https://github.com/unsass/breakpoint/commit/95eb60baad56668132478f57c0750f8d2ac3cafa))


### Build System

* **deps:** bump to `sass` 1.66.1 ([64126cd](https://github.com/unsass/breakpoint/commit/64126cdba032ad8cb1f256a11319c4bb3e9853e6))
* **deps:** prevent dependencies vulnerabilities ([04f8a67](https://github.com/unsass/breakpoint/commit/04f8a67c503ba2690afac850bfbd3a3bfdf0c54d))

## [2.3.0](https://github.com/unsass/breakpoint/compare/v2.2.0...v2.3.0) (2023-03-06)


### Features

* **deps:** bump to `sass` 1.58.3 ([4729688](https://github.com/unsass/breakpoint/commit/47296884d8941eec9955770960fdd6ad959bc66b))


### Build System

* **deps:** bump `sass` 1.53.0 ([f3cb227](https://github.com/unsass/breakpoint/commit/f3cb2274f5637cf41d09fb52a50f6cd7ce036b64))

## [2.2.0](https://github.com/unsass/breakpoint/compare/v2.1.2...v2.2.0) (2022-08-25)


### Features

* **get-screens:** add `exclude` option ([84fbb0b](https://github.com/unsass/breakpoint/commit/84fbb0bacef95b4e06f2c2eb73b73a75faa44db9)), closes [#43](https://github.com/unsass/breakpoint/issues/43)

## [2.1.2](https://github.com/unsass/breakpoint/compare/v2.1.1...v2.1.2) (2022-08-19)


### Bug Fixes

* packages vulnerabilities ([0c9ccef](https://github.com/unsass/breakpoint/commit/0c9ccef96576a31d57ea9af0ac4365a2e886c854))

## [2.1.1](https://github.com/unsass/breakpoint/compare/v2.1.0...v2.1.1) (2022-07-22)


### Bug Fixes

* remove unneeded dependencies ([09ae79f](https://github.com/unsass/breakpoint/commit/09ae79f3d8c59544e3d67fb27f2a3b37b90525ee))

## [2.1.0](https://github.com/unsass/breakpoint/compare/v2.0.0...v2.1.0) (2022-06-14)


### Features

* **functions:** add `get-screens` ([2ee5651](https://github.com/unsass/breakpoint/commit/2ee565137a31c5c25df2bf342434b498156df712))

## [2.0.0](https://github.com/unsass/breakpoint/compare/v1.0.0...v2.0.0) (2022-06-10)


### ⚠ BREAKING CHANGES

* move main files on `src` folder

### Code Refactoring

* move main files on `src` folder ([3307439](https://github.com/unsass/breakpoint/commit/3307439cb7fb7b6d4a67b32eabcbff19c604ccb6))

## 1.0.0 (2022-02-28)


### Features

* **config:** add mixin ([7816aeb](https://github.com/unsass/breakpoint/commit/7816aeb4f4dc16c10eec64f192ca4875aa0a3bd6))
* **up, down, only, between:** add main mixins ([e005c32](https://github.com/unsass/breakpoint/commit/e005c32a300ecf8185335dc03d199bd4265a5b50))


### Code Refactoring

* clean variables ([d2b6579](https://github.com/unsass/breakpoint/commit/d2b6579d8c7482dceded8230cbc6d64f44dd2d41))
* **config:** rename `$from-scratch` to `$reset` ([ff8628e](https://github.com/unsass/breakpoint/commit/ff8628ef5169f9a87cd73db199e919b7b81d3efc))
