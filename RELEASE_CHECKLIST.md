# Release checklist

Use this for every tool release. `fmv-core` must be published before `fmv-rs`
or `fcp-rs` when its version is bumped.

1. **Working tree**
   - `git status` clean; dependencies refreshed (`cargo update` when needed);
   - no yanked crates in `Cargo.lock` (watch `cargo publish` warnings).
2. **Quality gates**
   - `cargo fmt --all --check`
   - `cargo clippy --all-targets -- -D warnings`
   - `cargo test` (and `FMV_REQUIRE_CROSS_DEVICE=1` / `FCP_REQUIRE_CROSS_DEVICE=1`
     with a second filesystem)
   - stress script for move/copy/remove changes
   - sanitizer job green in CI
   - MSRV job green in CI
3. **Docs and packaging**
   - version bumped in `Cargo.toml` and lockfile updated;
   - `CHANGELOG.md` has a dated release section;
   - `README.md` commands/version URLs updated;
   - `docs/<tool>.1` updated;
   - completions smoke-tested (`bash -n`, `zsh -n`, `fish -n`);
   - `packaging/aur/PKGBUILD` updated and `.SRCINFO` regenerated with
     `makepkg --printsrcinfo > .SRCINFO`.
4. **Release commit and tag**
   - commit `release: <version>`, create tag `v<version>`, push `main` and tag;
   - wait for CI and Release workflows to pass;
   - verify release assets include gnu + musl tarballs, `.sha256`, and man page.
5. **Publish**
   - publish dependency crates first (`fmv-core`), then tool crate
     (`cargo publish --locked`);
   - verify with `cargo search <crate> --limit 1`;
   - update AUR repos (`ffind-rs-bin` checksum from the musl tarball when
     applicable) and verify `git push` succeeded.
6. **After release**
   - update profile README/Roadmap if a new tool or version line was added;
   - check old GitHub URLs redirect and README links work.
