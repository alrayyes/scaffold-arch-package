# Changelog

## [1.0.13](https://github.com/alrayyes/scaffold-arch-package/compare/v1.0.12...v1.0.13) (2027-01-01)


### Bug Fixes

* **ci:** merge Dependabot pull requests with RELEASE_TOKEN ([#114](https://github.com/alrayyes/scaffold-arch-package/issues/114)) ([4292afb](https://github.com/alrayyes/scaffold-arch-package/commit/4292afbd2c1b6c19c74504bf4348d3203ab45205))

## [1.0.12](https://github.com/alrayyes/scaffold-arch-package/compare/v1.0.11...v1.0.12) (2026-12-04)


### Bug Fixes

* **ci:** keep tool image pins outside .github/ ([#95](https://github.com/alrayyes/scaffold-arch-package/issues/95)) ([ee0bfb1](https://github.com/alrayyes/scaffold-arch-package/commit/ee0bfb1f7722d6337e25f7b84435cf889a403f35))

## [1.0.11](https://github.com/alrayyes/scaffold-arch-package/compare/v1.0.10...v1.0.11) (2026-11-30)


### Bug Fixes

* **ci:** check main after a Dependabot merge ([#85](https://github.com/alrayyes/scaffold-arch-package/issues/85)) ([4438231](https://github.com/alrayyes/scaffold-arch-package/commit/4438231e0d1165d606ef2092488f123feffbdb61)), closes [#84](https://github.com/alrayyes/scaffold-arch-package/issues/84)

## [1.0.10](https://github.com/alrayyes/scaffold-arch-package/compare/v1.0.9...v1.0.10) (2026-10-28)


### Bug Fixes

* **ci:** stop release-auto-merge cancelling its own labeled run ([#73](https://github.com/alrayyes/scaffold-arch-package/issues/73)) ([4355056](https://github.com/alrayyes/scaffold-arch-package/commit/435505644ae6e830d476152bf378f220d97486d9))

## [1.0.9](https://github.com/alrayyes/scaffold-arch-package/compare/v1.0.8...v1.0.9) (2026-10-15)


### Bug Fixes

* **ci:** run release-auto-merge when the autorelease label is added ([#63](https://github.com/alrayyes/scaffold-arch-package/issues/63)) ([b7b8a89](https://github.com/alrayyes/scaffold-arch-package/commit/b7b8a894dd79f882637756a9a2523700fdb53dfa)), closes [#62](https://github.com/alrayyes/scaffold-arch-package/issues/62)

## [1.0.8](https://github.com/alrayyes/scaffold-arch-package/compare/v1.0.7...v1.0.8) (2026-10-09)


### Bug Fixes

* **hooks:** lint only staged files with markdownlint ([#58](https://github.com/alrayyes/scaffold-arch-package/issues/58)) ([c074dbf](https://github.com/alrayyes/scaffold-arch-package/commit/c074dbf009adbd67d9aaf7910277c28b4e487ee5))

## [1.0.7](https://github.com/alrayyes/scaffold-arch-package/compare/v1.0.6...v1.0.7) (2026-09-25)


### Bug Fixes

* **deps:** use bun ecosystem in dependabot.yml, not npm ([67681fa](https://github.com/alrayyes/scaffold-arch-package/commit/67681faa070fbe2f6d0364b045047cd33dd61925))
* **deps:** use bun ecosystem in dependabot.yml, not npm ([eed9f36](https://github.com/alrayyes/scaffold-arch-package/commit/eed9f36b4ca02457b48fbdcc6eee8135b1ba9328)), closes [#48](https://github.com/alrayyes/scaffold-arch-package/issues/48)

## [1.0.6](https://github.com/alrayyes/scaffold-arch-package/compare/v1.0.5...v1.0.6) (2026-09-09)


### Bug Fixes

* **ci:** retry the release-tarball probe instead of trusting one HEAD ([#39](https://github.com/alrayyes/scaffold-arch-package/issues/39)) ([182e013](https://github.com/alrayyes/scaffold-arch-package/commit/182e01373fc4f68e3f1ffb989f80042e565e5742))

## [1.0.5](https://github.com/alrayyes/scaffold-arch-package/compare/v1.0.4...v1.0.5) (2026-09-09)


### Bug Fixes

* **deps:** downgrade bun.lock to lockfileVersion 1 for Dependabot ([#35](https://github.com/alrayyes/scaffold-arch-package/issues/35)) ([211a58a](https://github.com/alrayyes/scaffold-arch-package/commit/211a58a042e1c39c4b81541159fbd9863ab0b85d))

## [1.0.4](https://github.com/alrayyes/scaffold-arch-package/compare/v1.0.3...v1.0.4) (2026-09-03)


### Bug Fixes

* **ci:** regenerate .SRCINFO for 1.0.3 and fix the update order in the docs ([#22](https://github.com/alrayyes/scaffold-arch-package/issues/22)) ([d90b5d5](https://github.com/alrayyes/scaffold-arch-package/commit/d90b5d55c97b92173e052124ab295b454da540b7)), closes [#20](https://github.com/alrayyes/scaffold-arch-package/issues/20)

## [1.0.3](https://github.com/alrayyes/scaffold-arch-package/compare/v1.0.2...v1.0.3) (2026-09-02)


### Bug Fixes

* **ci:** restore checkout ownership after regenerate-srcinfo.sh's builder chown ([#17](https://github.com/alrayyes/scaffold-arch-package/issues/17)) ([ea440c6](https://github.com/alrayyes/scaffold-arch-package/commit/ea440c6c2b4a5f8a0d212db5cf73e884b432e848)), closes [#16](https://github.com/alrayyes/scaffold-arch-package/issues/16)

## [1.0.2](https://github.com/alrayyes/scaffold-arch-package/compare/v1.0.1...v1.0.2) (2026-09-02)


### Bug Fixes

* **ci:** regenerate checksums and .SRCINFO after every release ([#10](https://github.com/alrayyes/scaffold-arch-package/issues/10)) ([99c91e1](https://github.com/alrayyes/scaffold-arch-package/commit/99c91e12386ee112ae03a1881b30e4d1f9ccb320)), closes [#9](https://github.com/alrayyes/scaffold-arch-package/issues/9)
* **ci:** skip build(.)/srcinfo on release-please's own PR ([#13](https://github.com/alrayyes/scaffold-arch-package/issues/13)) ([0025d7a](https://github.com/alrayyes/scaffold-arch-package/commit/0025d7a28f236753ebbaa26cf7ee64a9a5a766b5))

## [1.0.1](https://github.com/alrayyes/scaffold-arch-package/compare/v1.0.0...v1.0.1) (2026-09-02)


### Bug Fixes

* **ci:** add the missing Dependabot auto-merge workflow ([#7](https://github.com/alrayyes/scaffold-arch-package/issues/7)) ([37a3e6d](https://github.com/alrayyes/scaffold-arch-package/commit/37a3e6d0e51a6321367ae89b3d149ffca8bbe292)), closes [#6](https://github.com/alrayyes/scaffold-arch-package/issues/6)

## 1.0.0 (2026-08-29)


### Features

* scaffold arch package template ([23322ba](https://github.com/alrayyes/scaffold-arch-package/commit/23322ba0043e643e628b32b867e83e3b0c6b6ad2))


### Bug Fixes

* license path, bun lockfile version, srcinfo job git call ([4ed0201](https://github.com/alrayyes/scaffold-arch-package/commit/4ed0201080edaf959ad28a3daaa9596f7051cbe3))
* run check-srcinfo.sh as non-root in CI ([869eeb7](https://github.com/alrayyes/scaffold-arch-package/commit/869eeb7fb87026466e49b445f9a64bfa65f24cd6))
