# Build, test, security and deployment pipeline

## Scope

This is the `tbols2721/nightlightd` fork of [upstream nightlightd](https://github.com/umutdinceryananer/nightlightd). The Linux X11/XRandR daemon, CLI, tray, TUI and settings panel share a Rust workspace. Do not assume Wayland support or that upstream releases are releases of this fork. Source of truth: [CI](.github/workflows/ci.yml), [release workflow](.github/workflows/release.yml), [upstream release procedure retained here](docs/RELEASING.md), [README](README.md), and [agent guidance](AGENTS.md).

## CI triggers and checks

The `CI` workflow runs on each push and pull request. A newer run on the same ref cancels the older run. The `check` job uses Ubuntu latest with the runner's stable Rust, installs Clippy and rustfmt, caches Cargo dependencies/build outputs through Swatinem/rust-cache, checks formatting, runs Clippy with warnings as errors, builds all workspace targets, and tests the workspace.

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo build --workspace --all-targets
cargo test --workspace
```

Use a disposable checkout with the Rust toolchain, the checked-in Cargo.lock and dependencies available. No live desktop gamma, packages, user systemd services or autostart may be changed for automated checks. The upstream workflow uses version-tagged Actions (`actions/checkout@v4`, `Swatinem/rust-cache@v2`), not pinned SHA references; Cargo commands are not uniformly `--locked`. No dedicated secret, dependency-advisory, or CodeQL gate is declared in these checked-in workflows. Do not describe this as a security audit; dependency lock enforcement, action pinning and security gates are separate review work.

Both workflows report active in this fork. The default branch is main with active no-deletion/no-non-fast-forward protection, and version tags matching `v*`, `rust-v*` or numeric-leading names cannot be updated or deleted. At review time there is no separate Verified merge checks ruleset for this fork. Require a normal reviewed PR with the CI check green in practice; never bypass checks, rewrite history or alter protected tags.

## Release trigger and package jobs

A new `v*` tag pushed to this fork triggers `Release`, separate from the CI job. A main branch merge or documentation update does **not** mint a tag or release. A release is a separately approved operation. The workflow has `contents: write` only for the release workflow; CI is `contents: read`. Release uses Ubuntu 24.04 (not latest) to target glibc 2.39/Mint 22. It builds the workspace with `cargo build --release --workspace`, installs cargo-deb with `cargo install cargo-deb --locked` (no exact package version fixed in the command), builds two packages from existing outputs, and validates package metadata:

- `nightlightd_*_amd64.deb` must not declare the graphics-stack dependencies listed in the workflow.
- `nightlightd-panel_*_amd64.deb` must declare libgl1.
- No package may require libc6 newer than 2.39.

The job fetches the annotated tag object, extracts its message as release notes, and calls `gh release create --verify-tag` with the two .deb files. The job uses the runner-provided `github.token` as `GH_TOKEN`; no separately configured repository secret is referenced. There is no automatic binary signing, checksum manifest, musl tarball upload, AUR push or physical acceptance step in this workflow. The workflow creates rather than edits a release; never rewrite a tag or overwrite an existing asset if publication fails. Review the actual release and SHA, then issue a **new** version if a correction is needed.

## Prerequisites, deployment and rollback

Follow [docs/RELEASING.md](docs/RELEASING.md) for the release checklist: green CI, owner-authorized real X11/suspend/monitor checks, workspace version/Cargo.lock/README consistency, annotated tag and verification. The post-CI musl tarball, clean-container Debian package install test and AUR workflow are documented manual upstream steps. Do not publish to upstream or AUR from this fork without separate authorization. Do not assume the upstream release page linked in README belongs to this fork.

Install or restart services only on an authorized host after reviewing the README. The Debian package split is intentional; install the settings panel only if needed. A rollback to a previously verified matching package version is separate user-approved work; preserve user configuration and use the platform's package manager rather than replacing release assets or moving tags. Revert repository changes via a reviewed PR. Stop on package metadata errors or CI failure; do not change graphics-stack/glibc constraints just to make a build succeed.

## Evidence and limits

As of 2027-01-01, no release assets or main-branch CI runs were returned by the fork's release and Actions listings; the upstream README contains upstream deployment evidence, not this fork's verified release history. The documentation-only review passed local Markdown links, `cargo fmt --all --check` and `cargo metadata --no-deps --locked --offline` for all five workspace members. It did not run Clippy, compilation, workspace tests or package release steps; the exact documentation PR had no hosted CI run. Validate the exact PR CI and main workflow before claiming this fork built or tested. No physical X11/GPU, screen or suspend behavior is established by Rust unit tests alone. This documentation changes no workflow, package version or runtime behavior.
