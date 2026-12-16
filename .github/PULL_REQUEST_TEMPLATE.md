## Summary

<!-- What changed and why? Link the issue if applicable. -->

## Checklist

- [ ] Tests added/updated and passing (`cargo test`)
- [ ] `cargo fmt --all --check` and `cargo clippy --all-targets -- -D warnings`
- [ ] README / `docs/<tool>.1` updated when behavior or flags changed
- [ ] Shell completions updated when flags changed
- [ ] `CHANGELOG.md` entry added
- [ ] Safety implications reviewed (symlinks, overwrites, protected paths, cross-device)
- [ ] Cross-device/stress checks run when touching move/copy/remove paths
