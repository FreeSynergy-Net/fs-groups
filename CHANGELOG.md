# Changelog

## Unreleased

### English
- Changed (fsf wave + program file; AI-assisted by Claude Sonnet 5.5): the program file is `program.toml` (format fsp/1, hand-written: the program, the module ranges, the frontend); the frontend file takes the header fsf/1 (format, name, extends, title, style; the engine default applies). Removed, nothing reads them any more: `scaffold.toml`, `packaging/layout/`, `packaging/help.toml` (if present), the empty `catalog/settings.toml` (if present), `.github/workflows/windows.yml` (it ran the retired blueprint check) and `release.yml` (built from the removed scaffold; a new release workflow comes with `fs-ci package`, no tag before it). `check.yml` runs with the blueprint check off.
- Four pages for the lists the module group 0.4.1 serves (the forms rows@1.0.0): effective members (`effective?group=`), the groups this group is nested in (`nestings?group=&side=child`), the nesting requests this group has to answer (`nesting-requests?group=&direction=incoming`) and the invitations of the group (`invitations?group=`), each as a view in the view menu with its words (en, de) and an empty state. Written with AI help (Claude Sonnet 5.5).
- The menu names commands the module group 0.4.1 serves: `nesting.request` replaces the locked `group.parent.set`, `group.search` replaces the locked `group.find`, `invitation.send` takes the chosen group as its source (the command needs the group record); the locked entry `group.child.create` is removed (a child group is made by `group.create` and nested by `nesting.request`) and the three unused words are dropped. Written with AI help (Claude Sonnet 5.5).
- The program points at the RELEASED modules: group 0.4.1 (was 0.3.5; the catalog of the tag is the same: the 27 commands and the seven forms of 0.3.5 are in 0.4.1) and person 0.9.1 (was 0.5.0; the forms read the contract person 0.0.4 to 0.1.0, which 0.9.1 serves as 0.0.5). The CI callers and the release caller are pinned to the tool commit 69cdaed4 (the `[ci] release` of the manifest); the generated packaging files carry the new manifest hash. The manifest change touches no form file. Written with AI help (Claude Sonnet 5.5).

## 0.0.7

### English
- Working version, only lightly tested, may change.
- Release signed with a purpose: the release workflow is pinned to `fs-tool-release` d2a5b2da, so `packages` 0.3.0 accepts the package. Pin only, no code change in this program. Checked: not run here beyond `fs-blueprint check`; the release itself is not yet run. Written with AI help (Claude Sonnet 5.5).

## 0.0.6

### English
- Working version, only lightly tested, may change.
- Requires `fs-starter >= 0.8.0` (was 0.0.19): the 0.8.0 starter can run a window against the real unpacked modules (`--only-modules DIR`). The module floors stay (`fs-module-group >= 0.3.5`, `fs-module-person >= 0.5.0`). Pin only, no code change in this program; `scaffold.toml` is in canonical form again (`fs-blueprint fmt`), generated files regenerated (`windows.yml` kept as on main).
- Checked with the real modules: the 0.8.0 starter `--only-modules` window opens and reads against the real `group` 0.4.0 and `person` (empty state, own data and runtime dir). Not proven: create, change, delete members; a COLD first start can show `host-notice-data-unreachable module=group cause=start` (the service is up a moment later; the second start works): a card for the starter.
- Written with AI help (Claude).

## 0.0.5

### English
- The manifest `[ci] release` now says e701f1c1 too (it still said 5e9f6cf3 while the workflows were already on e701f1c1). Checked against fs-kernel-forms v0.7.0 (e01cc996): the manager template and schema 4 are unchanged since v0.4.0, so `forms/groups.toml` needs no change. Generated files regenerated (new version). Content is the same as 0.0.4 (written with AI help, Claude Sonnet 5.5).

## 0.0.4

### English
- Release pin moved to fs-tool-release e701f1c1 (the catalog there knows module group 0.2.1 and person 0.5.0; the layout file is `[layout]` format 2, regenerated with that fs-blueprint). v0.0.3 was tagged but its release run failed ("module group is not in the catalog", old pin 5e9f6cf3); it is never reused. Content is the same as 0.0.3 (written with AI help, Claude Sonnet 5.5).

## 0.0.3

### English
- fs-groups holds no code any more; it is a data package. Removed: `crates/` (core, server, window, tests; 147 Rust files), `Cargo.*`, `.cargo/`, `clippy.toml`, empty placeholder folders. State before: commit `fe2fffe7911ff1ec55a11ff4546ce1945813b545` (in the Git history).
- Frontend `groups-manager` (`forms/groups.toml`): groups, the chosen group and its members; views members, former members, trash. On the module `group` 0.2.1 (`fs-module-group >= 0.2.1`) and `person` 0.5.0 (group 0.2.1 still requires person >= 0.5.0).
- Bound (stable): group create, change, delete, restore; member add, change role, remove, list.
- Locked, shown as "not finished yet", no command served: sub-group, move under a group, invitations, find groups, open person. They unlock when the module serves them stably.
- Module group 0.2.1 (reference names) is now the floor: `Membership.who` is a reference to a `Person`, the parameter `person` of `group.member.add` is a reference that sets `who`, role and state are choices with words from the module. The kind of a group stays free text in the module (open set). Nothing of this is spelled in this package; the frontend reads it from the module.
- Not available from this package any more: the command line, the local socket server, delegations. No data migration.
- Requires `fs-starter >= 0.0.19` (draws `split` and `toolbar`). CI and generated files at fs-tool-release `5e9f6cf3db59d2fa5b7935977055baf25d60c63b`.
- Written with AI help (Claude).

## 0.0.2

### English
- `fs-groups --version`/`-V` prints the version and exits without opening a window or a server (for the release smoke test).
- The `fs-groups` binary is the one program: the window (feature `gui`, on by default) lists, reads, creates, renames, sets the kind of and deletes groups over the Cap'n Proto socket; `fs-groups serve` runs the server.
- Package metadata (`authors`, `repository`) is declared in all crates, as the release flow requires.
- Earlier versions: see the Git tags.
