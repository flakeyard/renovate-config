# Changelog

## [0.3.2](https://github.com/flakeyard/renovate-config/compare/v0.3.1...v0.3.2) (2026-12-03)


### Bug Fixes

* migrate dependencyDashboard option and switch nixpkgs to nixos-26.11 ([#139](https://github.com/flakeyard/renovate-config/issues/139)) ([5d84e83](https://github.com/flakeyard/renovate-config/commit/5d84e839c1e6c0e60575846f467403f8a5521786))

## [0.3.1](https://github.com/flakeyard/renovate-config/compare/v0.3.0...v0.3.1) (2026-11-18)


### Bug Fixes

* rebase update branches only when they conflict ([#110](https://github.com/flakeyard/renovate-config/issues/110)) ([be2cc0d](https://github.com/flakeyard/renovate-config/commit/be2cc0d5f153eef8226ed8e20e6a34e60e78d170))

## [0.3.0](https://github.com/flakeyard/renovate-config/compare/v0.2.3...v0.3.0) (2026-11-17)


### Features

* make lib-atom and lib-actions updates fix in the presets that ship them ([#96](https://github.com/flakeyard/renovate-config/issues/96)) ([3e63d8f](https://github.com/flakeyard/renovate-config/commit/3e63d8f198caab83dd6f5d9d66a0f96c4e870d41))

## [0.2.3](https://github.com/flakeyard/renovate-config/compare/v0.2.2...v0.2.3) (2026-11-13)


### Bug Fixes

* propose updates of atoms as ci in every repository ([#77](https://github.com/flakeyard/renovate-config/issues/77)) ([a7c7394](https://github.com/flakeyard/renovate-config/commit/a7c73948c3d77a6886066dc2007a5747f8d1cbc7))

## [0.2.2](https://github.com/flakeyard/renovate-config/compare/v0.2.1...v0.2.2) (2026-11-11)


### Bug Fixes

* **deps:** update flakeyard/action-shell-lib action to v0.1.4 ([#57](https://github.com/flakeyard/renovate-config/issues/57)) ([b3e17e2](https://github.com/flakeyard/renovate-config/commit/b3e17e265cd11a07d3a84184912c5bb39d1bfc64))


### Performance Improvements

* run the validator once per mode and test the rules with jq alone ([#54](https://github.com/flakeyard/renovate-config/issues/54)) ([ccac3cc](https://github.com/flakeyard/renovate-config/commit/ccac3cc1c6270377231d2dcc46ff83f0b8c61710))

## [0.2.1](https://github.com/flakeyard/renovate-config/compare/v0.2.0...v0.2.1) (2026-11-11)


### Bug Fixes

* propose updates of action-shell-lib as fix only in actions and workflows ([#51](https://github.com/flakeyard/renovate-config/issues/51)) ([ba5337c](https://github.com/flakeyard/renovate-config/commit/ba5337c1e09adea4d5f5aaac58eaccf2d61a6841))

## [0.2.0](https://github.com/flakeyard/renovate-config/compare/v0.1.1...v0.2.0) (2026-11-10)


### Features

* propose updates of action-shell-lib as fix ([#35](https://github.com/flakeyard/renovate-config/issues/35)) ([72bf78a](https://github.com/flakeyard/renovate-config/commit/72bf78ad3964763b525f0f7f72302f13729792e0))


### Bug Fixes

* ignore test fixtures under directories named fixtures ([#30](https://github.com/flakeyard/renovate-config/issues/30)) ([4d6e002](https://github.com/flakeyard/renovate-config/commit/4d6e002a6fd620a5a61e1bc53de05aba9f295449))
* open update pull requests without an hourly limit ([#23](https://github.com/flakeyard/renovate-config/issues/23)) ([d2b5f36](https://github.com/flakeyard/renovate-config/commit/d2b5f36db5ff95836d34327c7a681e42cf6be452))

## [0.1.1](https://github.com/flakeyard/renovate-config/compare/v0.1.0...v0.1.1) (2026-11-04)


### Bug Fixes

* make flake updates of workflow repositories ci ([#15](https://github.com/flakeyard/renovate-config/issues/15)) ([5b70367](https://github.com/flakeyard/renovate-config/commit/5b70367c2835f97fef4f0ec668f5f41638d0681b))

## 0.1.0 (2026-11-02)


### Features

* Mend onboards no repository and runs only with a repository config ([#1](https://github.com/flakeyard/renovate-config/issues/1)) ([4310d34](https://github.com/flakeyard/renovate-config/commit/4310d347e42677ea533cb25431116752311dd8fa))
* presets of the flakeyard repositories, which release updates of their products ([#7](https://github.com/flakeyard/renovate-config/issues/7)) ([41ec35e](https://github.com/flakeyard/renovate-config/commit/41ec35e095fe18eb466929144af6f98fab8af898))
* the default preset with the update rules of the decisions ([#6](https://github.com/flakeyard/renovate-config/issues/6)) ([5e3c5f5](https://github.com/flakeyard/renovate-config/commit/5e3c5f5d0de9a67606c39fc741027da83993e642))
