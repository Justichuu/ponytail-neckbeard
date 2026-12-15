# Changelog

Every notable change to this project, newest first, written for the people who use it, not a list of commits.
Format: Keep a Changelog 2.0.0 (keepachangelog.com/en/2.0.0). Versions: ChuuVersion, tags invented in U's naming: up to 8 faces of 1, 0 and u with a dot (u.1.0u, 1u10.01uu).
Stages: experimental, staging (waiting for a Review yes), stable (HEAD at a version tag); manifests keep their formats.
A release moves everything under Unreleased to `## [VERSION] - YYYY-MM-DD`; empty sections are left out.
Each entry carries its tag: [W] witnessed, naming the run that showed it; [R] reasoned; [A] asserted.
Not checked says what was not, and the one thing that would settle it.

## [Unreleased]

### Changed

- [R] Keep the upstream verification checkout in ignored `data/upstream/`
  (`scripts/verify.js` reads it from the repository root). The package name
  stays `ponytail-neckbeard`.
- [R] README: the folder-name sentence now says scripts find their files from
  the repository root, so the folder can have any name (2026-12-14).

### Fixed

- [R] `package.json` `files` now lists `scripts/`, so the `ponytail-try`
  command (`bin`) and `scripts/verify.js` are in a packed package
  (2026-12-14). No test was added or run for this.

### Not checked

- `npm test`, `npm run try` and `npm run verify` were not run on 2026-12-14:
  the session had no shell.
