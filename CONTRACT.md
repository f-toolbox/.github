# f-toolbox tool contract

This document defines the conventions shared by `fmv`, `fcp`, `ffind`, and
`frm`. Tool-specific behavior is documented in each repository's README and
man page; deviations from this contract must be noted there.

## Common CLI options

| Option | Tools | Meaning |
|:---|:---|:---|
| `-f, --force` | fmv, fcp, frm | Force overwrite/removal; never prompt |
| `-i, --interactive` | fmv, fcp, frm | Prompt before each overwrite/removal |
| `-n, --no-clobber` | fmv, fcp | Do not overwrite existing destinations |
| `-u, --update` | fmv, fcp | Act only when source is strictly newer |
| `-j, --threads=N` | fmv, fcp, ffind, frm | Worker threads: 1–256 (fmv/fcp/frm), 1–1024 (ffind); default available CPUs capped at 8 |
| `--one-file-system` / `--xdev` | fmv, fcp, ffind, frm | Do not cross filesystem boundaries |
| `--json` | fmv, fcp, ffind, frm | Line-delimited JSON on stdout; no human text mixed in |
| `--dry-run` | fmv, fcp, frm | Validate/report without modifying the filesystem; one event per operand, no recursion |
| `-v, --verbose` | fmv, fcp, frm | Human-readable per-operation output |
| `--generate-completions=SHELL` | all | Print shell completions (bash, zsh, fish where supported) |
| `-h, --help`, `-V, --version` | all | Help and version output |

Tool-specific exceptions:

- `ffind --json` streams match records (path, type, size, mtime, mode, flags,
  optional lines/hash/score) rather than event/summary lines; `--dry-run` is not
  a finder operation.
- `frm --json` events and skip reasons are defined in `crates/frm` / docs/frm.1.
- `fcp --reflink[=auto|always|never]`; `fmv/fcp --backup[=CONTROL]`, `--suffix`,
  and `--preserve[=ATTR_LIST]` share semantics.

## JSON conventions

- Every line on stdout is one complete JSON object when `--json` is active.
- Human-readable progress, prompts, summaries, and errors go to stderr (or are
  suppressed in JSON mode). `--json` errors are emitted as objects:
  `{"event":"error","message":"..."}`.
- Event names use past tense for completed actions (`moved`, `copied`,
  `removed`) and `would_*` for dry runs (`would_move`, `would_copy`,
  `would_remove`).
- Skip events are `skipped` / `would_skip` with a `reason` field.
- `--dry-run --json` always ends with a summary whose `dry_run` is `true`.
- Each tool ends with:
  `{"event":"summary","<operation>":N,"skipped":N,"declined":N,"failed":N,"dry_run":BOOL}`.
- `skipped` counts intentional skips (including `--no-clobber`, `--update`, and
  interactive declines in fmv/fcp). `declined` counts declined prompts;
  `failed` counts errors (plus declined prompts where the tool's exit code
  treats decline as failure).
- `ffind --json` match records include `path`, `type` (`file`, `directory`,
  `symlink`, `other`), `size`, `mtime`, `mode`, `is_exec`, optional `uid`,
  `lines`, `crc32` OR `sha256`, and `score`. Non-UTF-8 paths are replaced with
  U+FFFD in JSON `path`.

## Exit status

| Tool | 0 | 1 |
|:---|:---|:---|
| `fmv` | all operands moved or intentionally skipped (`-n`/`-u`) | any operand failed, or an `-i` prompt was declined (matches GNU `mv`) |
| `fcp` | all operands copied or intentionally skipped | any operand failed, or an `-i` prompt was declined (matches GNU `cp`) |
| `ffind` | search completed (even with zero matches) | invalid arguments, traversal/I/O failure, or `-X`/`--exec-batch` command failed |
| `frm` | all operands removed, ignored with `-f`, skipped by filters, or declined interactively | any operand failed or was refused by a safety check (declined `-i` follows GNU `rm` and exits 0) |

## Safety invariants

- `fmv` and `fcp` overwrite existing destinations through a temporary file in
  the destination directory followed by an atomic rename; a failed overwrite
  leaves the previous file intact. Fresh destinations are written directly.
- Target symlinks and hard links are replaced rather than written through.
- Extended attributes, POSIX ACLs, and SELinux labels are copied best-effort;
  unsupported attributes do not abort a move/copy.
- `frm` never follows symlinks, never crosses mount points unless explicitly
  allowed, and refuses `/`, `$HOME`, the current directory, their ancestors, and
  mount points unless `--no-preserve-root` is passed.
- `ffind` only follows symlinks with `-L` and detects ancestor cycles.

## Documentation and release gates

Every feature change must keep these in sync:

1. tests (unit, differential/integration where applicable);
2. `README.md` and `docs/<tool>.1`;
3. shell completions when options change;
4. `CHANGELOG.md`;
5. `packaging/aur/PKGBUILD` + `.SRCINFO` on release.

Releases follow [RELEASE_CHECKLIST.md](RELEASE_CHECKLIST.md).
