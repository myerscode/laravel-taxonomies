# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [13.0.2] - 2026-12-25
### Bug Fixes
- [`5c0ec35`](https://github.com/myerscode/laravel-taxonomies/commit/5c0ec3583da6f7bff894a51b0c4e88683ed5dfef) - **ci**: run dependabot auto-merge on pull_request *(PR [#15](https://github.com/myerscode/laravel-taxonomies/pull/15) by [@oniice](https://github.com/oniice))*


## [13.0.1] - 2026-10-31
### New Features
- [`57ca619`](https://github.com/myerscode/laravel-taxonomies/commit/57ca619f4b4558279a3d0cfa8819db97d2ee8870) - **ci**: add shared dependabot auto-merge *(PR [#8](https://github.com/myerscode/laravel-taxonomies/pull/8) by [@oniice](https://github.com/oniice))*


## [13.0.0] - 2026-03-27
### New Features
- [`9918d5d`](https://github.com/myerscode/laravel-taxonomies/commit/9918d5ddabd1b80a8274393ea84434a17698e9cd) - added github workflows *(commit by [@oniice](https://github.com/oniice))*
- [`927ef76`](https://github.com/myerscode/laravel-taxonomies/commit/927ef768bb59cecf340736341d81fd5f8bc72438) - **laravel**: upgrade to Laravel 13 compatibility *(commit by [@oniice](https://github.com/oniice))*

### Bug Fixes
- [`04391be`](https://github.com/myerscode/laravel-taxonomies/commit/04391bea6a2b65600f4e7874b3833e8801891caa) - improves find methods on model entity *(commit by [@MarianadelaPazMedina](https://github.com/MarianadelaPazMedina))*
- [`082c57a`](https://github.com/myerscode/laravel-taxonomies/commit/082c57a2982b1368e7edcaade76d6db03321becb) - improves find methods on model entity *(commit by [@MarianadelaPazMedina](https://github.com/MarianadelaPazMedina))*
- [`7ef7c3a`](https://github.com/myerscode/laravel-taxonomies/commit/7ef7c3a431c8735c9b2037cf7b3887ca2fddf86c) - added extensions to allow windows workflow to complete *(commit by [@oniice](https://github.com/oniice))*
- [`5291336`](https://github.com/myerscode/laravel-taxonomies/commit/5291336af1dba7edd06fed124bd2901fc2bf2b14) - resolve Larastan level 8 errors *(commit by [@oniice](https://github.com/oniice))*
- [`8db9786`](https://github.com/myerscode/laravel-taxonomies/commit/8db9786ac3118af1fae32c677f3f0462690feae2) - **deps**: require ext-fileinfo extension *(commit by [@oniice](https://github.com/oniice))*
- [`b11fc14`](https://github.com/myerscode/laravel-taxonomies/commit/b11fc14f510a98d05b9c3a5174fbd6d49507134a) - **deps**: require ext-pdo_sqlite for tests *(commit by [@oniice](https://github.com/oniice))*
- [`3e632ba`](https://github.com/myerscode/laravel-taxonomies/commit/3e632bae6c21b8016d2e7b34bce14d5b93e1ad19) - **release**: add token for protected branch push *(commit by [@oniice](https://github.com/oniice))*
- [`3dfd7d0`](https://github.com/myerscode/laravel-taxonomies/commit/3dfd7d0ea64b7f666725497cccff37bb8349890e) - **release**: remove invalid github_token input *(commit by [@oniice](https://github.com/oniice))*
- [`9b58d0b`](https://github.com/myerscode/laravel-taxonomies/commit/9b58d0bdf555d276ff40ad386d09ef7b9fa07f9c) - **release**: elevate top-level permissions *(commit by [@oniice](https://github.com/oniice))*

### Refactors
- [`eb2d889`](https://github.com/myerscode/laravel-taxonomies/commit/eb2d88911dff443a9328b74b462f00ef46d7189c) - modernise codebase with Rector *(commit by [@oniice](https://github.com/oniice))*
- [`fec0936`](https://github.com/myerscode/laravel-taxonomies/commit/fec0936601eaceb0f3d4b17513316fdb795b86f4) - remove dead provides() method *(commit by [@oniice](https://github.com/oniice))*
- [`fe3911a`](https://github.com/myerscode/laravel-taxonomies/commit/fe3911a84fac0c9e409ec55382fe455708f65095) - second Rector pass post-deps update *(commit by [@oniice](https://github.com/oniice))*
- [`bde543b`](https://github.com/myerscode/laravel-taxonomies/commit/bde543b3dd058393b8dfc992c32b874098664efc) - **laravel**: adopt modern conventions *(commit by [@oniice](https://github.com/oniice))*
- [`73c427c`](https://github.com/myerscode/laravel-taxonomies/commit/73c427cf9ddd86d907ccf3e5ee42e68cbcb45bec) - modernise codebase with Rector *(commit by [@oniice](https://github.com/oniice))*

### Tests
- [`7070264`](https://github.com/myerscode/laravel-taxonomies/commit/7070264afe722c0cc1f703ac509c87074777bebb) - **php**: check compatability with php 8.2 *(commit by [@oniice](https://github.com/oniice))*
- [`98dd4a7`](https://github.com/myerscode/laravel-taxonomies/commit/98dd4a7c194c8c42d58776dd30d4fe4f86c60041) - improve coverage to 100% methods *(commit by [@oniice](https://github.com/oniice))*


## 7.0.0
* Updated dependencies
    * Version now follows Laravel
      * Minimum requirement of Laravel 7
    * Minimum PHP 7.4
* Added composer scripts for running tests


# 8.0.0
* Updated dependencies for PHP 8 compatibility
  * Min requirement reverted to PHP 7.3 as per Laravel
[13.0.0]: https://github.com/myerscode/laravel-taxonomies/compare/8.1.0...13.0.0
[13.0.1]: https://github.com/myerscode/laravel-taxonomies/compare/13.0.0...13.0.1
[13.0.2]: https://github.com/myerscode/laravel-taxonomies/compare/13.0.1...13.0.2
