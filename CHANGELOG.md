# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.5.5](https://github.com/arlequins/knowledge-agent/compare/v0.5.4...v0.5.5) (2026-12-26)


### Bug Fixes

* **deps:** address dependency security alerts ([#40](https://github.com/arlequins/knowledge-agent/issues/40)) ([c632960](https://github.com/arlequins/knowledge-agent/commit/c6329601a3106fc2205fa197d2326215cf45974c))
* **deps:** secure remaining dependencies ([#43](https://github.com/arlequins/knowledge-agent/issues/43)) ([298e798](https://github.com/arlequins/knowledge-agent/commit/298e798a2ef772b8c7214bdd41504ce06ae674d2))
* **security:** constrain local model evaluation inputs ([#42](https://github.com/arlequins/knowledge-agent/issues/42)) ([5a2e95e](https://github.com/arlequins/knowledge-agent/commit/5a2e95e276d24a21f93adc750975dc0c34e1ba10))

## [0.5.4](https://github.com/arlequins/knowledge-agent/compare/v0.5.3...v0.5.4) (2026-12-12)


### Bug Fixes

* **deps:** patch web and transitive dependencies ([#38](https://github.com/arlequins/knowledge-agent/issues/38)) ([e1a70a9](https://github.com/arlequins/knowledge-agent/commit/e1a70a90d469e5930403edd90ee3a0dc92e7c027))

## [0.5.3](https://github.com/arlequins/knowledge-agent/compare/v0.5.2...v0.5.3) (2026-11-09)


### Bug Fixes

* **cache:** bypass oversized S3 cache writes ([#37](https://github.com/arlequins/knowledge-agent/issues/37)) ([94f4582](https://github.com/arlequins/knowledge-agent/commit/94f4582df392959a17da2248c5ccf5662315d3da))


### Build System

* **deps:** bump actions/dependency-review-action from 4 to 5 ([#34](https://github.com/arlequins/knowledge-agent/issues/34)) ([c58ed3a](https://github.com/arlequins/knowledge-agent/commit/c58ed3a44d81f5c241260c485c782936d7457b4b))
* **deps:** bump aws-actions/configure-aws-credentials from 5 to 6 ([#35](https://github.com/arlequins/knowledge-agent/issues/35)) ([8e00c3f](https://github.com/arlequins/knowledge-agent/commit/8e00c3fb2bc449b6bf51f884ca9477da507fcd17))
* **deps:** bump pnpm/action-setup from 5 to 6 ([#33](https://github.com/arlequins/knowledge-agent/issues/33)) ([8b1c768](https://github.com/arlequins/knowledge-agent/commit/8b1c7681b792e750f38c72e09de53452276d6d75))

## [0.5.2](https://github.com/arlequins/knowledge-agent/compare/v0.5.1...v0.5.2) (2026-10-31)


### Bug Fixes

* restore secure CI and integrate pending maintenance ([#30](https://github.com/arlequins/knowledge-agent/issues/30)) ([e7cb707](https://github.com/arlequins/knowledge-agent/commit/e7cb707b728ca10e32ab1b59ffe8cd8c77dd8480))
* skip sandbox smoke when endpoints are unconfigured ([#31](https://github.com/arlequins/knowledge-agent/issues/31)) ([01ff296](https://github.com/arlequins/knowledge-agent/commit/01ff296a2487e6f980c91814a009658aae9ff70c))

## [0.5.1](https://github.com/arlequins/knowledge-agent/compare/v0.5.0...v0.5.1) (2026-09-07)


### Bug Fixes

* **ci:** clarify AWS smoke preflight failures ([#27](https://github.com/arlequins/knowledge-agent/issues/27)) ([4a2f384](https://github.com/arlequins/knowledge-agent/commit/4a2f3849791bdcb638b914b705bf902394ad4cd3))
* **ci:** pin the SST Bun runtime ([#29](https://github.com/arlequins/knowledge-agent/issues/29)) ([b6c9594](https://github.com/arlequins/knowledge-agent/commit/b6c9594f9fa5522a8fc5a2127a55357da44a0d70))

## [0.5.0](https://github.com/arlequins/knowledge-agent/compare/v0.4.0...v0.5.0) (2026-09-07)


### Features

* **agent:** add embedded chat and analyzer extension points ([93b5466](https://github.com/arlequins/knowledge-agent/commit/93b5466d7f576cfe41a3e28bec7e4c10594252e8))
* **agent:** add embedded chat and analyzer extension points ([01732c3](https://github.com/arlequins/knowledge-agent/commit/01732c35ff9ef5a4fc1bcf467e938f989ae0dd8c))


### Bug Fixes

* **agent:** fall back to available local model ([84d7503](https://github.com/arlequins/knowledge-agent/commit/84d750324dcd37d7530f6534a11a7c49e54524af))
* **agent:** harden analyzer trust boundaries ([#26](https://github.com/arlequins/knowledge-agent/issues/26)) ([e14316a](https://github.com/arlequins/knowledge-agent/commit/e14316a4f20bb7cb70a795806757834dae4f0dbf))
* **agent:** make doctor checks provider-aware ([685f00b](https://github.com/arlequins/knowledge-agent/commit/685f00ba7dfe05b2f319069bea47ce8cfcbeed07))


### Documentation

* **agent:** clarify local auth evaluation modes ([ba78c9d](https://github.com/arlequins/knowledge-agent/commit/ba78c9d5ed1303922032165df36ea4125d418c3f))
* **agent:** document local model reachability ([3a0c227](https://github.com/arlequins/knowledge-agent/commit/3a0c227427f00bda2b22def500c72a5f815320e3))
* **agent:** remove repeated Google setup steps ([c454d4d](https://github.com/arlequins/knowledge-agent/commit/c454d4d0d178ce584d8e5a0a877699c96db276d5))


### Tests

* **agent:** cover legacy analyzer edge cases ([d439348](https://github.com/arlequins/knowledge-agent/commit/d439348f38826f4e21a2508ad07c91a30167e2ba))

## [0.4.0](https://github.com/arlequins/knowledge-agent/compare/v0.3.0...v0.4.0) (2026-08-27)


### Features

* add opt-in MCP live tools ([#19](https://github.com/arlequins/knowledge-agent/issues/19)) ([c73f96f](https://github.com/arlequins/knowledge-agent/commit/c73f96f6a0dbd030383763487bbadbd56e031384))

## [0.3.0](https://github.com/arlequins/knowledge-agent/compare/v0.2.1...v0.3.0) (2026-08-27)


### Features

* add guarded live capability routing ([#17](https://github.com/arlequins/knowledge-agent/issues/17)) ([f040796](https://github.com/arlequins/knowledge-agent/commit/f04079628f000ef5283b26529060572f93100651))

## [0.2.1](https://github.com/arlequins/knowledge-agent/compare/v0.2.0...v0.2.1) (2026-08-27)


### Bug Fixes

* validate Google auth separately in template doctor ([#15](https://github.com/arlequins/knowledge-agent/issues/15)) ([0c26334](https://github.com/arlequins/knowledge-agent/commit/0c263342988065e3285c60d0895639a0ca03695f))

## [0.2.0](https://github.com/arlequins/knowledge-agent/compare/v0.1.3...v0.2.0) (2026-08-27)


### Features

* add owner investigation review workbench ([#13](https://github.com/arlequins/knowledge-agent/issues/13)) ([9062205](https://github.com/arlequins/knowledge-agent/commit/9062205da171b37801ae0bc11bb785ff4f5c165a))

## [0.1.3](https://github.com/arlequins/knowledge-agent/compare/v0.1.2...v0.1.3) (2026-08-24)


### Bug Fixes

* **docs:** document reviewed learning operations ([#11](https://github.com/arlequins/knowledge-agent/issues/11)) ([0ce41eb](https://github.com/arlequins/knowledge-agent/commit/0ce41eb571ed4cda4521249db1fe094f6c4b426b))

## [0.1.2](https://github.com/arlequins/knowledge-agent/compare/v0.1.1...v0.1.2) (2026-08-24)


### Bug Fixes

* **agent:** apply reviewed feedback to grounded answers ([#9](https://github.com/arlequins/knowledge-agent/issues/9)) ([bff2826](https://github.com/arlequins/knowledge-agent/commit/bff2826cf70048ab3444ac7245a6b017125b13b6))

## [0.1.1](https://github.com/arlequins/knowledge-agent/compare/v0.1.0...v0.1.1) (2026-08-24)


### Bug Fixes

* reject unsafe local tuning candidates ([#7](https://github.com/arlequins/knowledge-agent/issues/7)) ([48361de](https://github.com/arlequins/knowledge-agent/commit/48361de316fa5bb0b9f4c64e8eeb3e9b9ef0e233))

## 0.1.0 (2026-08-22)


### Features

* run local Ollama knowledge pilot ([#3](https://github.com/arlequins/knowledge-agent/issues/3)) ([314d450](https://github.com/arlequins/knowledge-agent/commit/314d450f16ce46bb918f24a3e95a42f5a6b59141))


### Bug Fixes

* start semantic releases at 0.1.0 ([#5](https://github.com/arlequins/knowledge-agent/issues/5)) ([a5f2b03](https://github.com/arlequins/knowledge-agent/commit/a5f2b03b51d5694226c21a4ed5850c2b106fd117))

## [Unreleased]

- Bootstrap repository governance, architecture, and the local knowledge-agent runtime.

The imported runtime's earlier development history remains available in Git.
