# Agent instructions: nightlightd

## Scope
- This repository is a fork of [umutdinceryananer/nightlightd](https://github.com/umutdinceryananer/nightlightd); the fork default branch is main.
- Keep upstream code and fork-specific commits intact. Compare upstream before changes; do not force-push, rewrite history, change release tags, or open upstream PRs without approval.
- Work in a separate branch or checkout. Keep changes narrowly scoped, review the diff, and record exact checks and limitations before merging.

## Development and validation
- Read README.md and CLAUDE.md. Preserve the Linux X11/XRandR boundary and separation of daemon, CLI, tray and settings panel.
- Run cargo fmt --all --check; cargo clippy --workspace --all-targets -- -D warnings; cargo build --workspace --all-targets; cargo test --workspace.
- Run tests on synthetic/display-isolated fixtures. Do not alter the live screen gamma, X11 session, user systemd services, autostart or packages.
- Wayland support is not established; do not claim it from an X11 test.

## Security
- Keep secrets, local settings, logs and personal data out of Git. Do not expose credentials in logs or fixtures.
- Do not run live provider calls, install globally, or change system or account settings as part of automated tests.
