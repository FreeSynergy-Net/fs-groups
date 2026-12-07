# Changelog

## Unreleased

### English
- Removed the crates `fs-groups-testdata` and `fs-groups-people`: no crate used them. The contract, the fake provider and the conformance rules live in `fs-interfaces` (`fs-group-directory`). Not there: the three AI rule files (`conformance/rules_ai*.rs`, 556 lines); they stay readable at commit 4b9a949 for the guard module. No program behaviour changes.

### Deutsch
- Die crates `fs-groups-testdata` und `fs-groups-people` sind entfernt: kein crate nutzte sie. Vertrag, Fake-Anbieter und Konformitätsregeln liegen in `fs-interfaces` (`fs-group-directory`). Dort nicht enthalten: die drei Dateien mit KI-Regeln (`conformance/rules_ai*.rs`, 556 Zeilen); sie bleiben am commit 4b9a949 lesbar, für das guard-module. Das Verhalten des Programms ändert sich nicht.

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
