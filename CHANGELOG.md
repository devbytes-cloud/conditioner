# Changelog

## [1.7.0](https://github.com/devbytes-cloud/conditioner/compare/v1.6.6...v1.7.0) (2026-12-25)


### ⚠ BREAKING CHANGES

* **github-action:** Update action golangci/golangci-lint-action (v9.3.0 ➔ v10.0.0) ([#286](https://github.com/devbytes-cloud/conditioner/issues/286))

### chore

* release 1.7.0 ([df44b21](https://github.com/devbytes-cloud/conditioner/commit/df44b21db4b502acc16a532b37039de997939e8b))


### Features

* **container:** update image alpine/kubectl (1.37.2 ➔ 1.38.0) ([#284](https://github.com/devbytes-cloud/conditioner/issues/284)) ([afefdbc](https://github.com/devbytes-cloud/conditioner/commit/afefdbc8ed8d541387b56a2fce898cf9dcfd273c))
* **deps:** update go module directive (1.26.0 ➔ 1.27.3) ([#276](https://github.com/devbytes-cloud/conditioner/issues/276)) ([e792cff](https://github.com/devbytes-cloud/conditioner/commit/e792cff6727a3fc2fa9953220388ee597022b29d))
* **deps:** update kubernetes monorepo (v0.37.2 ➔ v0.38.0) ([#283](https://github.com/devbytes-cloud/conditioner/issues/283)) ([cda2378](https://github.com/devbytes-cloud/conditioner/commit/cda23783cd6c5ca8627baaaf2e5fc429267c6104))
* **deps:** update module github.com/spf13/pflag (v1.0.10 ➔ v1.1.0) ([#280](https://github.com/devbytes-cloud/conditioner/issues/280)) ([b42076b](https://github.com/devbytes-cloud/conditioner/commit/b42076b329fe357466384a06c84dd5fca14122ee))
* **deps:** update module golang.org/x/term (v0.45.0 ➔ v0.49.0) ([#277](https://github.com/devbytes-cloud/conditioner/issues/277)) ([9ee8f74](https://github.com/devbytes-cloud/conditioner/commit/9ee8f74fb1c1254a60b4ea541e15d96ef87bafe0))


### Bug Fixes

* **container:** update image alpine/kubectl (1.37.0 ➔ 1.37.2) ([#269](https://github.com/devbytes-cloud/conditioner/issues/269)) ([b54a877](https://github.com/devbytes-cloud/conditioner/commit/b54a87794e28b0a6a3c68343ecfe6dd9650ca93b))
* **deps:** update go module directive (1.27.3 ➔ 1.27.5) ([#281](https://github.com/devbytes-cloud/conditioner/issues/281)) ([9b2885d](https://github.com/devbytes-cloud/conditioner/commit/9b2885d30bd53a9ea3dade0121baf8dfc9f8d3bb))
* **deps:** update kubernetes monorepo (v0.37.0 ➔ v0.37.2) ([#270](https://github.com/devbytes-cloud/conditioner/issues/270)) ([7e769bb](https://github.com/devbytes-cloud/conditioner/commit/7e769bb74c825726a3dfc6775ceea4dd52e92b66))
* **release-please:** update config to show ci changes ([4bec901](https://github.com/devbytes-cloud/conditioner/commit/4bec901dcd9dbfcf498ce9415fe6f5454cca6c58))


### CI

* **github-action:** pin dependencies ([#266](https://github.com/devbytes-cloud/conditioner/issues/266)) ([f9845ed](https://github.com/devbytes-cloud/conditioner/commit/f9845ed82b03d1ada5ed30b62f0145b56aa9801a))
* **github-action:** update action actions/checkout (v7.0.0 ➔ v7.0.1) ([#267](https://github.com/devbytes-cloud/conditioner/issues/267)) ([e3f484e](https://github.com/devbytes-cloud/conditioner/commit/e3f484ec5922d0be5fb1c05dea012a28134ef68e))
* **github-action:** update action actions/setup-go (v7.0.0 ➔ v7.1.0) ([#282](https://github.com/devbytes-cloud/conditioner/issues/282)) ([95be6f2](https://github.com/devbytes-cloud/conditioner/commit/95be6f2ed83a5b29350359aa84e5cf6bd3cecc0f))
* **github-action:** update action actions/upload-artifact (v7.0.0 ➔ v7.0.2) ([#268](https://github.com/devbytes-cloud/conditioner/issues/268)) ([3bbdd19](https://github.com/devbytes-cloud/conditioner/commit/3bbdd19a5c0814d67a1dcfaafa328b86b267311f))
* **github-action:** update action docker/login-action (v4.0.0 ➔ v4.8.0) ([#271](https://github.com/devbytes-cloud/conditioner/issues/271)) ([1ef2e88](https://github.com/devbytes-cloud/conditioner/commit/1ef2e88d05b19b91004d3b0134541479b98c7ee0))
* **github-action:** update action docker/setup-buildx-action (v4.0.0 ➔ v4.4.1) ([#272](https://github.com/devbytes-cloud/conditioner/issues/272)) ([7f23c76](https://github.com/devbytes-cloud/conditioner/commit/7f23c76cfba936f88bd58a8ad302c66ed06cbf83))
* **github-action:** update action docker/setup-qemu-action (v4.0.0 ➔ v4.4.0) ([#273](https://github.com/devbytes-cloud/conditioner/issues/273)) ([226ca46](https://github.com/devbytes-cloud/conditioner/commit/226ca460a1458a67bcfb4cba010356df85bc50b9))
* **github-action:** update action golangci/golangci-lint-action (v9.0.0 ➔ v9.3.0) ([#274](https://github.com/devbytes-cloud/conditioner/issues/274)) ([adffac4](https://github.com/devbytes-cloud/conditioner/commit/adffac441e0a0ea656568363522901af8bd91afd))
* **github-action:** Update action golangci/golangci-lint-action (v9.3.0 ➔ v10.0.0) ([#286](https://github.com/devbytes-cloud/conditioner/issues/286)) ([c7c7f6d](https://github.com/devbytes-cloud/conditioner/commit/c7c7f6deb3febe69801ad4ffa7ecd9dd846647e6))
* **github-action:** update action googleapis/release-please-action (v5.0.0 ➔ v5.0.4) ([#285](https://github.com/devbytes-cloud/conditioner/issues/285)) ([bb905d3](https://github.com/devbytes-cloud/conditioner/commit/bb905d346f27f00ebb5893b6d18b91892fc1a990))
* **github-action:** update action goreleaser/goreleaser-action (v7.0.0 ➔ v7.3.0) ([#275](https://github.com/devbytes-cloud/conditioner/issues/275)) ([7b5d584](https://github.com/devbytes-cloud/conditioner/commit/7b5d5843d9c3cbabc92b2a0f97981ad08b87aad1))

## [1.6.6](https://github.com/devbytes-cloud/conditioner/compare/v1.6.5...v1.6.6) (2026-09-16)


### Dependencies

* update alpine/kubectl docker tag to v1.37.0 ([#261](https://github.com/devbytes-cloud/conditioner/issues/261)) ([b0ec779](https://github.com/devbytes-cloud/conditioner/commit/b0ec7791b47d8068ffd1564c0b49a6839c5a3853))
* update module github.com/stretchr/testify to v1.12.1 ([#256](https://github.com/devbytes-cloud/conditioner/issues/256)) ([dc97541](https://github.com/devbytes-cloud/conditioner/commit/dc97541eb5d56b06dd9621623d530826c694eb46))

## [1.6.5](https://github.com/devbytes-cloud/conditioner/compare/v1.6.4...v1.6.5) (2026-07-25)


### Dependencies

* update actions/setup-go action to v7 ([#249](https://github.com/devbytes-cloud/conditioner/issues/249)) ([6c67f9b](https://github.com/devbytes-cloud/conditioner/commit/6c67f9b4392ec07edcadfdeb84f108367f43a64c))
* update alpine/kubectl docker tag to v1.36.3 ([#255](https://github.com/devbytes-cloud/conditioner/issues/255)) ([a6460c8](https://github.com/devbytes-cloud/conditioner/commit/a6460c87ae2e6c591442ca33175dadd319ff518a))
* update module k8s.io/cli-runtime to v0.36.3 ([#252](https://github.com/devbytes-cloud/conditioner/issues/252)) ([d3742c7](https://github.com/devbytes-cloud/conditioner/commit/d3742c76a7c60647891579690f14ff8619ee7541))
* update module k8s.io/client-go to v0.36.3 ([#254](https://github.com/devbytes-cloud/conditioner/issues/254)) ([49397c6](https://github.com/devbytes-cloud/conditioner/commit/49397c65d2d351e6a7588f311f4dc4d816f17d3b))

## [1.6.4](https://github.com/devbytes-cloud/conditioner/compare/v1.6.3...v1.6.4) (2026-07-10)


### Dependencies

* update actions/checkout action to v7 ([#245](https://github.com/devbytes-cloud/conditioner/issues/245)) ([b89a5cf](https://github.com/devbytes-cloud/conditioner/commit/b89a5cff87a03f00a8c192bf23ac6bd5bd289815))
* update alpine/kubectl docker tag to v1.36.2 ([#244](https://github.com/devbytes-cloud/conditioner/issues/244)) ([e9a29c7](https://github.com/devbytes-cloud/conditioner/commit/e9a29c7aeb3e79ffda8de76349116d4cef3e0240))
* update module golang.org/x/term to v0.45.0 ([#239](https://github.com/devbytes-cloud/conditioner/issues/239)) ([e73cfdf](https://github.com/devbytes-cloud/conditioner/commit/e73cfdf3b63b312aeb67e8499351651ad1db6a17))

## [1.6.3](https://github.com/devbytes-cloud/conditioner/compare/v1.6.2...v1.6.3) (2026-05-16)


### Dependencies

* update alpine/kubectl docker tag to v1.36.1 ([#237](https://github.com/devbytes-cloud/conditioner/issues/237)) ([e555f8a](https://github.com/devbytes-cloud/conditioner/commit/e555f8adcc028f91118a2758e397690e63df869d))

## [1.6.2](https://github.com/devbytes-cloud/conditioner/compare/v1.6.1...v1.6.2) (2026-05-15)


### Dependencies

* update alpine/kubectl docker tag to v1.36.0 ([#225](https://github.com/devbytes-cloud/conditioner/issues/225)) ([70d169d](https://github.com/devbytes-cloud/conditioner/commit/70d169d07237485d5f4ee09384c4027bf331ca51))

## [1.6.1](https://github.com/devbytes-cloud/conditioner/compare/v1.6.0...v1.6.1) (2026-04-25)


### Miscellaneous Chores

* release v1.6.1 ([2a249d8](https://github.com/devbytes-cloud/conditioner/commit/2a249d8e35c39b8ac475562e7fdbf88666a0b94d))

## [1.6.0](https://github.com/devbytes-cloud/conditioner/compare/v1.5.1...v1.6.0) (2026-04-06)


### Features

* support xargs node names ([#208](https://github.com/devbytes-cloud/conditioner/issues/208)) ([66c8041](https://github.com/devbytes-cloud/conditioner/commit/66c80416844835745209670cb798a6a11a9baf42))


### Bug Fixes

* json path message ([#214](https://github.com/devbytes-cloud/conditioner/issues/214)) ([220805f](https://github.com/devbytes-cloud/conditioner/commit/220805fee461bba1301ee5ee0eeef91bf1698ddb))

## [1.5.1](https://github.com/devbytes-cloud/conditioner/compare/v1.5.0...v1.5.1) (2026-02-18)


### Miscellaneous Chores

* release v1.5.1 ([f64c1ab](https://github.com/devbytes-cloud/conditioner/commit/f64c1abb9c62368991fb766e664a41c1e164020a))

## [1.5.0](https://github.com/devbytes-cloud/conditioner/compare/v1.4.1...v1.5.0) (2026-01-13)


### Features

* updated various deps ([#168](https://github.com/devbytes-cloud/conditioner/issues/168)) ([f2b3a48](https://github.com/devbytes-cloud/conditioner/commit/f2b3a485e7623d49bb7d783171be73b1171f9878))


### Bug Fixes

* docker kubectl ([#170](https://github.com/devbytes-cloud/conditioner/issues/170)) ([c3d03bd](https://github.com/devbytes-cloud/conditioner/commit/c3d03bd1e9e3962720158173abb8523cc86cea03))
