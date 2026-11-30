# Changelog

## [0.10.0](https://github.com/openCoreEMR/oce-lib-module-config/compare/0.9.2...0.10.0) (2026-11-30)


### ⚠ BREAKING CHANGES

* **php:** the library no longer installs on PHP 8.2 or 8.3.

### Code Refactoring

* apply rector PHP 8.4 set ([d354d93](https://github.com/openCoreEMR/oce-lib-module-config/commit/d354d93cccd8b7c3750f3fdd0e0822ffed92273c))


### Build System

* **php:** raise the PHP floor from 8.2 to 8.4 ([9b5bb7f](https://github.com/openCoreEMR/oce-lib-module-config/commit/9b5bb7f6a9d0c1951f334a11cfb7b1bd90ee3e7d))

## [0.9.2](https://github.com/openCoreEMR/oce-lib-module-config/compare/0.9.1...0.9.2) (2026-10-21)


### Bug Fixes

* add .gitattributes to export-ignore dev files ([8080fa6](https://github.com/openCoreEMR/oce-lib-module-config/commit/8080fa651d608e4b6cfc0e34931ec6f99ef9f6b8))


### Documentation

* move agent instructions to AGENTS.md ([1996dc1](https://github.com/openCoreEMR/oce-lib-module-config/commit/1996dc1c9513752a71e705ea99c05982bcc1ec12))

## [0.9.1](https://github.com/openCoreEMR/oce-lib-module-config/compare/0.9.0...0.9.1) (2026-05-21)


### Dependencies

* **deps:** bump googleapis/release-please-action from 4 to 5 ([#11](https://github.com/openCoreEMR/oce-lib-module-config/issues/11)) ([1484e97](https://github.com/openCoreEMR/oce-lib-module-config/commit/1484e9763a128724b86ab5f67e061e19db3bbfb3))
* **deps:** bump openCoreEMR/github-workflows-public/.github/workflows/actionlint.yml ([#19](https://github.com/openCoreEMR/oce-lib-module-config/issues/19)) ([c10fb56](https://github.com/openCoreEMR/oce-lib-module-config/commit/c10fb56a7a0cfa48a9058b622a870b71de1a8bf3))
* **deps:** bump openCoreEMR/github-workflows-public/.github/workflows/conventional-pr-title.yml ([#18](https://github.com/openCoreEMR/oce-lib-module-config/issues/18)) ([88ee276](https://github.com/openCoreEMR/oce-lib-module-config/commit/88ee276e9ddf1ea82adc671ae7779bf36855886b))
* **deps:** bump openCoreEMR/github-workflows-public/.github/workflows/php-composer-script.yml ([#20](https://github.com/openCoreEMR/oce-lib-module-config/issues/20)) ([4b9f94f](https://github.com/openCoreEMR/oce-lib-module-config/commit/4b9f94f685c1baa6c2379e26b4df5e0a01e8a27d))
* **deps:** bump openCoreEMR/github-workflows-public/.github/workflows/php-tests.yml ([#22](https://github.com/openCoreEMR/oce-lib-module-config/issues/22)) ([afc009b](https://github.com/openCoreEMR/oce-lib-module-config/commit/afc009b9505098fe0f1a1a8035e40ed19b077a73))
* **deps:** bump opencoreemr/github-workflows-public/.github/workflows/release-please-reusable.yml ([#16](https://github.com/openCoreEMR/oce-lib-module-config/issues/16)) ([d636bbc](https://github.com/openCoreEMR/oce-lib-module-config/commit/d636bbc3ff937da05c65b872b11a30e25508b414))
* **deps:** bump opencoreemr/github-workflows-public/.github/workflows/release-please-reusable.yml ([#21](https://github.com/openCoreEMR/oce-lib-module-config/issues/21)) ([41ab945](https://github.com/openCoreEMR/oce-lib-module-config/commit/41ab945754200895f551d2164456ad6811ccc1d0))
* **deps:** bump rhysd/actionlint from 1.7.11 to 1.7.12 ([#8](https://github.com/openCoreEMR/oce-lib-module-config/issues/8)) ([3e9734b](https://github.com/openCoreEMR/oce-lib-module-config/commit/3e9734b559f847c665135c0b9b7752be34e0ca0c))

## [0.9.0](https://github.com/openCoreEMR/oce-lib-module-config/compare/0.0.0...0.9.0) (2026-03-30)


### Features

* add ConfigService and GlobalsRegistrar helpers ([#7](https://github.com/openCoreEMR/oce-lib-module-config/issues/7)) ([f0a94cb](https://github.com/openCoreEMR/oce-lib-module-config/commit/f0a94cb63773900a29680574220e5570e1b7cac8)), closes [#6](https://github.com/openCoreEMR/oce-lib-module-config/issues/6)
* initial module-config package ([b8726d3](https://github.com/openCoreEMR/oce-lib-module-config/commit/b8726d3966f010f620d3031f1dc864a600a254a2))


### Bug Fixes

* add circular import detection and duplicate key validation ([34106c1](https://github.com/openCoreEMR/oce-lib-module-config/commit/34106c189bb0e700d38a858ffe5a8d9e68849a78))
* add pull-requests read permission for conventional PR title check ([3305601](https://github.com/openCoreEMR/oce-lib-module-config/commit/3305601361613e89456d836ff55475c2b4b13b6f))


### Documentation

* add README and CLAUDE.md ([122a57a](https://github.com/openCoreEMR/oce-lib-module-config/commit/122a57a536094e6a509d5eb67e782e2d6479d3a0))


### Miscellaneous Chores

* release 0.9.0 ([99c3803](https://github.com/openCoreEMR/oce-lib-module-config/commit/99c380303c00375cbc5de0b02ea4fb0258fcf7e5))


### Code Refactoring

* remove mixed get() from interface, use ParameterBag for globals ([69aef5c](https://github.com/openCoreEMR/oce-lib-module-config/commit/69aef5c863a0f17670f220dae1067bd00b2815e5))


### Dependencies

* **deps:** bump actions/upload-artifact from 6 to 7 ([#3](https://github.com/openCoreEMR/oce-lib-module-config/issues/3)) ([1d23db0](https://github.com/openCoreEMR/oce-lib-module-config/commit/1d23db02ff13e4ba061f4f6270bf284888e0171d))
* **deps:** bump rhysd/actionlint from 1.7.10 to 1.7.11 ([#2](https://github.com/openCoreEMR/oce-lib-module-config/issues/2)) ([4cb30a5](https://github.com/openCoreEMR/oce-lib-module-config/commit/4cb30a5937bfddbbbef472b2d523b1b54f4dbdce))
