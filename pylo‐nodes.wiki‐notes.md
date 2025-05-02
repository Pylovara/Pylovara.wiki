# Pylo-Module

Das `Pylo-Module`-Verzeichnis enthält die Kernmodule für die `pylo`-Features des Pylovara-FileManager-Systems. Diese Module, gekennzeichnet durch die `.pylo-nodes`-Dateiendung, sind für fortgeschrittene Dateioperationen und Navigation zuständig. Sie bieten Funktionen wie das Fixieren von Pfaden, das Weiterleiten von Befehlen und das Loggen von Operationen.

## Überblick

Die `pylo`-Module sind darauf ausgelegt, Dateioperationen unabhängig von der Shell-Umgebung durchzuführen. Sie akzeptieren absolute oder relative Pfade, korrigieren Fehler wie ein trailing `/` und ermöglichen die Weitergabe von Dateien an andere Programme (z. B. `cat`, `nano`, `xdg-open`). Alle Operationen werden robust geloggt, um Fehler nachzuvollziehen.

**Wichtige Eigenschaften:**
- **Pfad-Fixierung**: Entfernt unnötige `/`-Zeichen aus Pfaden (z. B. `/usr/include/-` → `/usr/include`).
- **Flexibilität**: Funktioniert in jeder POSIX-kompatiblen Umgebung ohne Abhängigkeit von der Shell.
- **Logging**: Alle Operationen werden in `/Pylovara-FileManager-System/Pylo-Error` protokolliert.

## Dateien

### pylo.pylo-nodes
- **Pfad**: `/Pylovara-FileManager-System/Pylo-Module/pylo.pylo-nodes`
- **Funktion**: Universal-Fixer und Weiterleiter für `pylo`-Features.
- **Beschreibung**: Dieses Modul dient als Basis für `pylo`-Operationen. Es verarbeitet Pfade und leitet Dateien an andere Programme weiter. Beispiel:
  ```bash
  pylo /path/to/file.txt nano