# Changelog

## [1.0.7](https://github.com/ent-security/gcp-ent-deploy-role/compare/v1.0.6...v1.0.7) (2026-12-21)


### Dependencies

* bump the actions group across 1 directory with 4 updates ([#29](https://github.com/ent-security/gcp-ent-deploy-role/issues/29)) ([91f7123](https://github.com/ent-security/gcp-ent-deploy-role/commit/91f7123d91e0b677d480a59a6e923ea6b4dc1f75))

## [1.0.6](https://github.com/ent-security/gcp-ent-deploy-role/compare/v1.0.5...v1.0.6) (2026-12-21)


### Bug Fixes

* **role:** allow labeling regional addresses for Cloud NAT ([#30](https://github.com/ent-security/gcp-ent-deploy-role/issues/30)) ([cb1af81](https://github.com/ent-security/gcp-ent-deploy-role/commit/cb1af81c5c4d7dd75b3c7d83d4f86acd7ddba24a))

## [1.0.5](https://github.com/ent-security/gcp-ent-deploy-role/compare/v1.0.4...v1.0.5) (2026-11-14)


### Bug Fixes

* **role:** enable Cloud Asset and allow searchAllResources for the decommission residue check ([#25](https://github.com/ent-security/gcp-ent-deploy-role/issues/25)) ([4cc1e07](https://github.com/ent-security/gcp-ent-deploy-role/commit/4cc1e07b052e80b732a27144e13b840f6bd62a2b))

## [1.0.4](https://github.com/ent-security/gcp-ent-deploy-role/compare/v1.0.3...v1.0.4) (2026-11-12)


### Bug Fixes

* **role:** allow deleting NEGs and the PSC forwarding rule ([#24](https://github.com/ent-security/gcp-ent-deploy-role/issues/24)) ([a8b1885](https://github.com/ent-security/gcp-ent-deploy-role/commit/a8b18857b2c306af9987ea0d82fa78effd19cb90))


### Dependencies

* bump actions/create-github-app-token from 3.2.0 to 3.3.0 in the actions group across 1 directory ([#20](https://github.com/ent-security/gcp-ent-deploy-role/issues/20)) ([2ed4e46](https://github.com/ent-security/gcp-ent-deploy-role/commit/2ed4e46860836eefaa832b78445d0e35604f6a8a))
* bump amannn/action-semantic-pull-request from 6.1.1 to 6.1.2 in the actions group ([#23](https://github.com/ent-security/gcp-ent-deploy-role/issues/23)) ([9ab20fe](https://github.com/ent-security/gcp-ent-deploy-role/commit/9ab20feb91c363bdfb1d87500d63dc735550dae0))

## [1.0.3](https://github.com/ent-security/gcp-ent-deploy-role/compare/v1.0.2...v1.0.3) (2026-10-31)


### Bug Fixes

* **apis:** create IAM resources only after the required APIs are enabled ([#21](https://github.com/ent-security/gcp-ent-deploy-role/issues/21)) ([5c6e3fd](https://github.com/ent-security/gcp-ent-deploy-role/commit/5c6e3fddcad3332259b5becd67c55302863d9573))
* **iam:** grant deployer compute.globalAddresses.setLabels ([#16](https://github.com/ent-security/gcp-ent-deploy-role/issues/16)) ([07bbfaf](https://github.com/ent-security/gcp-ent-deploy-role/commit/07bbfafd543ee0d81efe19134e1d00b2a7c8733c))
* **iam:** grant deployer logging.logMetrics.* for postgres slow-query metric (PLA-8385) ([#15](https://github.com/ent-security/gcp-ent-deploy-role/issues/15)) ([44d5776](https://github.com/ent-security/gcp-ent-deploy-role/commit/44d57761f48f712b1e7f1faae30f8783ab166282))
* **iam:** grant deployer Secret Manager managed rotation for Cloud SQL credentials (PLA-8009) ([#17](https://github.com/ent-security/gcp-ent-deploy-role/issues/17)) ([2f2d059](https://github.com/ent-security/gcp-ent-deploy-role/commit/2f2d0592ba26bfb9109625c2a3315796360912fd))

## [1.0.2](https://github.com/ent-security/gcp-ent-deploy-role/compare/v1.0.1...v1.0.2) (2026-07-07)


### Bug Fixes

* **iam:** grant deployer apikeys.keys.* for OpenCost pricing key (PLA-3033) ([#10](https://github.com/ent-security/gcp-ent-deploy-role/issues/10)) ([b93c421](https://github.com/ent-security/gcp-ent-deploy-role/commit/b93c4211aaca7daed8f286fbd6b13350c2617cc2))

## [1.0.1](https://github.com/ent-security/gcp-ent-deploy-role/compare/v1.0.0...v1.0.1) (2026-07-06)


### Dependencies

* bump the actions group with 2 updates ([#11](https://github.com/ent-security/gcp-ent-deploy-role/issues/11)) ([a88fc60](https://github.com/ent-security/gcp-ent-deploy-role/commit/a88fc60ddd76d8c7b83061f8e508629cd6a5010b))
