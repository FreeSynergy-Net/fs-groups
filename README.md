# FreeSynergy Groups – data package

fs-groups is a **data package**: it holds no program code. Groups and their members are served by the module `group` (repo `fs-module-group`, owner of the
ActivityStreams 2 `Group` and the W3C ORG `Membership`); the program is the description of how to show them.

- `program.toml` – the program file (format fsp/1, hand-written): the program, the module ranges it needs and its frontend; the frontend file under `forms/` carries the header fsf/1.
- `forms/groups.toml` – the ONE frontend `groups-manager`: groups on the left, the chosen group and its members on the right; views members, former members, trash. See `forms/README.md`.
- `packaging/` (the desktop entry and the frontend metainfo) and `.github/` (the check caller) are kept by hand; the generator is retired.

The package is one noarch RPM `fs-groups` (built by CI on a tag). It needs a host that draws the frames `split` and the block `toolbar`
(`fs-starter >= 0.8.0`).

**State:** 0.0.7 needs `fs-starter` 0.8.0 or newer (working version, only lightly tested, may change; 0.0.6 is the last tag). 0.0.5 re-pins the checks against fs-kernel-forms v0.7.0 (no change in content). 0.0.4 was the first release on the new module (v0.0.3 failed its release run: old pin, no group in the catalog). Nesting (sub-groups, move under a group) and invitations are shown as locked lines ("not finished yet"): the module does not serve them in a stable form.

## What moved

Version 0.0.3 removed the old Rust code (core, server, window, tests; 147 files). Nothing is lost: the state before is commit
`fe2fffe7911ff1ec55a11ff4546ce1945813b545` (the head of `main` before this change; it stays in the Git history). The old program is not available from this package any more: the command line, the local socket server, delegations and the AI rule files.

## Licence and rules

Dual licensed `MIT OR Apache-2.0` (`LICENSE-MIT`, `LICENSE-APACHE`). `.fs-rules.toml` sets the coding rules the CI gate reads.

Written with the help of Claude (Anthropic).
