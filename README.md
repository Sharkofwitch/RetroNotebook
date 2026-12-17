<picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/hero-v2-dark.svg"><img src="assets/readme/hero-v2-light.svg" width="100%" alt="RetroNotebook — retro-inspiriertes Desktop-Notebook mit CRT-Look"></picture>

<p align="center"><sub>v1.4.0 · [CHANGELOG.md](CHANGELOG.md) · [Beispiel-Notebooks](notebooks/) · [Packaging](README_PACKAGING.md) · [MIT-Lizenz](LICENSE)</sub></p>

Ein modernes, retro-inspiriertes Desktop-Notebook für Code, Mathematik,
Logik und Minigames — mit CRT-Look, Scanlines und Glow.

> **Aktuelle Version: v1.4.0** · Änderungen in [CHANGELOG.md](CHANGELOG.md)

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/divider-v2-dark.svg"><img src="assets/readme/divider-v2-light.svg" width="100%" alt="Divider"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/section-01-features-v2-dark.svg"><img src="assets/readme/section-01-features-v2-light.svg" width="100%" alt="01 · Features"></picture>

**Notebook & Sprache**

- Zellen für Code (eigener Interpreter), Markdown und Tests, per Drag & Drop sortierbar
- Eigener Interpreter für mathematische Ausdrücke, Variablen, Listen, Strings,
  Funktionen, Bedingungen und Schleifen
- Grafikbefehle (Punkte, Linien, Kreise, z. B. zum Plotten von Daten)
- Fehlerabfang und Endlosschleifen-Schutz (max. 1000 WHILE-Durchläufe)
- Notebooks speichern und laden (JSON, in `~/retro-notebook-notebooks/`)
- Soundeffekte beim Ausführen und Starten, animierte Retro-Startseite und -Menüs

**Tests & Debugger**

- Test-Zellen mit Assertion-Befehlen (`ASSERT`, `ASSERT_EQ`, `ASSERT_APPROX`)
  und farbcodiertem Ergebnis
- Test-Runner-Panel: alle Test-Zellen auf einmal ausführen, mit
  Gesamt-/Bestanden-/Fehlgeschlagen-Übersicht
- Interaktiver Debugger: Schritt-für-Schritt-Ausführung, Breakpoints,
  Variable Inspector

**Versionsverlauf**

- Automatische Snapshots bei jedem Speichern (max. 20 pro Notebook)
- History-Dialog mit Diff-Vorschau und Ein-Klick-Wiederherstellung (reversibel)

**Minigames**

- **CodeGrid** — Logikpuzzle mit mehreren Spielmodi, Daily Challenge, XP,
  Highscore, Achievements und Seed-System
- **Bit Factory** — Survival Builder
- Fortschrittssystem mit XP, Highscore, Achievements und Daily Challenge

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/divider-v2-dark.svg"><img src="assets/readme/divider-v2-light.svg" width="100%" alt="Divider"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/section-02-installation-und-start-v2-dark.svg"><img src="assets/readme/section-02-installation-und-start-v2-light.svg" width="100%" alt="02 · Installation & Start"></picture>

Voraussetzung: Python 3.10+.

```bash
git clone https://github.com/Sharkofwitch/RetroNotebook.git
cd RetroNotebook
pip install -r requirements.txt
python run.py
```

Beispiel-Notebooks liegen im Ordner [`notebooks/`](notebooks/).

### Als macOS-App (Bundle)

Die App ist für PyInstaller, py2app oder Briefcase vorbereitet; alle
Ressourcen werden über `resource_path` geladen (funktioniert im Bundle und
im Dev-Modus). Im Repo liegen dafür `RetroNotebook.spec`, `build_py2app.sh`
und [README_PACKAGING.md](README_PACKAGING.md).

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/stack-v2-dark.svg"><img src="assets/readme/stack-v2-light.svg" width="100%" alt="Tech stack"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/divider-v2-dark.svg"><img src="assets/readme/divider-v2-light.svg" width="100%" alt="Divider"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/section-03-sprache-und-beispiele-v2-dark.svg"><img src="assets/readme/section-03-sprache-und-beispiele-v2-light.svg" width="100%" alt="03 · Sprache & Beispiele"></picture>

Variablen und Listen:

```
LET x = 5
LET arr = [10, 20, 30]
LET arr[1] = 42
PRINT arr[1]
```

Schleifen und Bedingungen:

```
LET i = 0
WHILE i < 5 DO
    PRINT i
    LET i = i + 1
ENDWHILE
IF x > 3 THEN
    PRINT "x ist groß"
ELSE
    PRINT "x ist klein"
ENDIF
```

Grafikbefehle (alle in einem Block werden gemeinsam angezeigt):

```
LET arr = [20, 34, 29, 40, 32]
LET i = 0
WHILE i < len(arr) - 1 DO
    LET x1 = i * 20
    LET y1 = arr[i]
    LET x2 = (i + 1) * 20
    LET y2 = arr[i + 1]
    LINE x1, y1, x2, y2
    LET i = i + 1
ENDWHILE
```

