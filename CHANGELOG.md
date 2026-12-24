# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## [1.0.28](https://github.com///compare/v1.0.27...v1.0.28) (2026-12-24)

### Continuous Integration

* add dependabot configuration for npm and github-actions ([b783257](https://github.com///commit/b7832573c83c336c2a51a390677fae220fc0f074))
## [1.0.27](https://github.com///compare/v1.0.24...v1.0.27) (2026-09-07)

### Features

* **blog-footer:** polish blog upcoming articles section and interactive footer ([#57](https://github.com///issues/57)) ([62d4051](https://github.com///commit/62d4051293fbe098c7c13f3251d6732f80566fd2))
* **experience:** add interactive career milestone viewer and enhanced education cards ([#55](https://github.com///issues/55)) ([443e221](https://github.com///commit/443e221457df5c1dc66cfaefd90c40c66456e801))
* **hero:** implement modern bento grid layout and animated terminal widget ([88d65bd](https://github.com///commit/88d65bd5096affdf910a97c12d5202df303f2d73))
* **motion:** add declarative scroll animations, spring progress bar, and micro-interactions ([#58](https://github.com///issues/58)) ([3c75fe3](https://github.com///commit/3c75fe33de31713606c839576fd985221b48e954))
* **projects:** add rich project cards with tech badges and live links ([#56](https://github.com///issues/56)) ([110ff92](https://github.com///commit/110ff92d40412d3d09d973f6f7bb6536a61a15aa))

### Bug Fixes

* **ci:** add concurrency queue and rebase strategy to release workflow ([b3d05fc](https://github.com///commit/b3d05fc91e1adcedd473429feb09752905862c99))
* **ci:** cancel stale runs and remove redundant checkout step ([#61](https://github.com///issues/61)) ([deb8ad5](https://github.com///commit/deb8ad582b454fa2ecdf08716348161049304f17))
* **ci:** remove git pull rebase from release step ([#62](https://github.com///issues/62)) ([8c3cdb8](https://github.com///commit/8c3cdb8f1572f3894b67a9a6788c7e51a9cd827b))

### Code Refactoring

* **layout:** migrate to single-page architecture with glassmorphism navbar ([#53](https://github.com///issues/53)) ([069b905](https://github.com///commit/069b905895a4b73365326005c8c7f3669e4cb360))
## [1.0.26](https://github.com///compare/v1.0.25...v1.0.26) (2026-09-07)

### Features

* **hero:** implement modern bento grid layout and animated terminal widget ([74c82d6](https://github.com///commit/74c82d6da58a4e52989cf7a7707ad9b3ee0ba959))

### Code Refactoring

* **core:** setup crafted dark theme, local i18n and clean dead code ([7d0ae61](https://github.com///commit/7d0ae616d226fd6343f679f77e265825ab19d541))
* **layout:** migrate to single-page architecture with glassmorphism navbar ([f0472be](https://github.com///commit/f0472be1f8c1b1d001ae25ac6e445b28b9d4ad29))
## [1.0.25](https://github.com///compare/v1.0.24...v1.0.25) (2026-09-07)

### Code Refactoring

* **layout:** migrate to single-page architecture with glassmorphism navbar ([#53](https://github.com///issues/53)) ([069b905](https://github.com///commit/069b905895a4b73365326005c8c7f3669e4cb360))
## [1.0.24](https://github.com///compare/v1.0.23...v1.0.24) (2026-09-07)

### Code Refactoring

* **core:** setup crafted dark theme, local i18n and clean dead code ([#52](https://github.com///issues/52)) ([54c2bd2](https://github.com///commit/54c2bd23fbf7502383f09cb236861246c7b0b60b))
## [1.0.23](https://github.com///compare/v1.0.22...v1.0.23) (2026-09-07)

### Bug Fixes

* ensure github pages deployment on every release with version metadata ([#51](https://github.com///issues/51)) ([2787169](https://github.com///commit/27871691b624d8984461e3354b04ef1a2233ba06))
## [1.0.22](https://github.com///compare/v1.0.21...v1.0.22) (2026-09-07)
### [1.0.21](https://github.com/brunoanhaia/brunoanhaia.github.io/compare/v1.0.20...v1.0.21) (2026-09-07)


### Bug Fixes

* configure changelog generation, prevent CI loop, and set committer identity ([#48](https://github.com/brunoanhaia/brunoanhaia.github.io/issues/48)) ([d8d51e1](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/d8d51e1af4709de6d73db0134defa6b4c0454a58))


### Continuous Integration

* separate verify and deploy jobs so deployments only run on develop commits ([#49](https://github.com/brunoanhaia/brunoanhaia.github.io/issues/49)) ([dc77ff1](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/dc77ff1254dc094c20f40853b799a8bc3effd265))

### [1.0.20](https://github.com/brunoanhaia/brunoanhaia.github.io/compare/v1.0.19...v1.0.20) (2026-09-06)


### Documentation

* import and adapt applicable skills from planning-poker ([#47](https://github.com/brunoanhaia/brunoanhaia.github.io/issues/47)) ([8d2050c](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/8d2050c0eabf7111f7e9c15b8d539e9534e80c36))

### [1.0.19](https://github.com/brunoanhaia/brunoanhaia.github.io/compare/v1.0.18...v1.0.19) (2026-09-06)


### Code Refactoring

* update dependencies, bump typescript to v6 and migrate jest to vitest ([#43](https://github.com/brunoanhaia/brunoanhaia.github.io/issues/43)) ([511c1da](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/511c1dad1af1c6e318ad628c32aa4685436bf37d))


### Documentation

* add universal agent instructions, tool pointers, and workspace skills ([#45](https://github.com/brunoanhaia/brunoanhaia.github.io/issues/45)) ([13e63c2](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/13e63c2ae41ed5797b90ca59b6af660c15413e22))


### Continuous Integration

* use node lts in workflow and run checks on PRs targeting develop ([#46](https://github.com/brunoanhaia/brunoanhaia.github.io/issues/46)) ([3294a5a](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/3294a5a9e18448ce22c13c2f4d6b2d0a2078af55))

### [1.0.18](https://github.com/brunoanhaia/brunoanhaia.github.io/compare/v1.0.17...v1.0.18) (2026-09-06)


### Bug Fixes

* code scanning alert no. 3: Workflow does not contain permissions ([#42](https://github.com/brunoanhaia/brunoanhaia.github.io/issues/42)) ([d4a4259](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/d4a4259c20d7daa186d81cedb3f232e25b17b3af))


### Build System & Dependencies

* **deps:** bump the npm_and_yarn group across 1 directory with 17 updates ([#39](https://github.com/brunoanhaia/brunoanhaia.github.io/issues/39)) ([5d49609](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/5d49609d99698209ba9d5e6237d617ec1de0714a))
* **deps:** bump the npm_and_yarn group across 1 directory with 4 updates ([#41](https://github.com/brunoanhaia/brunoanhaia.github.io/issues/41)) ([1043a3a](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/1043a3a239042964086ba0e2adc844b0d44270e4))


### Code Refactoring

* update dependencies, migrate to eslint 9, mui 9, react 19 and replace recoil with react context ([3038fcd](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/3038fcd1c5dcda9de9d1c3fe8f6653754ba775d3))

### [1.0.17](https://github.com/brunoanhaia/brunoanhaia.github.io/compare/v1.0.16...v1.0.17) (2026-09-06)


### Build System & Dependencies

* **deps:** bump rollup from 4.14.0 to 4.63.1 ([#40](https://github.com/brunoanhaia/brunoanhaia.github.io/issues/40)) ([8119114](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/8119114f89c34c411e385a3018ef3e6bc76b09b5))

### [1.0.16](https://github.com/brunoanhaia/brunoanhaia.github.io/compare/v1.0.15...v1.0.16) (2026-09-06)


### Build System & Dependencies

* **deps-dev:** bump js-yaml from 4.1.0 to 4.3.0 ([#38](https://github.com/brunoanhaia/brunoanhaia.github.io/issues/38)) ([37e13e7](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/37e13e752d18360adc19a03631fe5b6eb15cf556))

### [1.0.15](https://github.com/brunoanhaia/brunoanhaia.github.io/compare/v1.0.14...v1.0.15) (2026-04-03)


### Build System & Dependencies

* **deps:** bump lodash from 4.17.21 to 4.18.1 ([#25](https://github.com/brunoanhaia/brunoanhaia.github.io/issues/25)) ([192be84](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/192be84580bc485284ad25842df7f4e767492434))

### [1.0.14](https://github.com/brunoanhaia/brunoanhaia.github.io/compare/v1.0.13...v1.0.14) (2024-04-14)


### Build System & Dependencies

* **deps:** bump undici and firebase ([#7](https://github.com/brunoanhaia/brunoanhaia.github.io/issues/7)) ([6fb54be](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/6fb54be6107d11a5a0143d23327bdf82fef3b7d3))

### [1.0.13](https://github.com/brunoanhaia/brunoanhaia.github.io/compare/v1.0.12...v1.0.13) (2024-04-07)


### Bug Fixes

* remove deprecated splitVendorChunkPlugin from vite.config.ts ([60f96dc](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/60f96dc1bed54349ee332edbd2a05955c172042a))

### [1.0.12](https://github.com/brunoanhaia/brunoanhaia.github.io/compare/v1.0.11...v1.0.12) (2024-04-07)


### Continuous Integration

* add workflow_dispatch on gh actions ([39b016f](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/39b016feb8cc2d1decfdd81848e053c8c074dae1))

### [1.0.11](https://github.com/brunoanhaia/brunoanhaia.github.io/compare/v1.0.10...v1.0.11) (2024-04-07)


### Continuous Integration

* configure environment for build config ([6752ebf](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/6752ebfee9abb23b33bd1fcf21e1295d416348ed))

### [1.0.10](https://github.com/brunoanhaia/brunoanhaia.github.io/compare/v1.0.9...v1.0.10) (2024-04-06)


### Continuous Integration

* update gh actions to use node 20 ([4516ecf](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/4516ecf3c083a8b93470f587daec5256d7d04c5f))

### [1.0.9](https://github.com/brunoanhaia/brunoanhaia.github.io/compare/v1.0.8...v1.0.9) (2024-04-06)


### Features

* add education page ([3ead092](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/3ead092138724abb9aeadd4a6ce0e973f7fa3c9e))
* add environment variables and firebase query ([685117c](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/685117c239afc3bf417af504a810b6e847a266cf))
* add i18n support ([9b02a4d](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/9b02a4dd45fc0ba1f38003c2d6a2e1ce10bcc3b3))
* add no-unused-vars to eslint ([241c11d](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/241c11d4fcc62da0414fd86030e906eadd843d3c))
* add tspaths to short path import ([ed1e0ac](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/ed1e0ac05c40ffa885e6b3356f7f4f14fdee66da))
* change router to lazy routes ([5973893](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/59738931e21b72c7c4b68eb53a0d2168f6839cee))
* change to monochrome theme ([a688b4b](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/a688b4bfa0a20e613f370ee98819e50e5ca85d41))
* configure multiple themes ([b7bded4](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/b7bded49f29d18aaaac410c42d12f35a2cb412d9))
* move translations to firebase ([43a6ff3](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/43a6ff3f6826c00e718cd5b19acdf93990dcb1e9))
* refactor some stuff from resume section to add timeline ([675460d](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/675460dd4c7b6b62fb8e1b599712fe5eb403825d))
* update package dependencies ([6c2e2f3](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/6c2e2f32631c9c7067bb6074bf68a11251c9b3e5))
* update projects page ([dcdf616](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/dcdf6166f735355704d721d4e03f5f057d5ab18f))
* update vite GHSA-8jhw-289h-jh2g vulnerability ([3f66154](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/3f66154c880532768dca229f0e4b5dc69f827b0f))


### Bug Fixes

* annoying key missing on maps ([f25b1fc](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/f25b1fc9a835be8fb28b80d3d4d41e2d9582ec60))
* sonarlint error ([c9f33fa](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/c9f33faae803f05c60d30e0bf5e3193af64204d1))
* warning after rebase ([d4fe2ad](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/d4fe2ad50408859be895e0685f380ddfd6d05636))


### Code Refactoring

* change default export to named export ([c0506c0](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/c0506c0a9362e1cdb26ae85ebe506f94504b49ed))
* improve error handling on i18n promise rejection ([bfa73ca](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/bfa73ca33e28256b19aede3feb0718ef7142abc4))
* rename resume page to work page ([cf5c9c8](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/cf5c9c88fa2cdce35acfc2ed5df9c0f931ceac14))
* run prettier to check for non conformant code ([8c28adf](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/8c28adf50ba6284a4c87c8657088f0ea78a8d9fc))
* split resume section into multiple components ([91138b8](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/91138b8dd36e2592fb8ce1af661a5dc3eb8f754f))
* split timeline components into more components ([24264ff](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/24264ff2b8d739803b448060889c9c13a896f37a))
* timeline to use the same color as theme ([3c58d0d](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/3c58d0d96e4217b2c83e9a41c5c98eb044bf8ea8))
* ui-timeline component to work with composition ([e01a888](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/e01a88880c0fd5d619a8eb4a43aedc878a9f6846))

### [1.0.8](https://github.com/brunoanhaia/brunoanhaia.github.io/compare/v1.0.7...v1.0.8) (2024-03-16)


### Build System & Dependencies

* update all packages to latest possible version ([eb4ee13](https://github.com/brunoanhaia/brunoanhaia.github.io/commit/eb4ee13e960853af034c711d10a622707e846462))

### [1.0.7](https://github.com/brunoanhaia/brunoanhaia.github.io/compare/v1.0.6...v1.0.7) (2023-08-16)

### [1.0.6](https://github.com/brunoanhaia/brunoanhaia.github.io/compare/v1.0.5...v1.0.6) (2023-08-14)

### [1.0.5](https://github.com/brunoanhaia/brunoanhaia.github.io/compare/v1.0.4...v1.0.5) (2023-08-14)

### [1.0.4](https://github.com/brunoanhaia/brunoanhaia.github.io/compare/v1.0.3...v1.0.4) (2023-08-08)

### [1.0.3](https://github.com/brunoanhaia/brunoanhaia.github.io/compare/v1.0.2...v1.0.3) (2023-08-07)

### [1.0.2](https://github.com/brunoanhaia/brunoanhaia.github.io/compare/v1.0.1...v1.0.2) (2023-08-06)

### 1.0.1 (2023-08-06)
