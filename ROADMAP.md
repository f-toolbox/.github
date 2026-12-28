# Roadmap

f-toolbox builds a small family of dependable Linux filesystem CLIs. The goal
is quality and consistency across every repository, not the number of tools.

## Current tools

| Tool | Repo | Version (crates.io) | AUR |
|:---|:---|:---|:---|
| `fmv` | [f-toolbox/fmv](https://github.com/f-toolbox/fmv) | `0.4.3` | `fmv-rs` |
| `fmv-core` | inside `f-toolbox/fmv` | `0.1.2` | — |
| `ftool-common` | [f-toolbox/ftool-common](https://github.com/f-toolbox/ftool-common) | `0.1.0` | — |
| `fcp` | [f-toolbox/fcp](https://github.com/f-toolbox/fcp) | `0.3.0` | `fcp-rs` |
| `ffind` | [f-toolbox/ffind](https://github.com/f-toolbox/ffind) | `0.7.0` | `ffind-rs`, `ffind-rs-bin` |
| `frm` | [f-toolbox/frm](https://github.com/f-toolbox/frm) | `0.1.3` | `frm-rs` |

## P0 — organization hygiene and release discipline

- [x] Organization profile and common community health files.
- [x] Repositories transferred to `f-toolbox` and metadata updated.
- [x] Dependency refresh and patch releases for yanked packages and updated
      `repository` metadata.
- [x] Repository topics, branch protection against force-push/deletion,
      Dependabot, and `cargo audit` in CI.
- [x] Shared CLI/JSON/exit-code contract and release checklist.

## P1 — remove duplication and prove quality

- [x] Extract genuinely duplicated size/time/filter parsing used by `ffind` and
      `frm` into a small shared crate; leave tool-specific CLI parsing local.
- [x] Property/fuzz tests for parser input, symlink-cycle traversal, and JSON
      streaming.
- [x] Coverage reporting in CI and explicit review of uncovered error paths.
- [x] Filesystem matrix checks: ext4, tmpfs, btrfs (ACL/xattr/reflink), normal
      user and root, automated by `scripts/fs-matrix.sh` in each tool repo.
- [x] `cargo deny` / `cargo machete` checks and tracked benchmark baselines.

## P2 — product polish

- [x] Organization landing page with install matrix and honest benchmark notes
      at [f-toolbox.github.io](https://f-toolbox.github.io).
- [x] `cargo binstall` metadata and consistent binary release checksums
      (per-file `.sha256` files plus combined `SHA256SUMS`, verified by release CI).
- [x] `ffind --files-from` root lists from files or stdin, including
      NUL-separated input and multiple roots.
- [x] `ffind` filesystem compatibility hardening (`statx`→`fstatat` fallback,
      inode-0 cycle fallback, NTFS metadata smart ignores) with CI matrix over
      ext4, tmpfs, btrfs, NTFS3, ntfs-3g, exFAT, VFAT, and XFS.
- [x] `fcp --sparse=auto|always|never` with GNU-compatible `--reflink=always`
      restriction, backed by `fmv-core` `SparseMode`.
- [ ] Large-tree parallelism for `fmv`/`fcp` (bounded streaming work queue).
- [x] `ffind` NTFS/FUSE traversal optimizations (buffered `getdents64` reads,
      listing-derived `.gitignore` detection, `dirfd`-relative `statx`) and
      `--stream` for streaming fuzzy matches.

## Non-goals

- Cross-platform ports: these tools use Linux syscalls directly.
- Daemons, telemetry, or network dependencies.
- Shipping new `f*` tools before the current four share the same quality bar.
- Replacing GNU coreutils in cases where Linux-specific safety semantics
  conflict with compatibility (documented per tool).
