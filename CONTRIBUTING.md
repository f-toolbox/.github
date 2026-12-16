# Contributing to f-toolbox

Thanks for helping improve the tools. These projects are small, Linux-only CLI
utilities, so changes should stay focused, deterministic, and easy to audit.

## Ground rules

- Read [CONTRACT.md](CONTRACT.md) before changing flags, JSON events, exit codes,
  or documentation.
- Every user-visible behavior change needs tests, README/man updates, shell
  completions when flags change, and a `CHANGELOG.md` entry.
- Do not add a new tool or broad feature while an existing one has failing
  quality gates. Prefer finishing over expanding.
- Never follow symlinks accidentally, never truncate an overwrite in place, and
  keep destructive operations conservative by default.
- No network access, daemons, telemetry, or platform-specific abstractions on
  the hot path.

## Development setup

- Linux kernel 4.11+ for `statx(2)`-based tools.
- Rust 1.88+ (Edition 2024).
- Standard tools: `git`, `bash`, `hyperfine` for benchmarks.

## Checks before opening a PR

Run the same gates as CI:

```bash
cargo fmt --all --check
cargo clippy --all-targets -- -D warnings
cargo test
```

Cross-device suites can be made mandatory when a second filesystem is
available:

```bash
FMV_REQUIRE_CROSS_DEVICE=1 cargo test   # fmv / fcp
```

Also run the relevant stress script when touching removal, copying, or moving:

```bash
FMV=target/debug/fmv FILES=500 CYCLES=2 SRC=/tmp/fmv-stress/src DST=target/fmv-cross-test/stress ./scripts/stress.sh
FRM=target/debug/frm FILES=500 CYCLES=2 ./scripts/stress-rm.sh
```

## Documentation expectations

Every tool repository keeps these in sync:

- `README.md` — install, options, JSON events, compatibility, benchmarks.
- `docs/<tool>.1` — man page.
- `CHANGELOG.md` — user-visible changes under `Unreleased` or the release
  version.
- `packaging/aur/` — PKGBUILD and generated `.SRCINFO` when the version changes.

## Commits and versions

Use Conventional Commit-style messages (`feat:`, `fix:`, `docs:`, `test:`,
`chore:`). Keep version bumps and release commits separate from feature work
when practical. Add a changelog entry for any observable change.

## Reporting bugs and security issues

- Bugs and feature requests: open an issue with the template.
- Security issues: do **not** open a public issue; follow [SECURITY.md](SECURITY.md).
