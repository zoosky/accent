# Changelog

All notable changes to this crate are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `scripts/release.sh`: tag and publish a release after the release PR
  is merged. It verifies the branch, the tree, the version, the
  changelog entry and the tag. It packages the crate with a dry run,
  and only then tags, pushes and publishes.
- CI checks `Cargo.lock` with `cargo audit` on each push and pull
  request, and every Monday, because a new advisory can apply with no
  change in this repository. The job fails on a vulnerability that
  `.cargo/audit.toml` does not accept.

### Security

- Accept RUSTSEC-2026-0620 in `.cargo/audit.toml`. The AVX-512 backend
  of `curve25519-dalek` 4.1.3, which `pgp` uses, can compute a wrong
  scalar multiplication with a point that an attacker selects. The fix
  is in 5.1.0 only, and `pgp` 0.21.1 still requires 4.x. A build uses
  that backend only on a nightly compiler and a CPU with AVX-512. The
  installer verifies against its embedded key, and the worst case is a
  valid signature that fails, so the install stops.
- Update `rustix` from 1.1.4 to 1.1.6 in the lockfile. This clears the
  unsound warning RUSTSEC-2026-0486 in the xattr functions.

## [0.1.4] - 2026-11-05

### Security

- Update `zip` from 8.6.0 to 9.4.0. This clears four RustSec advisories
  against the Windows extraction path, among them RUSTSEC-2026-0369
  (critical): `ZipArchive::extract` applied Unix permissions through
  symlinks without confinement of the target. The other three are
  RUSTSEC-2026-0367, RUSTSEC-2026-0368 and RUSTSEC-2026-0429.
- Update `rustls` to 0.23.46, `rustls-webpki` to 0.103.16 and
  `webpki-roots` to 1.0.11 in the lockfile. This clears
  RUSTSEC-2026-0285, RUSTSEC-2026-0346, RUSTSEC-2026-0348,
  RUSTSEC-2026-0349, RUSTSEC-2026-0381 and RUSTSEC-2026-0382.
- Add `.cargo/audit.toml`. It documents two accepted advisories in the
  `pgp` tree (RUSTSEC-2023-0071, RUSTSEC-2026-0387). Both are timing
  side channels in private-key operations. The installer only verifies
  signatures with a public key, so no secret is exposed. No `pgp`
  release removes the two crates yet.

## [0.1.3] - 2026-08-29

### Added

- Alpine Linux support. On a musl-based system `accentup` installs the fully
  static `*-unknown-linux-musl` build (published from Accent CMS v0.26.0
  onward) instead of the glibc build that cannot start there; glibc systems
  keep the gnu build. Detection probes the musl loader at
  `/lib/ld-musl-<arch>.so.1`, then `ldd`, and defaults to glibc. A failed
  musl download names the first release that ships one.

## [0.1.2] - 2026-08-29

### Fixed

- The downloaded binary is run once (`accent --version`) before it is put in
  place. A release that verifies but cannot start on this system -- the
  v0.25.0 Linux binaries needed glibc 2.39 and the loader refused them on
  Debian 12 and Ubuntu 22.04 -- used to install under "Installation
  complete!"; it now fails with the loader's message, the glibc the release
  needs and the one the system has, and leaves any earlier installation
  untouched. The README states the Linux floor (glibc 2.28).

## [0.1.1] - 2026-08-28

### Fixed

- The archive unsafe-path guard used `is_absolute()`, which on Windows is
  false for a rooted entry like `/tmp/x` (no drive) and a prefixed one like
  `C:x` (no root). It now refuses any prefix, root, or `..` component on
  every platform.
- On Windows, updating in place left the previous binary behind as
  `.accent.exe.old`. It is removed once the new binary is in place; if the
  old one is still running, the next install clears it.
- The test suite is Windows-correct: it no longer hardcodes `accent` where
  the binary is `accent.exe`, and the signed fixtures are protected from
  line-ending conversion on checkout. CI on `windows-latest` had been red
  since the first release and now runs the live install there.

## [0.1.0] - 2026-08-26

First release.

### Added

- `accentup install`, `update`, `uninstall`, `which`. A bare `accentup`
  installs.
- Downloads the release archive for the host from `AccentCMS/accent`,
  resolving `latest` through the `releases/latest` redirect rather than the
  GitHub API, so runs in CI are not subject to the unauthenticated API rate
  limit.
- Mandatory verification: the detached OpenPGP signature over
  `checksums-<version>.txt` is checked against the release signing key
  compiled into the binary, then the archive is checked against that file.
  Neither step can be skipped, and the key is never fetched over the network.
- Installs to the same locations as the shell installers — `~/.local/bin` on
  Linux and macOS, `%LOCALAPPDATA%\accent` on Windows — via a copy-then-rename
  that never leaves a half-written binary on PATH.
- Warns when the install directory is not on `PATH`, and when `accent`
  resolves to a different binary that shadows the one just installed.
- `ACCENT_VERSION`, `ACCENT_FORCE`, `ACCENT_INSTALL_DIR` and `ACCENT_REPO`,
  with the same semantics as the shell installers; an explicit flag always
  wins over its variable.

[Unreleased]: https://github.com/zoosky/accent/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/zoosky/accent/releases/tag/v0.1.1
[0.1.0]: https://github.com/zoosky/accent/releases/tag/v0.1.0