Eingebaute Funktionen: `len`, `str`, `int`, `float`, `list`, `ord`, `chr`,
`sqrt`, `sin`, `cos`, `tan`, `log`, `exp`.

Minigames sind im Hauptmenü auswählbar; der Fortschritt wird gespeichert.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/divider-v2-dark.svg"><img src="assets/readme/divider-v2-light.svg" width="100%" alt="Divider"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/section-04-tests-und-debugger-v2-dark.svg"><img src="assets/readme/section-04-tests-und-debugger-v2-light.svg" width="100%" alt="04 · Tests & Debugger"></picture>

**Test-Zellen & Assertions**

Wähle den Zellentyp **Test**, um Assertions in eine Zelle zu schreiben:

```
# Variablen setzen, dann testen
LET x = 2 + 2
ASSERT x > 0
ASSERT_EQ x, 4
ASSERT_APPROX 3.14159, pi, 0.001
```

| Befehl | Beschreibung |
| --- | --- |
| `ASSERT expr` | Besteht, wenn `expr` truthy ist |
| `ASSERT_EQ a, b` | Besteht, wenn `a == b` |
| `ASSERT_APPROX a, b [, tol]` | Besteht, wenn `\|a - b\| ≤ tol` (Standard: `1e-6`) |

- **Run Tests** in einer Test-Zelle testet nur diese Zelle; **▶ Run Tests**
  in der Hauptleiste führt alle Test-Zellen auf einmal aus.
- Das Test-Runner-Panel zeigt die Gesamt-/Bestanden-/Fehlgeschlagen-Übersicht
  sowie Details pro Zelle; Doppelklick auf ein Ergebnis springt zur Zelle.
- Optional lassen sich Testergebnisse als JSON-Bericht speichern; sie werden
  **nicht** automatisch im Notebook gespeichert.
- Test-Zellen laufen in einer eigenen, isolierten Interpreter-Instanz.

**Interaktiver Debugger**

**Debug** in einer Code-Zelle öffnet den Schritt-für-Schritt-Debugger:

- Zeilenweise Ausführung mit Variable Inspector nach jedem Schritt
- Breakpoints per Klick auf eine Zeile setzen/entfernen
- „Continue" führt bis zum nächsten Breakpoint aus
- Session jederzeit neu starten

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/divider-v2-dark.svg"><img src="assets/readme/divider-v2-light.svg" width="100%" alt="Divider"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/section-05-versionsverlauf-und-wiederherstellung-v2-dark.svg"><img src="assets/readme/section-05-versionsverlauf-und-wiederherstellung-v2-light.svg" width="100%" alt="05 · Versionsverlauf & Wiederherstellung"></picture>

**🕑 History** in der Werkzeugleiste öffnet den Versionsverlauf des
aktuellen Notebooks:

- Jeder manuelle Speichervorgang erstellt automatisch einen Snapshot.
- Der Dialog zeigt alle Snapshots (neueste zuerst) mit Zeitstempel, Grund
  und Zellanzahl; die Vorschau zeigt den Inhalt jeder Zelle farbkodiert
  nach Typ, die Diff-Leiste die Änderungen zum aktuellen Stand.
- **Wiederherstellen** erstellt zunächst einen „Pre-restore"-Snapshot,
  sodass jede Wiederherstellung umkehrbar ist.
- Snapshots liegen lokal in `~/retro-notebook-notebooks/.history/` und
  überleben Neustarts; maximal 20 pro Notebook (älteste werden gelöscht).

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/divider-v2-dark.svg"><img src="assets/readme/divider-v2-light.svg" width="100%" alt="Divider"></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/section-06-hinweise-ideen-und-lizenz-v2-dark.svg"><img src="assets/readme/section-06-hinweise-ideen-und-lizenz-v2-light.svg" width="100%" alt="06 · Hinweise, Ideen & Lizenz"></picture>

- Alle Grafikbefehle in einer Codezelle werden als ein Bild angezeigt.
- WHILE/ENDWHILE, FOR/NEXT und IF/ELSE/ENDIF unterstützen Blöcke.
- Fehler in Schleifen oder Grafikbefehlen brechen die Ausführung ab.
- Ressourcen werden immer über `resource_path` geladen (auch im App-Bundle).

**Ideen / To-do**

- Export als HTML/PDF
- Undo/Redo für einzelne Zell-Edits
- Farbschema-Auswahl (verschiedene Retro-Themes)
- Weitere Minigames und Easter Eggs
- Bessere macOS-Integration (Dock-Icon, Info.plist, App-Icon)

**Lizenz**

MIT — siehe [LICENSE](LICENSE).
© 2025–2026 Jakob Szarkowicz & Contributors.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/footer-v2-dark.svg"><img src="assets/readme/footer-v2-light.svg" width="100%" alt="RETRONOTEBOOK · v1.4.0 · MIT"></picture>
