# Changelog

## [1.6.5](https://github.com/alrayyes/gwttr/compare/v1.6.4...v1.6.5) (2026-12-06)


### Bug Fixes

* **ci:** name the Pages artifact per attempt so a re-run can deploy ([12233b6](https://github.com/alrayyes/gwttr/commit/12233b611361100bac89d1420f1feba68133cb2c))

## [1.6.4](https://github.com/alrayyes/gwttr/compare/v1.6.3...v1.6.4) (2026-12-06)


### Bug Fixes

* keep Biome on code files and markdownlint in lint:md ([a23ef01](https://github.com/alrayyes/gwttr/commit/a23ef01dffaba645e5331dd6b7d33a4a63126e5a))

## [1.6.3](https://github.com/alrayyes/gwttr/compare/v1.6.2...v1.6.3) (2026-10-27)


### Bug Fixes

* **lint:** leave markdown to markdownlint ([2a3f53e](https://github.com/alrayyes/gwttr/commit/2a3f53ecf5d751227ab572977acda90c0a2f20db))

## [1.6.2](https://github.com/alrayyes/gwttr/compare/v1.6.1...v1.6.2) (2026-10-16)


### Bug Fixes

* **ci:** keep one tool's error from hiding behind another's advisories ([1e549d4](https://github.com/alrayyes/gwttr/commit/1e549d4ca1f752d3f124e844dce7a16a4f1a92f8))
* **ci:** label the advisory ticket bug only ([d759ac1](https://github.com/alrayyes/gwttr/commit/d759ac13889c5ced5b068093f9489be8aa01ce73))
* **ci:** run the audit gates when the changes job fails ([b9b4d11](https://github.com/alrayyes/gwttr/commit/b9b4d1185ed349e39632ff3ac3d02159d3b60c47))

## [1.6.1](https://github.com/alrayyes/gwttr/compare/v1.6.0...v1.6.1) (2026-10-15)


### Bug Fixes

* **ci:** run release-auto-merge when the autorelease label is added ([84c20a5](https://github.com/alrayyes/gwttr/commit/84c20a5ce021fb2cd0222723620bb08726d30b3f)), closes [#342](https://github.com/alrayyes/gwttr/issues/342)

## [1.6.0](https://github.com/alrayyes/gwttr/compare/v1.5.3...v1.6.0) (2026-10-09)


### Features

* **ci:** publish test and coverage reports to GitHub Pages ([f9e8dcc](https://github.com/alrayyes/gwttr/commit/f9e8dcc569fb2e66587ac939df6ca01679d97b82))

## [1.5.3](https://github.com/alrayyes/gwttr/compare/v1.5.2...v1.5.3) (2026-10-09)


### Bug Fixes

* **deps:** clear bun audit advisories ([816110d](https://github.com/alrayyes/gwttr/commit/816110dcdc8c345fee98363f14ee98908265c505)), closes [#328](https://github.com/alrayyes/gwttr/issues/328)

## [1.5.2](https://github.com/alrayyes/gwttr/compare/v1.5.1...v1.5.2) (2026-10-09)


### Bug Fixes

* **deps:** bump lefthook golang image to 1.27.2 ([3e220cd](https://github.com/alrayyes/gwttr/commit/3e220cdb462a0d5cb22f8f382651b971a4268cdb)), closes [#329](https://github.com/alrayyes/gwttr/issues/329)

## [1.5.1](https://github.com/alrayyes/gwttr/compare/v1.5.0...v1.5.1) (2026-10-09)


### Bug Fixes

* **deps:** bump Go to 1.27.2 ([7e7abe8](https://github.com/alrayyes/gwttr/commit/7e7abe8ca9ca0dc12053c10f2d8fd70bc114ac16))

## [1.5.0](https://github.com/alrayyes/gwttr/compare/v1.4.8...v1.5.0) (2026-09-14)


### Features

* **docker:** publish a multi-arch image alongside the binaries ([349803d](https://github.com/alrayyes/gwttr/commit/349803d02ba9989e3b915d2a251b534a7ea9fa68))

## [1.4.8](https://github.com/alrayyes/gwttr/compare/v1.4.7...v1.4.8) (2026-09-14)


### Bug Fixes

* **ci:** bump pinned govulncheck to v1.8.0 ([ef74292](https://github.com/alrayyes/gwttr/commit/ef74292412beefa13854c6bcfd1c1e6f8bdb6dee))
* **lint:** dedupe formatters and add missing linter thresholds ([07be883](https://github.com/alrayyes/gwttr/commit/07be883ba75e6662bf2bf094986d44b4458af8b6))

## [1.4.7](https://github.com/alrayyes/gwttr/compare/v1.4.6...v1.4.7) (2026-09-14)


### Bug Fixes

* **go:** bump go.mod off the EOL 1.24 line to 1.27.1 ([37d5f50](https://github.com/alrayyes/gwttr/commit/37d5f507eb89fc63e8aecba0dcc57fe1f79234be))

## [1.4.6](https://github.com/alrayyes/gwttr/compare/v1.4.5...v1.4.6) (2026-09-10)


### Bug Fixes

* **ci:** report_type, not report-type ([1d7c5b4](https://github.com/alrayyes/gwttr/commit/1d7c5b41ee2a625efee0d772586da81c07de9b67))

## [1.4.5](https://github.com/alrayyes/gwttr/compare/v1.4.4...v1.4.5) (2026-09-10)


### Bug Fixes

* **deps:** override fast-uri, js-yaml, and smol-toml advisories ([c1205d4](https://github.com/alrayyes/gwttr/commit/c1205d42a8d2a729502238c0cb46fb4153bd6381))

## [1.4.4](https://github.com/alrayyes/gwttr/compare/v1.4.3...v1.4.4) (2026-09-04)


### Bug Fixes

* **ci:** retry the Vale and ltex-cli-plus release downloads in prose.yml ([803b3e0](https://github.com/alrayyes/gwttr/commit/803b3e0234bb6c42e5e233a02ff4220c92003f27)), closes [#278](https://github.com/alrayyes/gwttr/issues/278)

## [1.4.3](https://github.com/alrayyes/gwttr/compare/v1.4.2...v1.4.3) (2026-09-02)


### Bug Fixes

* **ci:** release-auto-merge uses --rebase, matching this repo's settings ([5dc697f](https://github.com/alrayyes/gwttr/commit/5dc697fba74f8333b34d0bc7ef7d8e66c2f5a08e)), closes [#270](https://github.com/alrayyes/gwttr/issues/270)

## [1.4.2](https://github.com/alrayyes/gwttr/compare/v1.4.1...v1.4.2) (2026-09-02)


### Bug Fixes

* **ci:** gate Dependabot auto-merge on patch/minor only ([0167430](https://github.com/alrayyes/gwttr/commit/0167430f0e3cc1f18f9410a03877451087ad0604)), closes [#267](https://github.com/alrayyes/gwttr/issues/267)

## [1.4.1](https://github.com/alrayyes/gwttr/compare/v1.4.0...v1.4.1) (2026-08-13)


### Bug Fixes

* let biome read the gitignore ([7a7fee8](https://github.com/alrayyes/gwttr/commit/7a7fee8bcd51a50f26e278e9903b0413e6d79010)), closes [#246](https://github.com/alrayyes/gwttr/issues/246)

## [1.4.0](https://github.com/alrayyes/gwttr/compare/v1.3.0...v1.4.0) (2026-08-12)


### Features

* report the version ([1819985](https://github.com/alrayyes/gwttr/commit/181998580652fa4ff22face34cbf2a8c6f212adc))

## [1.3.0](https://github.com/alrayyes/gwttr/compare/v1.2.3...v1.3.0) (2026-08-12)


### Features

* take the location as an argument ([e672908](https://github.com/alrayyes/gwttr/commit/e67290819a6380a0396769a3b73fa69ba6c7671f)), closes [#210](https://github.com/alrayyes/gwttr/issues/210)

## [1.2.3](https://github.com/alrayyes/gwttr/compare/v1.2.2...v1.2.3) (2026-08-12)


### Bug Fixes

* check the prose as British English ([f0e74db](https://github.com/alrayyes/gwttr/commit/f0e74db87750589d9aa334c8066516b56dc75f0e))
* remove the release that never happened ([f535e54](https://github.com/alrayyes/gwttr/commit/f535e54bec2977f14dec8898596a0885c10ff217)), closes [#231](https://github.com/alrayyes/gwttr/issues/231)
* run ltex against its own bundled jdk ([eed5b6b](https://github.com/alrayyes/gwttr/commit/eed5b6b7293c55b8112e4185351492dd8be1ffa9))

## [1.2.2](https://github.com/alrayyes/gwttr/compare/v1.2.1...v1.2.2) (2026-08-12)


### Bug Fixes

* remove duplicate with block in build.yml ([3e7e2ca](https://github.com/alrayyes/gwttr/commit/3e7e2caddf0ac8af00b5fed6b8afacd4a73c13d2))

## [1.2.1](https://github.com/alrayyes/gwttr/compare/v1.2.0...v1.2.1) (2026-08-12)


### Bug Fixes

* **ci:** use latest golangci-lint version in pipeline ([84278c0](https://github.com/alrayyes/gwttr/commit/84278c0c206c878e11feb1e9b281f5dae169d221))
* restage what the pre-commit hooks fix ([bb9081c](https://github.com/alrayyes/gwttr/commit/bb9081cd6010afebe1f8f5565d1c3dde4298acdf))

## [1.2.0](https://github.com/alrayyes/gwttr/compare/v1.1.0...v1.2.0) (2025-02-18)


### Features

* set timeout to 5 seconds ([e71b00c](https://github.com/alrayyes/gwttr/commit/e71b00cf67a1f435761ce8f31e7de61076fe392f))

## [1.1.0](https://github.com/alrayyes/gwttr/compare/v1.0.0...v1.1.0) (2025-02-16)


### Features

* return the actual weather for Honolulu ([60db99c](https://github.com/alrayyes/gwttr/commit/60db99cccdb48b4601272e4779852754557c8973))

## 1.0.0 (2025-02-14)


### Features

* tell the user we have no idea what the weather is ([0086e02](https://github.com/alrayyes/wttr/commit/0086e02c25f3ed0159e40a15b3b0fb23540181da))
