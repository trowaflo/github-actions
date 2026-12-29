# Changelog

## [7.0.0](https://github.com/trowaflo/github-actions/compare/v6.0.0...v7.0.0) (2026-12-29)


### ⚠ BREAKING CHANGES

* update GitHub Actions (major) ([#96](https://github.com/trowaflo/github-actions/issues/96))

### Continuous Integration

* update GitHub Actions (major) ([#96](https://github.com/trowaflo/github-actions/issues/96)) ([8c81fe5](https://github.com/trowaflo/github-actions/commit/8c81fe55a692ca9130975e6b42d493086bafe729))

## [6.0.0](https://github.com/trowaflo/github-actions/compare/v5.2.0...v6.0.0) (2026-12-26)


### ⚠ BREAKING CHANGES

* **security:** faire barrer KICS sur CRITICAL par défaut ([#99](https://github.com/trowaflo/github-actions/issues/99))

### Bug Fixes

* **security:** faire barrer KICS sur CRITICAL par défaut ([#99](https://github.com/trowaflo/github-actions/issues/99)) ([db4c025](https://github.com/trowaflo/github-actions/commit/db4c0257495021d262169e401dc186ab116b088b))

## [5.2.0](https://github.com/trowaflo/github-actions/compare/v5.1.1...v5.2.0) (2026-12-11)


### Features

* add a terraform_binary input to run the fmt check with terraform or tofu ([#97](https://github.com/trowaflo/github-actions/issues/97)) ([d7ea1fa](https://github.com/trowaflo/github-actions/commit/d7ea1fab9b20e49d4b28e3058b62394e789f5d9f))

## [5.1.1](https://github.com/trowaflo/github-actions/compare/v5.1.0...v5.1.1) (2026-11-07)


### Bug Fixes

* harden-runner en v2.22.4 ([#90](https://github.com/trowaflo/github-actions/issues/90)) ([55767d4](https://github.com/trowaflo/github-actions/commit/55767d4549cc0cb6c4484abefa4ea9d5ec83f273))
* MD060 réactivée, configuration markdownlint propre à chaque appelant ([#92](https://github.com/trowaflo/github-actions/issues/92)) ([2b9f001](https://github.com/trowaflo/github-actions/commit/2b9f001d2576c9d55d5ddfe440909baf701d2c11))

## [5.1.0](https://github.com/trowaflo/github-actions/compare/v5.0.0...v5.1.0) (2026-11-07)


### Features

* **security:** rapport KICS en commentaire de PR, format d'origine ([#87](https://github.com/trowaflo/github-actions/issues/87)) ([40eec5c](https://github.com/trowaflo/github-actions/commit/40eec5cd1bf84854c8243a95c2702ab2b6f58d77))


### Bug Fixes

* timeouts des jobs calés sur leur durée mesurée ([#89](https://github.com/trowaflo/github-actions/issues/89)) ([9a3b300](https://github.com/trowaflo/github-actions/commit/9a3b30057a5defb92d28f60d3ec12a8b408a9bf8))

## [5.0.0](https://github.com/trowaflo/github-actions/compare/v4.0.1...v5.0.0) (2026-11-02)


### ⚠ BREAKING CHANGES

* noyau à quatre reusable workflows, lint en un job, contrat de version ([#84](https://github.com/trowaflo/github-actions/issues/84))

### Features

* noyau à quatre reusable workflows, lint en un job, contrat de version ([#84](https://github.com/trowaflo/github-actions/issues/84)) ([f6971a8](https://github.com/trowaflo/github-actions/commit/f6971a88c5d816283a7b977e6b7a7b53907a092c))


### Bug Fixes

* ci-docker sans login ni push sur pull_request ([#82](https://github.com/trowaflo/github-actions/issues/82)) ([97c2123](https://github.com/trowaflo/github-actions/commit/97c21234c22f3854a23851814fdb6162b6de2b87))

## [4.0.1](https://github.com/trowaflo/github-actions/compare/v4.0.0...v4.0.1) (2026-10-25)


### Bug Fixes

* hardened reusable workflows ([#78](https://github.com/trowaflo/github-actions/issues/78)) ([8157f67](https://github.com/trowaflo/github-actions/commit/8157f67137544823380d2588e88527529b812127))
* **test-security:** make the leak fixture deterministic ([#76](https://github.com/trowaflo/github-actions/issues/76)) ([9a199a2](https://github.com/trowaflo/github-actions/commit/9a199a220bd37a284577f77ec5b673e3b45238da))

## [4.0.0](https://github.com/trowaflo/github-actions/compare/v3.0.0...v4.0.0) (2026-09-13)


### ⚠ BREAKING CHANGES

* **github-actions:** Update GitHub Actions (major) ([#62](https://github.com/trowaflo/github-actions/issues/62))
* **security:** make KICS bar and open a full-history gitleaks scope ([#66](https://github.com/trowaflo/github-actions/issues/66))

### Features

* **security:** make KICS bar and open a full-history gitleaks scope ([#66](https://github.com/trowaflo/github-actions/issues/66)) ([f0b810b](https://github.com/trowaflo/github-actions/commit/f0b810b94058635800b070e9c839b650fe277f07))


### Bug Fixes

* **ci-docker:** allow production.cloudfront.docker.com in the egress allowlist ([#67](https://github.com/trowaflo/github-actions/issues/67)) ([9c81e8d](https://github.com/trowaflo/github-actions/commit/9c81e8d5b1bc6fedc5a061b80e7753e0c04f2f0c))
* **security:** move gitleaks-action to v3.0.0 for the node24 runtime ([#72](https://github.com/trowaflo/github-actions/issues/72)) ([1ab5b37](https://github.com/trowaflo/github-actions/commit/1ab5b371ffd9c02003c4ad85e4625c3999536504))


### Continuous Integration

* **github-actions:** Update GitHub Actions (major) ([#62](https://github.com/trowaflo/github-actions/issues/62)) ([928fb55](https://github.com/trowaflo/github-actions/commit/928fb55a4f11b3f909567544f6e7327e7dab2bf1))

## [3.0.0](https://github.com/trowaflo/github-actions/compare/v2.1.0...v3.0.0) (2026-08-14)


### ⚠ BREAKING CHANGES

* **security:** harden_runner_egress_policy now defaults to "block" instead of "audit". A consumer whose jobs reach an endpoint outside the allowlist will fail until that endpoint is added via harden_runner_allowed_endpoints. Set the input back to "audit" explicitly to restore the previous behaviour.

### Features

* **security:** default harden-runner egress policy to block ([#63](https://github.com/trowaflo/github-actions/issues/63)) ([7a490d2](https://github.com/trowaflo/github-actions/commit/7a490d299c22a4c84efc83ef70a103a74b77ae6d))


### Bug Fixes

* **ci:** complete the reusable workflow permission contracts ([#64](https://github.com/trowaflo/github-actions/issues/64)) ([4d7758b](https://github.com/trowaflo/github-actions/commit/4d7758ba0c682685c408580826ce7bd93bc304e1))

## [2.1.0](https://github.com/trowaflo/github-actions/compare/v2.0.0...v2.1.0) (2026-05-09)


### Features

* **release-helm:** add enable_oci_release toggle for GHCR dual-publish on main ([#57](https://github.com/trowaflo/github-actions/issues/57)) ([d47f6a2](https://github.com/trowaflo/github-actions/commit/d47f6a2ac14adf7b45c3952c21e4272d62d92988))

## [2.0.0](https://github.com/trowaflo/github-actions/compare/v1.2.0...v2.0.0) (2026-05-09)


### ⚠ BREAKING CHANGES

* **github-actions:** Update GitHub Actions (major) (DavidAnson/markdownlint-cli2-action v23.0.0, azure/setup-helm v5, azure/setup-helm v5, azure/setup-helm v5, azure/setup-helm v5, azure/setup-helm v5, codecov/codecov-action v6) (major) ([#51](https://github.com/trowaflo/github-actions/issues/51))

### Features

* **ci-helm:** dual-publish PR charts to branch and OCI/GHCR ([#55](https://github.com/trowaflo/github-actions/issues/55)) ([69096df](https://github.com/trowaflo/github-actions/commit/69096df4ba9eb3e23332eb3d5e54acb38df2b825))


### Bug Fixes

* **ci-helm-cleanup:** reconcile orphan PR charts on every run ([#54](https://github.com/trowaflo/github-actions/issues/54)) ([60ccdb3](https://github.com/trowaflo/github-actions/commit/60ccdb3d0518dc9aa922f605ca889dd3c8584aee))
* use github-actions[bot] identity in helm publish workflows ([#52](https://github.com/trowaflo/github-actions/issues/52)) ([33a8b42](https://github.com/trowaflo/github-actions/commit/33a8b42edfe8afa9b2aa7f7d58f9225a8d4ec31a))


### Continuous Integration

* **github-actions:** Update GitHub Actions (major) (DavidAnson/markdownlint-cli2-action v23.0.0, azure/setup-helm v5, azure/setup-helm v5, azure/setup-helm v5, azure/setup-helm v5, azure/setup-helm v5, codecov/codecov-action v6) (major) ([#51](https://github.com/trowaflo/github-actions/issues/51)) ([dabb2d7](https://github.com/trowaflo/github-actions/commit/dabb2d7e5832ca678725214bb32fc56efb82a47b))

## [1.2.0](https://github.com/trowaflo/github-actions/compare/v1.1.0...v1.2.0) (2026-04-13)


### Features

* add shellcheck and shfmt linters to lint.yml via reviewdog ([fec84c5](https://github.com/trowaflo/github-actions/commit/fec84c501f12a10e31d2f1a39067ce476b9408cb))

## [1.1.0](https://github.com/trowaflo/github-actions/compare/v1.0.0...v1.1.0) (2026-04-09)


### Features

* enforce harden runner egress policy across all workflows ([#44](https://github.com/trowaflo/github-actions/issues/44)) ([d15f2fd](https://github.com/trowaflo/github-actions/commit/d15f2fdb601dd0d03a5e3f0c34d2e735f6c67595))

## [1.0.0] — 2026-04-09

Initial release — reusable GitHub Actions workflows for `trowaflo/*` repositories.
