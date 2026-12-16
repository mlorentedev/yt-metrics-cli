# Changelog

## [0.2.9](https://github.com/mlorentedev/yt-metrics-cli/compare/v0.2.8...v0.2.9) (2026-12-16)


### Bug Fixes

* **deps:** Update dependency oauthlib to v4.0.1 [SECURITY] ([#126](https://github.com/mlorentedev/yt-metrics-cli/issues/126)) ([5435965](https://github.com/mlorentedev/yt-metrics-cli/commit/5435965f80b5d405563502f539bb12945c34044e))


### Documentation

* **agents:** describe the lessons check that replaced the script ([#122](https://github.com/mlorentedev/yt-metrics-cli/issues/122)) ([72ffc17](https://github.com/mlorentedev/yt-metrics-cli/commit/72ffc17a4efbff11acef4e159d7be531ce64292f))

## [0.2.8](https://github.com/mlorentedev/yt-metrics-cli/compare/v0.2.7...v0.2.8) (2026-10-19)


### Bug Fixes

* **deps:** upgrade urllib3 to 2.8.0 and resync lock to 0.2.7 ([#98](https://github.com/mlorentedev/yt-metrics-cli/issues/98)) ([5e127fe](https://github.com/mlorentedev/yt-metrics-cli/commit/5e127fe87c22b68d60dda6221abb56728aa12e9d))
* **release:** keep uv.lock in step with the release, and fail closed if it drifts ([#102](https://github.com/mlorentedev/yt-metrics-cli/issues/102)) ([0822d4d](https://github.com/mlorentedev/yt-metrics-cli/commit/0822d4d018bb5638f2a319379addceea226cc8a2))

## [0.2.7](https://github.com/mlorentedev/yt-metrics-cli/compare/v0.2.6...v0.2.7) (2026-10-08)


### Bug Fixes

* **ci:** move PR-Agent off the retired mimo-v2.5 model ([#89](https://github.com/mlorentedev/yt-metrics-cli/issues/89)) ([043cd83](https://github.com/mlorentedev/yt-metrics-cli/commit/043cd832e9829546f2ab8f83a3a6d5b4d1fe840e))

## [0.2.6](https://github.com/mlorentedev/yt-metrics-cli/compare/v0.2.5...v0.2.6) (2026-09-22)


### Documentation

* correct two false claims in AGENTS.md, and add lesson-012 on the shared GraphQL quota ([#83](https://github.com/mlorentedev/yt-metrics-cli/issues/83)) ([e0a3049](https://github.com/mlorentedev/yt-metrics-cli/commit/e0a304964411e78265643b6d9dd0aff2937439e1))

## [0.2.5](https://github.com/mlorentedev/yt-metrics-cli/compare/v0.2.4...v0.2.5) (2026-09-07)


### Bug Fixes

* **deps:** bump postcss to 8.5.28 in site to close two Dependabot alerts ([#68](https://github.com/mlorentedev/yt-metrics-cli/issues/68)) ([0a43fc8](https://github.com/mlorentedev/yt-metrics-cli/commit/0a43fc82af779b64dfc749298de3f74d6baa3848))


### Documentation

* split lessons.md into one file per lesson under docs/lessons/ ([#67](https://github.com/mlorentedev/yt-metrics-cli/issues/67)) ([f2ce86c](https://github.com/mlorentedev/yt-metrics-cli/commit/f2ce86c92d07eb1cf8424a344fc9596330c47a18))

## [0.2.4](https://github.com/mlorentedev/yt-metrics-cli/compare/v0.2.3...v0.2.4) (2026-08-11)


### Bug Fixes

* skip add-to-project for dependabot PRs (no secrets access) ([#56](https://github.com/mlorentedev/yt-metrics-cli/issues/56)) ([e7d0e71](https://github.com/mlorentedev/yt-metrics-cli/commit/e7d0e7155207dfa0205292d0c4c65edeedfd9fb0))
* upgrade cryptography, httplib2, pygments to fix security vulnerabilities ([#61](https://github.com/mlorentedev/yt-metrics-cli/issues/61)) ([ac06258](https://github.com/mlorentedev/yt-metrics-cli/commit/ac062587019f2fce18aac68bce0e9a0d6ef74232))

## [0.2.3](https://github.com/mlorentedev/yt-metrics-cli/compare/v0.2.2...v0.2.3) (2026-06-28)


### Documentation

* add lessons on GraphQL rate limits and board persistence ([#37](https://github.com/mlorentedev/yt-metrics-cli/issues/37)) ([718fcab](https://github.com/mlorentedev/yt-metrics-cli/commit/718fcab2c3eb6bd89974de01f6419fb52b826d31))

## [0.2.2](https://github.com/mlorentedev/yt-metrics-cli/compare/v0.2.1...v0.2.2) (2026-06-10)


### Documentation

* migrate project-bound knowledge into docs/ (KPM-019) ([#14](https://github.com/mlorentedev/yt-metrics-cli/issues/14)) ([9d4ab4b](https://github.com/mlorentedev/yt-metrics-cli/commit/9d4ab4b3006cb6a6abd59f7bf2fe740993bd14b8))

## [0.2.1](https://github.com/mlorentedev/yt-metrics-cli/compare/v0.2.0...v0.2.1) (2026-03-15)


### Documentation

* update stale references to current tooling ([#12](https://github.com/mlorentedev/yt-metrics-cli/issues/12)) ([d5f9c08](https://github.com/mlorentedev/yt-metrics-cli/commit/d5f9c08d89a6d8730a064d9b8566a8e49fdc25b5))

## [0.2.0](https://github.com/mlorentedev/yt-metrics-cli/compare/v0.1.0...v0.2.0) (2026-03-15)


### Features

* add API rate limiting and README overhaul ([#8](https://github.com/mlorentedev/yt-metrics-cli/issues/8)) ([d7e474d](https://github.com/mlorentedev/yt-metrics-cli/commit/d7e474d2fce5627b6bca13543193fd85dcb6da6d))

## 0.1.0 (2026-03-15)


### Bug Fixes

* add poetry.lock to .gitignore ([a501d2c](https://github.com/mlorentedev/youtube-toolkit/commit/a501d2c126366eb866ec791c9d1901438477a29b))
* use correct RELEASE_TOKEN secret name ([#6](https://github.com/mlorentedev/youtube-toolkit/issues/6)) ([357c212](https://github.com/mlorentedev/youtube-toolkit/commit/357c212d8ce22bd6cde7ab3a01855b35e9f9aa3a))
