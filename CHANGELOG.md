# Changelog

## [0.1.3](https://github.com/workos/authkit-electron/compare/v0.1.2...v0.1.3) (2026-12-10)


### Bug Fixes

* **deps:** Bump @workos/authkit-session to ^0.9.1 ([#22](https://github.com/workos/authkit-electron/issues/22)) ([dfa53d7](https://github.com/workos/authkit-electron/commit/dfa53d7d26a58342ef25e17265fcfb24a6c26621))
* **deps:** bump @workos/authkit-session to ^0.9.2 ([#25](https://github.com/workos/authkit-electron/issues/25)) ([03fc154](https://github.com/workos/authkit-electron/commit/03fc1540d2b9940c3354a5443fc13736be175b85))
* **deps:** bump @workos/authkit-session to ^0.9.3 ([#26](https://github.com/workos/authkit-electron/issues/26)) ([f5aa9b5](https://github.com/workos/authkit-electron/commit/f5aa9b5f9dd91009187e5dfaa939331dc41b40f8))
* trigger release PR checks with SDK App token ([#18](https://github.com/workos/authkit-electron/issues/18)) ([84cf42d](https://github.com/workos/authkit-electron/commit/84cf42d57647c5991ad9373b82d993c56a6d5ed4))

## [0.1.2](https://github.com/workos/authkit-electron/compare/v0.1.1...v0.1.2) (2026-08-14)


### Bug Fixes

* add repository field so provenance validation passes ([#13](https://github.com/workos/authkit-electron/issues/13)) ([d4133cd](https://github.com/workos/authkit-electron/commit/d4133cd221a44293262c7986e61b104a6b769235))

## [0.1.1](https://github.com/workos/authkit-electron/compare/v0.1.0...v0.1.1) (2026-08-14)


### Bug Fixes

* refuse to claim http(s) as a deep-link protocol ([#11](https://github.com/workos/authkit-electron/issues/11)) ([e73bde0](https://github.com/workos/authkit-electron/commit/e73bde05f479c6bc526ba6c10339a20dd73797ce))

## 0.1.0 (2026-08-11)


### Features

* add types-only /globals subpath export for non-React renderers ([8c3d00c](https://github.com/workos/authkit-electron/commit/8c3d00c01018d22259b3187dc9a068a4556b8023))
* ceremony, deep-link & IPC (Phase 2) ([3f78373](https://github.com/workos/authkit-electron/commit/3f78373e74366151a885033b3f027ab2e13f3c85))
* core session engine (Phase 1) ([ce5589a](https://github.com/workos/authkit-electron/commit/ce5589afadd6f6ad58fbc04749155473612016bc))
* example app + automated e2e (Phase 5) ([e66d16b](https://github.com/workos/authkit-electron/commit/e66d16b9c5405f3bb720d67845d2511df8d0badc))
* in-app window ceremony mode (Phase 4) ([101ea0e](https://github.com/workos/authkit-electron/commit/101ea0e0e6fff16556c7f1ea6ace9a919b480c61))
* React renderer bindings (Phase 3) ([bc60ba1](https://github.com/workos/authkit-electron/commit/bc60ba18deb6c17a886cedd9238845abdd617060))
* surface sign-in failures + add release-please automation ([#1](https://github.com/workos/authkit-electron/issues/1)) ([06f042b](https://github.com/workos/authkit-electron/commit/06f042b5484cd8785b8138d5cd7ca89df15ecfaa))


### Bug Fixes

* defer keychain read so createAuthKit() runs before app.whenReady() ([d9f82de](https://github.com/workos/authkit-electron/commit/d9f82de365773576c34720f702c00857f27b6c67))
* **example:** honor MAIN_VITE_AUTHKIT_CEREMONY from .env for ceremony mode ([a5b8811](https://github.com/workos/authkit-electron/commit/a5b88117ea11ea906b7e8715237d5118a94ff5f0))
* validate clientId at construction and end hosted session on signOut ([53642f0](https://github.com/workos/authkit-electron/commit/53642f093edac00f6d33859af4c5c881c2adff9b))
