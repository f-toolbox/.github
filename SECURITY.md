# Security policy

The f-toolbox tools are local Linux command-line utilities that manipulate the
filesystem. A bug that can lead to data loss, unintended recursive deletion,
symlink traversal, privilege issues, or malformed JSON used by an automated
pipeline is treated as a security issue.

## Supported versions

Security fixes are provided for the latest released version of each tool:

- `fmv-rs` / `fmv-core`
- `fcp-rs`
- `ffind-rs`
- `frm-rs`

## Reporting a vulnerability

Please report vulnerabilities privately using GitHub Security Advisories on the
affected repository:

- https://github.com/f-toolbox/fmv/security/advisories/new
- https://github.com/f-toolbox/fcp/security/advisories/new
- https://github.com/f-toolbox/ffind/security/advisories/new
- https://github.com/f-toolbox/frm/security/advisories/new

Include the affected version, a minimal reproduction command, the filesystem
and kernel, and the expected versus actual result. Do not open a public issue
with exploit details until a fix or mitigation is available.

## Scope

In scope:

- path traversal or symlink following that deletes or overwrites unintended
  data, especially in `frm` and `fcp`;
- safety-check bypasses in `frm` (root, `$HOME`, cwd, mount points);
- memory leaks, use-after-free, or panics reachable from CLI arguments;
- JSON output corruption that could mislead an automation script.

Out of scope:

- issues that require an already-compromised local account or root already
  running `--no-preserve-root`;
- the documented non-goals in [CONTRACT.md](CONTRACT.md).
