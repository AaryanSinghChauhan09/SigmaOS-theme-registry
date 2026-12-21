# Changelog

## Unreleased

### Added

- Add CONTRIBUTING.md (2026-12-02, `728c803`)
- Add SECURITY.md (2026-12-02, `02a85b7`)
- Add docs directory (2026-12-02, `e4b453b`)
- Add CHANGELOG.md (2026-12-02, `7334f91`)
- Add Wiki documentation links to README (2026-11-24, `e15544e`)
- Add AGENTS.md and COMPONENT.tomL (2026-11-23, `a7f3eb8`)
- Add theme: Blood and Bone (blood-and-bone) (2026-09-23, `4c0eb51`)
- Add theme: Year of the Linux Desktop (theme-year-linux-desktop) (2026-09-21, `5ad83af`)
- Add theme: Familiar (theme-familiar) (2026-09-21, `88a0a2f`)
- Add theme: Pink Fluffy Unicorn (pink-fluffy-unicorn) (2026-09-19, `33ddac8`)
- Add theme: Matrix Trilogy (matrix-trilogy) (2026-09-22, `e503d8b`)
- Add theme: South Jutland Coffee Table (south-jutland-coffee-table) (2026-09-19, `ec181db`)
- Add theme: Blade Runner (blade-runner) (2026-09-19, `41fed7b`)
- Add theme: Aegean Sunset (aegean-sunset) (2026-09-19, `a1f2d2d`)
- Add theme: Sequoia Light (sequoia-light) (2026-09-18, `82f3ee8`)

### Fixed

- Fix submission cancels, repeat notices, unchecked overrides and public hide reasons (2026-10-23, `8eea92b`)

### Changed

- Point the registry repo default at SigmaOS-theme-registry (2026-12-06, `afb8860`)
- standardize to GPL-3.0-or-later (2026-11-30, `e8c9f65`)
- tools-sigmaos v2.1: dual manifest dep parsing + check command (2026-11-24, `e29eeca`)
- Upgrade tools-sigmaos.sh to v2 with interconnect commands (2026-11-24, `6219982`)
- Harden submissions, revalidate on rule changes, phase uploads (2026-10-23, `d0d1a94`)
- Tell artists when their theme leaves the catalog (2026-09-27, `d8fb987`)
- Remove imported themes that don't pass validation (2026-09-27, `446d2e4`)
- Keep only live themes on R2 (2026-09-27, `be20860`)
- Batch the build's GitHub lookups through GraphQL (2026-09-27, `56f32de`)
- Post a change digest for each catalog build (2026-09-27, `215fd2f`)
- Pin registry entries to their GitHub repo id (2026-09-27, `f0895bd`)
- Drop failing themes from the catalog immediately (2026-09-27, `91452e5`)
- Keep REPO_ findings out of the catalog (2026-09-27, `8b3b813`)
- Include repo in submission PR comment (2026-09-22, `a8c072d`)
- Change post-published msg to reflect a pre-launch status (2026-09-22, `06f5afc`)
