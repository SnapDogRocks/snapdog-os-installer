# Changelog

## [0.2.8](https://github.com/SnapDogRocks/snapdog-os-installer/compare/v0.2.7...v0.2.8) (2026-12-31)


### Bug Fixes

* **deps:** update serde_json and yanked crates to clear advisories ([#59](https://github.com/SnapDogRocks/snapdog-os-installer/issues/59)) ([3f0fe46](https://github.com/SnapDogRocks/snapdog-os-installer/commit/3f0fe468a69c6b0e013803d8919eef3b2d848fc9))
* **deps:** update zbus and zvariant for RUSTSEC-2026-0741 ([#69](https://github.com/SnapDogRocks/snapdog-os-installer/issues/69)) ([9fa4af7](https://github.com/SnapDogRocks/snapdog-os-installer/commit/9fa4af74d1196e30f98bf8881ea5dd419803bb46))

## [0.2.7](https://github.com/SnapDogRocks/snapdog-os-installer/compare/v0.2.6...v0.2.7) (2026-11-23)


### Bug Fixes

* **deps:** update url to 2.5.9 ([#53](https://github.com/SnapDogRocks/snapdog-os-installer/issues/53)) ([ac3054b](https://github.com/SnapDogRocks/snapdog-os-installer/commit/ac3054b98e6c113aca6b39be1f750812cf9cf384))

## [0.2.6](https://github.com/SnapDogRocks/snapdog-os-installer/compare/v0.2.5...v0.2.6) (2026-11-08)


### Bug Fixes

* **release:** promote when the Windows signing job is skipped ([#41](https://github.com/SnapDogRocks/snapdog-os-installer/issues/41)) ([cf3f501](https://github.com/SnapDogRocks/snapdog-os-installer/commit/cf3f50170901020889ea32d01215c940ec7b9d73))

## [0.2.5](https://github.com/SnapDogRocks/snapdog-os-installer/compare/v0.2.4...v0.2.5) (2026-10-30)


### Bug Fixes

* **deps:** move to egui 0.37 and wgpu 30 ([14392cf](https://github.com/SnapDogRocks/snapdog-os-installer/commit/14392cfd2a3b48835f38f79d7df2f1a67511a42c))
* **deps:** update rustls, tokio, sha2, unix-ancillary and the minor/patch group ([14392cf](https://github.com/SnapDogRocks/snapdog-os-installer/commit/14392cfd2a3b48835f38f79d7df2f1a67511a42c))

## [0.2.4](https://github.com/SnapDogRocks/snapdog-os-installer/compare/v0.2.3...v0.2.4) (2026-09-06)


### Bug Fixes

* detect missing draft releases safely ([#28](https://github.com/SnapDogRocks/snapdog-os-installer/issues/28)) ([52dc356](https://github.com/SnapDogRocks/snapdog-os-installer/commit/52dc3566dd6c4ee367836ce3d8f38da9f2ed3a0c))
* require verified release staging ([#26](https://github.com/SnapDogRocks/snapdog-os-installer/issues/26)) ([7c1246d](https://github.com/SnapDogRocks/snapdog-os-installer/commit/7c1246d1c9f250bb19a8513c90c3cbafdc381bb8))
* retry draft release readback ([#29](https://github.com/SnapDogRocks/snapdog-os-installer/issues/29)) ([187de34](https://github.com/SnapDogRocks/snapdog-os-installer/commit/187de34872ea8388f937e48d71c6340e9d44134c))

## [0.2.3](https://github.com/SnapDogRocks/snapdog-os-installer/compare/v0.2.2...v0.2.3) (2026-07-22)


### Bug Fixes

* **release:** use repository dispatch for website sync ([#17](https://github.com/SnapDogRocks/snapdog-os-installer/issues/17)) ([ee5d1d6](https://github.com/SnapDogRocks/snapdog-os-installer/commit/ee5d1d634bb856d5d82822176db126bc9249f80e))

## [0.2.2](https://github.com/SnapDogRocks/snapdog-os-installer/compare/v0.2.1...v0.2.2) (2026-07-22)


### Bug Fixes

* **macos:** ship native rounded app icon ([#15](https://github.com/SnapDogRocks/snapdog-os-installer/issues/15)) ([dfb9e78](https://github.com/SnapDogRocks/snapdog-os-installer/commit/dfb9e783a33c991e66d55903b6e8ea3f53883d4b))

## [0.2.1](https://github.com/SnapDogRocks/snapdog-os-installer/compare/v0.2.0...v0.2.1) (2026-07-21)


### Bug Fixes

* **linux:** enable worker AppImage smoke test ([#12](https://github.com/SnapDogRocks/snapdog-os-installer/issues/12)) ([84149c0](https://github.com/SnapDogRocks/snapdog-os-installer/commit/84149c0da4a6822b950fb604094a130af54b62bb))

## [0.2.0](https://github.com/SnapDogRocks/snapdog-os-installer/compare/v0.1.1...v0.2.0) (2026-07-21)


### Features

* **platform:** replace external disk tools with native APIs ([#10](https://github.com/SnapDogRocks/snapdog-os-installer/issues/10)) ([0723bff](https://github.com/SnapDogRocks/snapdog-os-installer/commit/0723bfffebbc6ccce569d20e2bd2877ee7899f12))

## [0.1.1](https://github.com/SnapDogRocks/snapdog-os-installer/compare/v0.1.0...v0.1.1) (2026-07-21)


### Bug Fixes

* **macos:** register release signing keychain ([20ff370](https://github.com/SnapDogRocks/snapdog-os-installer/commit/20ff3706d5525e7af52b673b12297ac99d5d439c))

## 0.1.0 (2026-07-20)


### Features

* add secure macOS flash pipeline ([66556ba](https://github.com/SnapDogRocks/snapdog-os-installer/commit/66556ba3fa4e6218eb9487540aab1c74aa000656))
* build cross-platform SnapDog OS installer ([19eaf4d](https://github.com/SnapDogRocks/snapdog-os-installer/commit/19eaf4db2b764cef733e22de0de3f0220ecc1076))
* build secure cross-platform SnapDog OS installer ([98ecee4](https://github.com/SnapDogRocks/snapdog-os-installer/commit/98ecee4d157f411bbe190a98995fec92028ced9a))
* **installer:** polish release selection and status flows ([c62e879](https://github.com/SnapDogRocks/snapdog-os-installer/commit/c62e8794635de6f43301515396c6ddac1c0a0aef))
* **logging:** persist Windows installer diagnostics ([07910c7](https://github.com/SnapDogRocks/snapdog-os-installer/commit/07910c788b75a8b0ee10e173b60c2dc911ea836b))


### Bug Fixes

* **assets:** refresh Raspberry Pi illustrations ([7d4a0b5](https://github.com/SnapDogRocks/snapdog-os-installer/commit/7d4a0b5a38f57a3aa901b51c84aa10ba53c925af))
* discover built-in SD card readers ([368ecb7](https://github.com/SnapDogRocks/snapdog-os-installer/commit/368ecb72017c01d1fc4a469136d8885f950c430f))
* flush prepared images on Windows ([3736cde](https://github.com/SnapDogRocks/snapdog-os-installer/commit/3736cde1aebddf1824e72241744134bee9f66588))
* **icons:** add transparent platform icon PNGs ([db36cff](https://github.com/SnapDogRocks/snapdog-os-installer/commit/db36cff95bcb70120690b8cf8f04bcf4deb3e12e))
* **icons:** refresh native application artwork ([8c28d6b](https://github.com/SnapDogRocks/snapdog-os-installer/commit/8c28d6b1073c76dfe0a326026fe2b9bb0c16a4bb))
* keep Windows dependency matches as an array ([086222b](https://github.com/SnapDogRocks/snapdog-os-installer/commit/086222bb2bb46dde23562c2e5149051b28e8f4e4))
* **macos:** use product name for bundle executable ([a3f1ec1](https://github.com/SnapDogRocks/snapdog-os-installer/commit/a3f1ec11ed3979368fb0aaa72c0ac956a6379556))
* **platform:** harden native raw-device workers ([8222391](https://github.com/SnapDogRocks/snapdog-os-installer/commit/82223912c67c6d1e42c3582f6a1d0426b2f608aa))
* **release:** align governance with rewritten history ([0da45bc](https://github.com/SnapDogRocks/snapdog-os-installer/commit/0da45bc413981ec2400b638f760fa87206e39ad7))
* select one Windows dumpbin tool ([ab6655b](https://github.com/SnapDogRocks/snapdog-os-installer/commit/ab6655bab9f257087134a6608070cca4bb228ecd))
* **ui:** align setup logo with workflow connector ([ebf5145](https://github.com/SnapDogRocks/snapdog-os-installer/commit/ebf5145eb72d28ae0aeac0b9ba89ab4058769246))
* **ui:** polish settings controls ([99b7018](https://github.com/SnapDogRocks/snapdog-os-installer/commit/99b70186e01622fb2ab1ae711597d85af2f4c3f2))
* **windows:** accept CRLF in license notices ([3f5f193](https://github.com/SnapDogRocks/snapdog-os-installer/commit/3f5f1935fc6399eb150e4ab460107fe971841ca1))
* **windows:** preserve target identity across dismount ([d1c0387](https://github.com/SnapDogRocks/snapdog-os-installer/commit/d1c038702fb5878f996ba8dd824bc23bdb4ce62a))
* **windows:** use transparent runtime icon ([38efcd5](https://github.com/SnapDogRocks/snapdog-os-installer/commit/38efcd579eef6e350544e44a87646dacd47344e3))
* **windows:** verify embedded version metadata ([#5](https://github.com/SnapDogRocks/snapdog-os-installer/issues/5)) ([1b43315](https://github.com/SnapDogRocks/snapdog-os-installer/commit/1b43315212997ffd6c3224e9ba5e311ba0bc7a22))
