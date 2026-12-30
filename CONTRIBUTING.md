# Contributing

## Development

Install a stable Rust toolchain. All CI checks can be reproduced locally:

```sh
cargo fmt --all -- --check   # formatting
cargo clippy -- -D warnings  # lint
cargo test                   # tests
cargo build                  # build
```

Shell scripts are formatted with `shfmt`:

```sh
go run mvdan.cc/sh/v3/cmd/shfmt@v3.13.1 -d scripts/*.sh
```

## Releasing

Releases are cut from `main`. The release workflow is:

1. **Prepare the release PR** (via workflow dispatch on `prepare release PR`):
   - Runs `scripts/set-version.sh <version>` which updates both `Cargo.toml` and `Cargo.lock`.
   - Opens a PR from `release/v<version>` into `main`.
2. **Review and merge the release PR**: CI runs `cargo publish --dry-run` against the release branch.
3. **Create a GitHub release** tagged `v<version>`: this triggers `cargo publish` (production) and the binary release workflow.
4. **Downstream cascade (automatic)**: once the release is published (`release: released`), the
   `prepare downstream release updates` workflow (`.github/workflows/prepare-downstream-release.yml`)
   sends a `gitignore-in-release-published` repository dispatch to
   `gitignore-in/homebrew-gitignore-in` and `gitignore-in/gh-action` so that each can prepare its own
   release update. The release is not fully rolled out until those downstream updates are reviewed
   and merged in their repositories.

### Downstream cascade

- The dispatch uses the `DOWNSTREAM_RELEASE_PAT` repository secret. If it is missing, the
  workflow fails at its first step.
- If a dispatch fails, check the run of `prepare downstream release updates` in the Actions tab. The
  workflow can be re-run manually with `workflow_dispatch` by passing the release tag (for example,
  `v0.2.0`).
- Separately, `rehearse downstream release preparation`
  (`.github/workflows/rehearse-downstream-on-main.yml`) runs on every push to `main` and sends the
  same event with `mode: dry-run` to both downstream repositories. Treat it as a rehearsal of the
  cascade, not as a release step.

### Why both Cargo.toml and Cargo.lock must be updated

`scripts/set-version.sh` updates both files in one step. Updating only `Cargo.toml`
leaves `Cargo.lock` with the old `gitignore-in` version; the subsequent `cargo build`
in CI regenerates `Cargo.lock` locally but does not commit it, so `main` retains a
stale lock after merge. The perl substitution in `set-version.sh` keeps both files
in sync as part of the release PR diff.

## Dependency updates

Renovate manages most dependency updates automatically. For dependency PRs that fail
CI, check whether the `Cargo.lock` has diverged from `Cargo.toml`.
