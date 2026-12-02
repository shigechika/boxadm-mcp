# Changelog

## [0.13.1](https://github.com/shigechika/boxadm-mcp/compare/v0.13.0...v0.13.1) (2026-12-02)


### Bug Fixes

* sync the smoke-test engine ([#82](https://github.com/shigechika/boxadm-mcp/issues/82)) ([c474741](https://github.com/shigechika/boxadm-mcp/commit/c4747413486c737549e78fa0a8464b7d5afbfa58))

## [0.13.0](https://github.com/shigechika/boxadm-mcp/compare/v0.12.0...v0.13.0) (2026-11-14)


### Features

* drop Python 3.10 (EOL) and add Python 3.15 support ([#76](https://github.com/shigechika/boxadm-mcp/issues/76)) ([3769ec8](https://github.com/shigechika/boxadm-mcp/commit/3769ec8671f508a9eb3ff9578d465a013ea74170))

## [0.12.0](https://github.com/shigechika/boxadm-mcp/compare/v0.11.1...v0.12.0) (2026-10-27)


### Features

* add read_file, an opt-in cat for one file in a configured folder ([#74](https://github.com/shigechika/boxadm-mcp/issues/74)) ([1269d7e](https://github.com/shigechika/boxadm-mcp/commit/1269d7ee170ba792ef3b9515cb9529860b9cb942))

## [0.11.1](https://github.com/shigechika/boxadm-mcp/compare/v0.11.0...v0.11.1) (2026-10-26)


### Bug Fixes

* **deps:** bump certifi and opentelemetry-api (security) ([#71](https://github.com/shigechika/boxadm-mcp/issues/71)) ([08cb4e3](https://github.com/shigechika/boxadm-mcp/commit/08cb4e3ddc5b3874d5f4ddb5ef4dea1ab4148c7b))

## [0.11.0](https://github.com/shigechika/boxadm-mcp/compare/v0.10.0...v0.11.0) (2026-10-14)


### Features

* list_folder_items reports the folder's owner and path ([#69](https://github.com/shigechika/boxadm-mcp/issues/69)) ([828e70c](https://github.com/shigechika/boxadm-mcp/commit/828e70c7309f87ebc337f5386270ced374a8d211))

## [0.10.0](https://github.com/shigechika/boxadm-mcp/compare/v0.9.1...v0.10.0) (2026-09-29)


### Features

* require mcp 2.x (MCPServer) and drop 1.x support ([#66](https://github.com/shigechika/boxadm-mcp/issues/66)) ([eed7d9a](https://github.com/shigechika/boxadm-mcp/commit/eed7d9af4a1caf2a7368a8887842d7de8b4390d4))

## [0.9.1](https://github.com/shigechika/boxadm-mcp/compare/v0.9.0...v0.9.1) (2026-08-20)


### Bug Fixes

* **smoke:** accept get_user's list-free envelope; document the verified Manage users scope ([#59](https://github.com/shigechika/boxadm-mcp/issues/59)) ([433b968](https://github.com/shigechika/boxadm-mcp/commit/433b968439e523f0a1245b608002c17cf39f1042))

## [0.9.0](https://github.com/shigechika/boxadm-mcp/compare/v0.8.0...v0.9.0) (2026-08-15)


### Features

* package the server as a Claude Code plugin ([#57](https://github.com/shigechika/boxadm-mcp/issues/57)) ([94ca8d8](https://github.com/shigechika/boxadm-mcp/commit/94ca8d88f6bf2b1319c32bd41937e8f6a7398b5d))

## [0.8.0](https://github.com/shigechika/boxadm-mcp/compare/v0.7.1...v0.8.0) (2026-08-14)


### Features

* add list_folder_items, an ls for one Box folder ([#55](https://github.com/shigechika/boxadm-mcp/issues/55)) ([5cd5e84](https://github.com/shigechika/boxadm-mcp/commit/5cd5e84339015b1b713cf9e84938838c0442cef3))


### Bug Fixes

* **client:** validate folder ids before they choose the endpoint ([#53](https://github.com/shigechika/boxadm-mcp/issues/53)) ([47e688f](https://github.com/shigechika/boxadm-mcp/commit/47e688fb5bf1b9a75f877d810308125373ab0c5b))

## [0.7.1](https://github.com/shigechika/boxadm-mcp/compare/v0.7.0...v0.7.1) (2026-08-14)


### Bug Fixes

* **deps:** restore the mcp &lt;2 pin and stop Dependabot relaxing it again ([#50](https://github.com/shigechika/boxadm-mcp/issues/50)) ([e393106](https://github.com/shigechika/boxadm-mcp/commit/e39310666a8dce80f6cf39cd64689403687bd5fb))

## [0.7.0](https://github.com/shigechika/boxadm-mcp/compare/v0.6.1...v0.7.0) (2026-08-14)


### Features

* add get_user, a single-account lookup ([#48](https://github.com/shigechika/boxadm-mcp/issues/48)) ([2954ccc](https://github.com/shigechika/boxadm-mcp/commit/2954ccc5a721ccdb5c7f75001579c64e4e6925f5))

## [0.6.1](https://github.com/shigechika/boxadm-mcp/compare/v0.6.0...v0.6.1) (2026-08-11)


### Bug Fixes

* add explicit workflow permissions to ci.yml and release.yml ([#43](https://github.com/shigechika/boxadm-mcp/issues/43)) ([5b7659d](https://github.com/shigechika/boxadm-mcp/commit/5b7659dac983686b7f961c37c5ad4fcee13c23a5))

## [0.6.0](https://github.com/shigechika/boxadm-mcp/compare/v0.5.3...v0.6.0) (2026-08-08)


### Features

* add pr-gate.yml admission control caller ([#41](https://github.com/shigechika/boxadm-mcp/issues/41)) ([a657f96](https://github.com/shigechika/boxadm-mcp/commit/a657f96c8d5100cd4125b6fe36ed2fa40c37af86))

## [0.5.3](https://github.com/shigechika/boxadm-mcp/compare/v0.5.2...v0.5.3) (2026-07-31)


### Bug Fixes

* **deps:** cap the MCP SDK below v2 ([#35](https://github.com/shigechika/boxadm-mcp/issues/35)) ([912c473](https://github.com/shigechika/boxadm-mcp/commit/912c473a51ad60933646fc41071539638ed7c8af))

## [0.5.2](https://github.com/shigechika/boxadm-mcp/compare/v0.5.1...v0.5.2) (2026-07-27)


### Bug Fixes

* **ci:** read AI-review guidance from the base revision, drop the checkout ([#33](https://github.com/shigechika/boxadm-mcp/issues/33)) ([e3ff584](https://github.com/shigechika/boxadm-mcp/commit/e3ff584187aeb3cba90106885528f4824823e25e))
* report the auth mode in effect, not the configured string ([#32](https://github.com/shigechika/boxadm-mcp/issues/32)) ([33f3e0f](https://github.com/shigechika/boxadm-mcp/commit/33f3e0f0e34784447e8359942d30dafaea4fa85d))
* sync the smoke-test engine ([#30](https://github.com/shigechika/boxadm-mcp/issues/30)) ([993cf89](https://github.com/shigechika/boxadm-mcp/commit/993cf899161de4ab6998e8611b2cb38c1f4f792f))

## [0.5.1](https://github.com/shigechika/boxadm-mcp/compare/v0.5.0...v0.5.1) (2026-07-26)


### Bug Fixes

* separate "nothing to report" from "could not look" ([#27](https://github.com/shigechika/boxadm-mcp/issues/27)) ([04a9df6](https://github.com/shigechika/boxadm-mcp/commit/04a9df6a1890f29843f4feeb9f756c03600c9ade))

## [0.5.0](https://github.com/shigechika/boxadm-mcp/compare/v0.4.0...v0.5.0) (2026-07-26)


### Features

* live smoke test that exercises every registered tool ([#25](https://github.com/shigechika/boxadm-mcp/issues/25)) ([3230f80](https://github.com/shigechika/boxadm-mcp/commit/3230f80bc613b605547323c5bbdf3cb816b066a8))

## [0.4.0](https://github.com/shigechika/boxadm-mcp/compare/v0.3.7...v0.4.0) (2026-07-11)


### Features

* scan-level wall-clock deadline + per-request timeout knob ([#15](https://github.com/shigechika/boxadm-mcp/issues/15)) ([bf0cca8](https://github.com/shigechika/boxadm-mcp/commit/bf0cca808ed1c12fd5e5aeb4845e25d8a93e9039))

## [0.3.7](https://github.com/shigechika/boxadm-mcp/compare/v0.3.6...v0.3.7) (2026-07-11)


### Bug Fixes

* retry 429/transient errors with backoff in the read path ([#12](https://github.com/shigechika/boxadm-mcp/issues/12)) ([7c4f2d8](https://github.com/shigechika/boxadm-mcp/commit/7c4f2d824a8b6697149527a3abe98b9c65ff3ace))

## [0.3.6](https://github.com/shigechika/boxadm-mcp/compare/v0.3.5...v0.3.6) (2026-07-10)


### Performance

* parallelize per-folder collaboration lookups in _scan() ([#9](https://github.com/shigechika/boxadm-mcp/issues/9)) ([5922581](https://github.com/shigechika/boxadm-mcp/commit/5922581f8a7c06dd492693327761c421ad9482d4))

## [0.3.5](https://github.com/shigechika/boxadm-mcp/compare/v0.3.4...v0.3.5) (2026-07-09)


### Bug Fixes

* use is_externally_owned flag instead of owner-domain heuristic ([#5](https://github.com/shigechika/boxadm-mcp/issues/5)) ([0235f8f](https://github.com/shigechika/boxadm-mcp/commit/0235f8f84bd3bb2886c5745b69fb9d6b9cb7255d))

## [0.3.4](https://github.com/shigechika/boxadm-mcp/compare/v0.3.3...v0.3.4) (2026-07-09)


### Bug Fixes

* skip externally-owned folders in external-collaborator scan ([#3](https://github.com/shigechika/boxadm-mcp/issues/3)) ([5b3d37e](https://github.com/shigechika/boxadm-mcp/commit/5b3d37eced6253d626e4a2c2368cc83d3b2d3c68))

## [0.3.3](https://github.com/shigechika/boxadm-mcp/compare/v0.3.2...v0.3.3) (2026-07-08)


### Bug Fixes

* translate the OAuth callback page to English ([f0f9ded](https://github.com/shigechika/boxadm-mcp/commit/f0f9deda046b1658cd2e0fce57f1784e8c43a5d6))

## [0.3.2](https://github.com/shigechika/boxadm-mcp/compare/v0.3.1...v0.3.2) (2026-07-08)


### Bug Fixes

* catch asyncio.CancelledError on ^C, not just KeyboardInterrupt ([102e901](https://github.com/shigechika/boxadm-mcp/commit/102e9011b52009cf5fa924f5f252f319ef4c1ee4))
* skip the SIGINT test on Windows (signal semantics differ) ([124aab7](https://github.com/shigechika/boxadm-mcp/commit/124aab70a893a197cff32e05ae2848bb3786264f))

## Changelog
