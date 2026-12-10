---
title: Changelog
nav_order: 7
---

# Changelog

## [0.5.0](https://github.com/sandovaldavid/obsidian-docs-mcp/compare/v0.4.1...v0.5.0) (2026-12-10)


### Features

* add skill and plugin install for claude, codex, antigravity ([#71](https://github.com/sandovaldavid/obsidian-docs-mcp/issues/71)) ([bbb63fd](https://github.com/sandovaldavid/obsidian-docs-mcp/commit/bbb63fd7a45f72c430b22051732afcc7648d2873))
* add test suite and retrieval quality evaluation harness ([#69](https://github.com/sandovaldavid/obsidian-docs-mcp/issues/69)) ([2c089cb](https://github.com/sandovaldavid/obsidian-docs-mcp/commit/2c089cbc7cbb1d3e2a6605fcc23dc0af1325d4f6))

## [0.4.1](https://github.com/sandovaldavid/obsidian-docs-mcp/compare/v0.4.0...v0.4.1) (2026-07-12)


### Bug Fixes

* **indexer:** delete stale wal/shm after prebuilt download ([#65](https://github.com/sandovaldavid/obsidian-docs-mcp/issues/65)) ([4494feb](https://github.com/sandovaldavid/obsidian-docs-mcp/commit/4494febc0534d2b66358c2010040138138c839c7))

## [0.4.0](https://github.com/sandovaldavid/obsidian-docs-mcp/compare/v0.3.3-beta...v0.4.0) (2026-07-12)


### Features

* **indexer:** configurable folder filtering, prebuilt index, and match percentage ([#48](https://github.com/sandovaldavid/obsidian-docs-mcp/issues/48)) ([3fbc121](https://github.com/sandovaldavid/obsidian-docs-mcp/commit/3fbc121be57d0b152c05c990d8881a38c4280b73))


### Bug Fixes

* **server:** fix nuget project url and license ([#47](https://github.com/sandovaldavid/obsidian-docs-mcp/issues/47)) ([542729b](https://github.com/sandovaldavid/obsidian-docs-mcp/commit/542729ba55ae32bb51f7857dec6fc9706c1bfcc3))

## [0.3.3-beta](https://github.com/sandovaldavid/obsidian-docs-mcp/compare/v0.3.2-beta...v0.3.3-beta) (2026-07-11)


### Bug Fixes

* **github:** sync develop on every push to main ([#39](https://github.com/sandovaldavid/obsidian-docs-mcp/issues/39)) ([2fef10a](https://github.com/sandovaldavid/obsidian-docs-mcp/commit/2fef10ae5b3cec6e20a0adeb899b6a4929d19602))

## [0.3.2-beta](https://github.com/sandovaldavid/obsidian-docs-mcp/compare/v0.3.1-beta...v0.3.2-beta) (2026-07-11)


### Bug Fixes

* **github:** route changelog sync through a pr ([#32](https://github.com/sandovaldavid/obsidian-docs-mcp/issues/32)) ([6572422](https://github.com/sandovaldavid/obsidian-docs-mcp/commit/65724224edb8cac94f0c81162a6b1312ed01dcf8))

## [0.3.1-beta](https://github.com/sandovaldavid/obsidian-docs-mcp/compare/v0.3.0-beta...v0.3.1-beta) (2026-07-11)


### Bug Fixes

* **deps:** pin patched SQLitePCLRaw native library ([4f03a41](https://github.com/sandovaldavid/obsidian-docs-mcp/commit/4f03a4187b315fa94073f5aa04d68e606ec43403))
* **docs:** fix code contrast and diagram overlap ([#28](https://github.com/sandovaldavid/obsidian-docs-mcp/issues/28)) ([1614980](https://github.com/sandovaldavid/obsidian-docs-mcp/commit/1614980cd6f99b2d877ba3acf38429d65d1a3047))
* **github:** mark beta releases as GitHub prerelease ([#27](https://github.com/sandovaldavid/obsidian-docs-mcp/issues/27)) ([630b712](https://github.com/sandovaldavid/obsidian-docs-mcp/commit/630b712d04148c324a52380c7ef2c822929e33e4))

## [0.3.0-beta](https://github.com/sandovaldavid/obsidian-docs-mcp/compare/v0.2.0-beta...v0.3.0-beta) (2026-07-11)


### Features

* **github:** auto-open main-to-develop sync pr after release ([#23](https://github.com/sandovaldavid/obsidian-docs-mcp/issues/23)) ([38bae98](https://github.com/sandovaldavid/obsidian-docs-mcp/commit/38bae988dae010dd99b3f90122b737677de81c5a))
* **site:** redesign home page as a custom landing page ([#17](https://github.com/sandovaldavid/obsidian-docs-mcp/issues/17)) ([33a11c8](https://github.com/sandovaldavid/obsidian-docs-mcp/commit/33a11c8d62c468a2d7bff716f13442a920186994))


### Bug Fixes

* **github:** pass explicit repo to gh workflow run calls ([#18](https://github.com/sandovaldavid/obsidian-docs-mcp/issues/18)) ([928cd79](https://github.com/sandovaldavid/obsidian-docs-mcp/commit/928cd79da46c80c25a446d7368c46b876072654b))

## [0.2.0-beta](https://github.com/sandovaldavid/obsidian-docs-mcp/compare/v0.1.0-beta...v0.2.0-beta) (2026-07-11)


### Features

* **server:** add obsidian docs mcp server ([80d722c](https://github.com/sandovaldavid/obsidian-docs-mcp/commit/80d722c52dbe230ee98078fae15f9688b6aa3e78))
* **site:** add favicon and mermaid architecture diagrams ([#14](https://github.com/sandovaldavid/obsidian-docs-mcp/issues/14)) ([b82ecf0](https://github.com/sandovaldavid/obsidian-docs-mcp/commit/b82ecf0023a0737277556d04e930d16eea07eb1f))


### Bug Fixes

* **github:** drop broken --no-build from pack step ([#3](https://github.com/sandovaldavid/obsidian-docs-mcp/issues/3)) ([6d83afa](https://github.com/sandovaldavid/obsidian-docs-mcp/commit/6d83afa62c9d105ec7e7376f78a04ef4ffbba3e7))
* **github:** trigger nuget publish and drop tag prefix ([#8](https://github.com/sandovaldavid/obsidian-docs-mcp/issues/8)) ([cc467ce](https://github.com/sandovaldavid/obsidian-docs-mcp/commit/cc467cebaec38e33e2a9e07a5de0a7195de343f0))

## Changelog
