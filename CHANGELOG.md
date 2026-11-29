## v3.3.0 - 2026-11-29
### Features
- 01149de feat: add backup retention and extended user ACL settings ([#86](https://github.com/terraform-yacloud-modules/terraform-yandex-redis/pull/86))

## v3.2.0 - 2026-11-15
### Miscellaneous
- 83310ee ci: запуск semver-джобы только при пуше в main ([#85](https://github.com/terraform-yacloud-modules/terraform-yandex-redis/pull/85))

## v3.1.0 - 2026-11-14
### Bug Fixes
- c13c232 fix: avoid empty security_group_ids and repair shared example ([#84](https://github.com/terraform-yacloud-modules/terraform-yandex-redis/pull/84))

## v3.0.0 - 2026-09-18
### Features
- 2b49e9a feat!(redis-users): add multiple users creating via list with legacy compatibility ([#82](https://github.com/terraform-yacloud-modules/terraform-yandex-redis/pull/82))

## v2.4.0 - 2026-09-11
### Bug Fixes
- 89ac504 fix(kz-zone-validation): fix zone validation regex ([#80](https://github.com/terraform-yacloud-modules/terraform-yandex-redis/pull/80))

## v2.3.0 - 2026-09-02
### Bug Fixes
- 6fea280 fix: default notify_keyspace_events to null

### Miscellaneous
- 63d94d1 Merge pull request [#79](https://github.com/terraform-yacloud-modules/terraform-yandex-redis/pull/79) from dbryuhanov542/fix/notify-keyspace-events-noop-update

## v2.2.0 - 2026-09-01
### Bug Fixes
- fc1b34a fix: передача folder_id в примере с приоритетом tfvars над YC_FOLDER_ID

### Miscellaneous
- 526ef86 Merge pull request [#78](https://github.com/terraform-yacloud-modules/terraform-yandex-redis/pull/78) from terraform-yacloud-modules/feature/add-folder-id-tfvars

## v2.1.0 - 2026-06-29
### Miscellaneous
- d7351ff build(deps): bump actions/cache from 5.0.5 to 6.1.0 ([#77](https://github.com/terraform-yacloud-modules/terraform-yandex-redis/pull/77))

## v2.0.0 - 2026-06-23
### Miscellaneous
- d576aad [BUMP-MAJOR][RELEASE] make release

## v1.61.0 - 2026-06-23
### Features
- cdef4f9 feat: migrate to yandex_mdb_redis_cluster_v2 and add Valkey modules support

### Bug Fixes
- 5607866 fix: make zone required, remove hardcoded default, expand validation

### Miscellaneous
- 4e4c86b Merge pull request [#76](https://github.com/terraform-yacloud-modules/terraform-yandex-redis/pull/76) from dbryuhanov542/feature/valkey-v2-modules

## v1.60.0 - 2026-06-22
### Miscellaneous
- d3188e5 build(deps): bump actions/checkout from 6 to 7 ([#75](https://github.com/terraform-yacloud-modules/terraform-yandex-redis/pull/75))

## v1.59.0 - 2026-04-20
### Miscellaneous
- c120a77 build(deps): bump actions/cache from 5.0.4 to 5.0.5 ([#74](https://github.com/terraform-yacloud-modules/terraform-yandex-redis/pull/74))

## v1.58.0 - 2026-03-23
### Miscellaneous
- be0a6ed build(deps): bump actions/cache from 5.0.3 to 5.0.4 ([#73](https://github.com/terraform-yacloud-modules/terraform-yandex-redis/pull/73))

## v1.57.0 - 2026-03-11
### Bug Fixes
- de531cd fix(redis-user): fix password check and change condition on whether to create a user from password to user_name ([#72](https://github.com/terraform-yacloud-modules/terraform-yandex-redis/pull/72))

## v1.56.0 - 2026-03-06
### Bug Fixes
- 3e2ba8a fix(redis-user): add moved block for backward compatibility
- 413f5ea fix(redis-user): add optional user creation to avoid provider error, add user password validation

### Miscellaneous
- 5fcd3cd Merge pull request [#69](https://github.com/terraform-yacloud-modules/terraform-yandex-redis/pull/69) from akulichmark/main

## v1.55.0 - 2026-03-02
### Miscellaneous
- f23ef54 Merge pull request [#67](https://github.com/terraform-yacloud-modules/terraform-yandex-redis/pull/67) from terraform-yacloud-modules/dependabot/github_actions/hashicorp/setup-terraform-4
- ab1c2f0 build(deps): bump hashicorp/setup-terraform from 3 to 4

## v1.54.0 - 2026-02-23
### Miscellaneous
- 457e475 build(deps): bump kvendingoldo/git-flow-action from 2.2.0 to 2.16.0 ([#66](https://github.com/terraform-yacloud-modules/terraform-yandex-redis/pull/66))

## v1.53.0
## v1.52.0
## v1.51.0
## v1.50.0
## v1.49.0
## v1.48.0
## v1.47.0
## v1.46.0
## v1.45.0
## v1.44.0
## v1.43.0
## v1.42.0
## v1.41.0
## v1.40.0
## v1.39.0
## v1.38.0
## v1.37.0
## v1.36.0
