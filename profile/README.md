# f-toolbox

Fast, scriptable Linux filesystem tools. Landing page with install options and
benchmark baselines: [f-toolbox.github.io](https://f-toolbox.github.io).

Small, single-purpose CLIs that replace everyday coreutils commands with
parallel workers, direct Linux syscalls, safe defaults, and machine-readable
output.

## Tools

| Tool | What it does | Install |
|:---|:---|:---|
Prebuilt glibc and musl x86_64 Linux binaries are available through `cargo binstall <crate>` after installing `cargo-binstall`, and every GitHub release includes per-file `.sha256` checksums plus a combined `SHA256SUMS` manifest.

| **[fmv](https://github.com/f-toolbox/fmv)** | Multi-threaded `mv` replacement. Cross-filesystem tree moves, atomic overwrites, hard-link and xattr/ACL preservation, GNU-style backups. | `cargo install fmv-rs` · `paru -S fmv-rs` |
| **[fcp](https://github.com/f-toolbox/fcp)** | Multi-threaded recursive copier. Parallel file copies, chunked large files, FICLONE reflinks, sparse file control (`--sparse`), atomic overwrites, metadata preservation, GNU-style backups. | `cargo install fcp-rs` · `paru -S fcp-rs` |
| **[ffind](https://github.com/f-toolbox/ffind)** | High-performance parallel file finder. Work-stealing traversal, `getdents64`/`statx` with `fstatat` fallback, ext4/btrfs/XFS/NTFS/exFAT/VFAT support, `.gitignore` support, root lists (`--files-from`), fuzzy matching with `--stream`, JSON streaming, hashes. | `cargo install ffind-rs` · `paru -S ffind-rs` |
| **[frm](https://github.com/f-toolbox/frm)** | Fast, safe parallel remover. Bottom-up tree deletion, protected `/`/`$HOME`/cwd/mount points, symlink safety, age/size/type/empty cleanup filters. | `cargo install frm-rs` · `paru -S frm-rs` |
| **[ftool-common](https://github.com/f-toolbox/ftool-common)** | Shared byte-size, age, and date filter parsing for `ffind` and `frm`. | `cargo add ftool-common` |
| **[fmv-core](https://crates.io/crates/fmv-core)** | Shared copy, metadata, xattr, backup, and worker-pool engine used by `fmv` and `fcp`. | `cargo add fmv-core` |

## Shared principles

- **Linux-native:** `renameat2(2)`, `copy_file_range(2)`, `getdents64`, `statx(2)`
  and `FICLONE` where useful; no cross-platform abstractions on the hot path.
- **Parallel by default:** worker pools for independent files and chunked
  copying for large ones.
- **Safe overwrites:** existing destinations are replaced through a temporary
  file and an atomic rename, never truncated in place.
- **Scriptable:** line-delimited `--json`, `--dry-run`, stable exit codes, and
  shell completions.
- **Metadata aware:** mode, ownership, timestamps, hard links, extended
  attributes, POSIX ACLs, and SELinux labels.
- **Tested hard:** GNU differential suites, cross-device integration tests,
  stress loops under file-descriptor and memory limits, and nightly
  AddressSanitizer/LeakSanitizer runs.

## Quick examples

```bash
fmv -j8 archive/ /mnt/backup/          # parallel tree move
fcp -a project/ /mnt/backup/           # archive-mode recursive copy
ffind -p "src/main" .                  # full-path search
ffind --hash --hash-algo sha256 --json # duplicate-hunting stream
frm -r --older-than 30d -t f /tmp/data # selective safe cleanup
```

## Repositories

- [fmv](https://github.com/f-toolbox/fmv) — mover + `fmv-core`
- [fcp](https://github.com/f-toolbox/fcp) — copier
- [ffind](https://github.com/f-toolbox/ffind) — finder
- [frm](https://github.com/f-toolbox/frm) — remover
- [ftool-common](https://github.com/f-toolbox/ftool-common) — shared filter parsers
- [wall-vault](https://github.com/Sqrilizz/wall-vault) — wallpapers by Sqrilizz

## License

MIT across the tool repositories.
