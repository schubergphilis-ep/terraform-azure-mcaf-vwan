# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [2.1.1](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/compare/v2.1.0...v2.1.1) (2026-12-09)


### 🐛 Fixes

* make the firewall policy wait for the virtual hub ([#8](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/issues/8)) ([7d1180d](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/commit/7d1180d9b6d1dfebb649a04237fef483b7ebba53))

## [2.1.0](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/compare/v2.0.1...v2.1.0) (2026-09-21)


### 🚀 Features

* allow hub_routing_preference to be set on a virtual hub ([#6](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/issues/6)) ([a9586ae](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/commit/a9586aed38a6a6f3a000b85e0d4f3b2fcf3117d5))

## [2.0.1](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/compare/v2.0.0...v2.0.1) (2026-07-28)


### 🐛 Fixes

* firewall private ip output ([#4](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/issues/4)) ([0d39945](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/commit/0d399452db405739145fd9fc2a9324f252a2ce33))

## [2.0.0](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/compare/v1.4.0...v2.0.0) (2026-07-22)


### ⚠ BREAKING CHANGES

* submodule consumption & remove resource group creation ([#2](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/issues/2))

### 🚀 Features

* submodule consumption & remove resource group creation ([#2](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/issues/2)) ([fb10096](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/commit/fb10096b304c386a9edfd0622767c38995de2e77))

## [1.4.0](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/compare/v1.3.0...v1.4.0) (2026-05-12)


### 🚀 Features

* Add option to add additional Azure tags to Public IP Addresses in Firewall ([#20](https://github.com/schubergphilis/terraform-azure-mcaf-vwan/pull/20)) ([e562248](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/commit/e562248f16af0021ba375341913ce90409b2a81c))

## [1.3.0](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/compare/v1.2.0...v1.3.0) (2026-03-20)


### 🚀 Features

* adding byoip only support to the module, so you can remove included prefixes ([#19](https://github.com/schubergphilis/terraform-azure-mcaf-vwan/pull/19)) ([6e144b2](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/commit/6e144b213b50fb195a0cf72ec6b3a946568a0c6e))
* adding byoip only support to the module, so you can remove included prefixes ([#19](https://github.com/schubergphilis/terraform-azure-mcaf-vwan/pull/19)) ([6e144b2](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/commit/6e144b213b50fb195a0cf72ec6b3a946568a0c6e))
* adding byoip only support to the module, so you can remove included prefixes ([#19](https://github.com/schubergphilis/terraform-azure-mcaf-vwan/pull/19)) ([6e144b2](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/commit/6e144b213b50fb195a0cf72ec6b3a946568a0c6e))

## [1.2.0](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/compare/v1.1.0...v1.2.0) (2026-01-21)


### 🚀 Features

* add optional insights block to firewall policy ([#18](https://github.com/schubergphilis/terraform-azure-mcaf-vwan/pull/18)) ([54c8c8a](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/commit/54c8c8a45017b92df11a2f430805f8e9ae96b8c7))
* add optional insights block to firewall policy ([#18](https://github.com/schubergphilis/terraform-azure-mcaf-vwan/pull/18)) ([54c8c8a](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/commit/54c8c8a45017b92df11a2f430805f8e9ae96b8c7))

## [1.1.0](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/compare/v1.0.1...v1.1.0) (2026-01-21)


### 🚀 Features

* enhancement: Make firewall variables and routing intent optional when not used. ([#17](https://github.com/schubergphilis/terraform-azure-mcaf-vwan/pull/17)) ([07ba454](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/commit/07ba45446c0571f4a3d04e1c73e9c61dbe42d435))

## [1.0.1](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/compare/v1.0.0...v1.0.1) (2025-05-13)


### 🐛 Fixes

* bug: Fix zones prefix ([#16](https://github.com/schubergphilis/terraform-azure-mcaf-vwan/pull/16)) ([e507a88](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/commit/e507a88ae4a114ef5d3d3147347281b5a28ea2cc))

## [1.0.0](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/compare/v0.8.3...v1.0.0) (2025-05-12)


### 🚀 Features

* enhancement: new virtual wan firewall options ([#15](https://github.com/schubergphilis/terraform-azure-mcaf-vwan/pull/15)) ([0b3a962](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/commit/0b3a962dd296c501dd53e95029903ab3b03f875e))

## [0.8.3](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/compare/v0.8.2...v0.8.3) (2025-04-02)


### 🐛 Fixes

* output error ([#14](https://github.com/schubergphilis/terraform-azure-mcaf-vwan/pull/14)) ([4214c80](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/commit/4214c80b93b576da647de4feaef237889fc3d1a0))

## [0.8.2](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/compare/v0.8.1...v0.8.2) (2025-04-02)


### 🐛 Fixes

* bug: RG creation ([#13](https://github.com/schubergphilis/terraform-azure-mcaf-vwan/pull/13)) ([510a6fd](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/commit/510a6fdb7add35c369bf5286d3bf2384ee098c0d))

## [0.8.1](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/compare/v0.8.0...v0.8.1) (2025-03-31)

## [0.8.0](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/compare/v0.7.1...v0.8.0) (2025-03-11)


### 🚀 Features

* enhancement: module outputs ([#11](https://github.com/schubergphilis/terraform-azure-mcaf-vwan/pull/11)) ([6cf8388](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/commit/6cf8388d35e0df837de36301672addd6955556d4))

## [0.7.1](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/compare/v0.7.0...v0.7.1) (2025-03-04)


### 🚀 Features

* enhancement: Added Resource Group ID to outputs ([#10](https://github.com/schubergphilis/terraform-azure-mcaf-vwan/pull/10)) ([9152845](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/commit/91528456943aade25f157fd8ea8dc87752f93689))

## [0.7.0](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/compare/v0.6.1...v0.7.0) (2025-03-04)


### 🚀 Features

* enhancement: intrusion_detection and tls_certificate ([#9](https://github.com/schubergphilis/terraform-azure-mcaf-vwan/pull/9)) ([afb3c39](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/commit/afb3c390f6364e7ce21c04aee89206c62a6b7fda))

## [0.6.1](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/compare/v0.6.0...v0.6.1) (2025-02-27)


### 🐛 Fixes

* bug: Restore resource group resource ([#7](https://github.com/schubergphilis/terraform-azure-mcaf-vwan/pull/7)) ([3760f51](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/commit/3760f51aba7ddabe210f64c559401bdf0f408846))

## [0.6.0](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/compare/v0.5.0...v0.6.0) (2025-02-19)


### 🚀 Features

* enhancement: change name of the proxy, it is a dns proxy to be more precise ([#6](https://github.com/schubergphilis/terraform-azure-mcaf-vwan/pull/6)) ([08badca](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/commit/08badcaa7122572cbe4547f944ad2eef3c15ec33))

## [0.5.0](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/compare/v0.4.1...v0.5.0) (2025-02-19)


### 🚀 Features

* enhancement: Add the zones option for the azure firewall ([#5](https://github.com/schubergphilis/terraform-azure-mcaf-vwan/pull/5)) ([86b64fc](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/commit/86b64fc2f0e6908830aa751a7447a2b1d4aaf63d))

## [0.4.1](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/compare/v0.4.0...v0.4.1) (2025-01-28)


### 🐛 Fixes

* minor fixes ([#4](https://github.com/schubergphilis/terraform-azure-mcaf-vwan/pull/4)) ([5be76a8](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/commit/5be76a8788a588f30777e09b0de8fb2e43b70b4a))

## [0.4.0](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/compare/v0.3.1...v0.4.0) (2025-01-15)


### 🚀 Features

* Add BGP peering as an option ([#3](https://github.com/schubergphilis/terraform-azure-mcaf-vwan/pull/3)) ([a3eeeaf](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/commit/a3eeeaf47c8421d68bc369cc308a84f95b28c058))

## [0.3.1](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/compare/v0.3.0...v0.3.1) (2024-12-10)


### 🐛 Fixes

* tags ([#2](https://github.com/schubergphilis/terraform-azure-mcaf-vwan/pull/2)) ([9f088ec](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/commit/9f088ec8d71127d3b0517fa1c8812247b7c07193))

## [0.3.0](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/compare/v.0.2.0...v0.3.0) (2024-11-27)


### 🚀 Features

* Add option for tags and descriptions ([#1](https://github.com/schubergphilis/terraform-azure-mcaf-vwan/pull/1)) ([f5202cb](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/commit/f5202cbbb93a0285bd1d0ef9941b2e13561524b5))
* Add option for tags and descriptions ([#1](https://github.com/schubergphilis/terraform-azure-mcaf-vwan/pull/1)) ([f5202cb](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/commit/f5202cbbb93a0285bd1d0ef9941b2e13561524b5))

## [.0.2.0](https://github.com/schubergphilis-ep/terraform-azure-mcaf-vwan/compare/v0.1.0...v.0.2.0) (2024-11-19)

## 0.1.0 (2024-11-19)
