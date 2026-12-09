# Changelog

## 0.0.3

### English
- fs-groups holds no code any more; it is a data package. Removed: `crates/` (core, server, window, tests; 147 Rust files), `Cargo.*`, `.cargo/`, `clippy.toml`, empty placeholder folders. State before: commit `fe2fffe7911ff1ec55a11ff4546ce1945813b545` (in the Git history).
- Frontend `groups-manager` (`forms/groups.toml`): groups, the chosen group and its members; views members, former members, trash. On the module `group` 0.2.0 (`fs-module-group >= 0.2.0`) and `person` 0.5.0.
- Bound (stable): group create, change, delete, restore; member add, change role, remove, list.
- Locked, shown as "not finished yet", no command served: sub-group, move under a group, invitations, find groups, open person. They unlock when the module serves them stably.
- Will change soon (module group / person): the member is a reference to a person (`who`, then the parameter `person` of `group.member.add` becomes a reference type); role, kind and state become choices. They are kept as parameters that are easy to change.
- Not available from this package any more: the command line, the local socket server, delegations. No data migration.
- Requires `fs-starter >= 0.0.19` (draws `split` and `toolbar`). CI and generated files at fs-tool-release `5e9f6cf3db59d2fa5b7935977055baf25d60c63b`.
- Written with AI help (Claude).

### Deutsch
- fs-groups enthält keinen Code mehr; es ist ein Daten-Paket. Entfernt: `crates/` (Kern, Server, Fenster, Tests; 147 Rust-Dateien), `Cargo.*`, `.cargo/`, `clippy.toml`, leere Platzhalter-Ordner. Stand davor: commit `fe2fffe7911ff1ec55a11ff4546ce1945813b545` (in der Git-Historie).
- Frontend `groups-manager` (`forms/groups.toml`): Gruppen, die gewählte Gruppe und ihre Mitglieder; Ansichten Mitglieder, Ehemalige, Papierkorb. Auf dem module `group` 0.2.0 und `person` 0.5.0.
- Angebunden (stabil): Gruppe anlegen, ändern, löschen, wiederherstellen; Mitglied hinzufügen, Rolle ändern, entfernen, auflisten.
- Gesperrt, als „noch nicht fertig“ gezeigt, kein Befehl bedient: Untergruppe, unter Gruppe einhängen, Einladungen, Gruppen suchen, Person öffnen. Sie werden frei, wenn das module sie stabil bedient.
- Ändert sich bald (module group / person): das Mitglied wird ein Verweis auf eine Person (`who`, dann wird der Parameter `person` von `group.member.add` ein Verweis-Typ); Rolle, Art und Zustand werden Auswahlfelder. Sie bleiben als leicht änderbare Parameter.
- Aus diesem Paket nicht mehr verfügbar: die Kommandozeile, der lokale Socket-Server, Delegationen. Keine Datenübernahme.
- Verlangt `fs-starter >= 0.0.19` (zeichnet `split` und `toolbar`). CI und erzeugte Dateien auf fs-tool-release `5e9f6cf3db59d2fa5b7935977055baf25d60c63b`.
- Mit KI-Hilfe geschrieben (Claude).

## 0.0.2

### English
- `fs-groups --version`/`-V` prints the version and exits without opening a window or a server (for the release smoke test).
- The `fs-groups` binary is the one program: the window (feature `gui`, on by default) lists, reads, creates, renames, sets the kind of and deletes groups over the Cap'n Proto socket; `fs-groups serve` runs the server.
- Package metadata (`authors`, `repository`) is declared in all crates, as the release flow requires.
- Earlier versions: see the Git tags.

### Deutsch
- `fs-groups --version`/`-V` gibt die Version aus und endet, ohne ein Fenster oder einen Server zu öffnen (für den Release-Smoke-Test).
- Die Binärdatei `fs-groups` ist das eine Programm: Das Fenster (Feature `gui`, standardmäßig an) listet, liest, legt an, benennt um, setzt die Art und löscht Gruppen über den Cap'n-Proto-Socket; `fs-groups serve` startet den Server.
- Paket-Metadaten (`authors`, `repository`) sind in allen Crates angegeben, wie der Release-Ablauf es verlangt.
- Frühere Versionen: siehe Git-Tags.
