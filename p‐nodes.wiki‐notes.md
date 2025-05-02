P-Module
Das P-Module-Verzeichnis enthält die Kernmodule für die Navigations- und Steuerungsfunktionen des Pylovara-FileManager-Systems. Diese Module, gekennzeichnet durch die .p-nodes-Dateiendung, sind Shell-Skripte mit Logik, die für die Verwaltung von Aliasen, Logs und CLI-Hilfe zuständig sind. Sie arbeiten eng mit dem P-Search-Verzeichnis (.p-notes) zusammen und bilden das Rückgrat der p-Features.
Überblick
Die p-Module sind darauf ausgelegt, die Navigation und Verwaltung von Dateien, Aliasen und Systemressourcen zu vereinfachen. Sie bieten Funktionen wie das Laden von Aliasen, das Bereinigen von Logs, das Protokollieren von Fehlern und das Bereitstellen dynamischer CLI-Hilfe. Alle Operationen sind robust, portabel und laufen in jeder POSIX-kompatiblen Shell-Umgebung (Linux, BSD, macOS, etc.) ohne zusätzliche Abhängigkeiten.
Wichtige Eigenschaften:

Modularität: Klare Trennung von Funktionen wie Alias-Management, Log-Bereinigung und Hilfeanzeige.
Portabilität: Funktioniert auf jeder POSIX-kompatiblen Shell ohne externe Abhängigkeiten.
Logging: Fehler und Aktionen werden in /Pylovara-FileManager-System/P-Error protokolliert.
Integration: Steuerung erfolgt über /Pylovara-FileManager-System/Pylovara-DirectoryManager für Pfade und Konfigurationen.

Dateien
HeaderMaker.p-nodes

Pfad: /Pylovara-FileManager-System/P-Module/HeaderMaker.p-nodes
Funktion: Generiert strukturierte Kopfzeilen für Verzeichnisbäume oder Modulübersichten.
Beschreibung: Dieses Skript erstellt farbige Header mit Informationen wie Verzeichnisgröße, aktuellem Pfad und der zuletzt bearbeiteten Datei. Es unterstützt die Option --show-header und kann einen Verzeichnisbaum ausgeben, wenn tree_output=true gesetzt ist. Die Farben ändern sich je nach Verzeichnisgröße (z. B. Gelb für <100 KB, Rot für <100 MB).
Nutzung:HeaderMaker.p-nodes

Zeigt einen formatierten Header mit Verzeichnisinformationen an.

Code-Auszug:show_header() {
  volume_raw=$(du -sh . | cut -f1)
  current_path=$(pwd)
  case $volume_raw in
    *K) size_num=${volume_raw%K}; size_num=$(echo "$size_num" | sed 's/,/./')
        if [ "$(echo "$size_num < 100" | bc)" -eq 1 ]; then color="$RANDOM_COLOR"; else color="$YELLOW"; fi ;;
    *M) size_num=${volume_raw%M}; size_num=$(echo "$size_num" | sed 's/,/./')
        if [ "$(echo "$size_num < 100" | bc)" -eq 1 ]; then color="$RED"; else color="$PINK"; fi ;;
    *G) color="$BLUE" ;;
    *) color="$WHITE" ;;
  esac
  echo -e "${color}╭──|Pylovara-FileManager-System | Rolling-Release |"
  echo -e "${color}| Volume: $volume_raw |Pfad: $current_path ${NC}"
}


Abhängigkeiten: 

Benötigt bc und find für die Größenberechnung und Verzeichnissuche.

Verweis: 

Siehe [p-module.wiki-notes](https://github.com/Pylovara/Pylovara-FileManager-System/wiki/_new?wiki%5Bname%5D=_Sidebar#p-module-wiki-notes).

aliaslist.p-nodes

Pfad: 
/Pylovara-FileManager-System/P-Module/aliaslist.p-nodes
Funktion: Listet alle verfügbaren Shell-Aliase auf.

Beschreibung: 

Zeigt eine sortierte Übersicht aller Aliase, die nicht mit _ oder __ beginnen, und dient zur Überprüfung der durch aliasloader.p-nodes geladenen Aliase (z. B. pdownloads, pmusik).
Nutzung:aliaslist.p-nodes

Gibt eine formatierte Liste der aktiven Aliase aus:

---------------------------
 Pylovara-Aliasübersicht
---------------------------
pdownloads
pmusik
pdev
...


Code-Auszug:compgen -a | grep -v '^_' | grep -v '^__' | sort


Verweis: 

Siehe [p-search.wiki-notes](https://github.com/Pylovara/Pylovara-FileManager-System/wiki/_new?wiki%5Bname%5D=_Sidebar#p-search-wiki-notes) für Details zu P-Search.

aliasloader.p-nodes

Pfad: 

/Pylovara-FileManager-System/P-Search/aliasloader.p-nodes

Funktion: 

Lädt p*.p-notes-Skripte als Shell-Aliase.
Beschreibung: Durchsucht das P-Search-Verzeichnis nach ausführbaren p*.p-notes-Dateien und definiert sie als Aliase (z. B. pdownloads, pmusik). Nicht-ausführbare Dateien werden protokolliert.
Nutzung:aliasloader.p-nodes

Lädt Aliase wie pdownloads für den Zugriff auf das pdownloads-Modul.
Code-Auszug:find "$SEARCH_DIR" -type f -name 'p*.p-notes' | while read -r f; do
  name="$(basename "$f" .sh | sed 's/^p//;s/.sh$//')"
  if [[ -x "$f" ]]; then
    alias "$name"="$f"
  else
    echo "[ WARNUNG ] Datei nicht ausführbar: $f" >&2
  fi
done


Verweis: 

Siehe [p-search.wiki-notes](https://github.com/Pylovara/Pylovara-FileManager-System/wiki/_new?wiki%5Bname%5D=_Sidebar#p-search-wiki-notes).

clean_logs.p-nodes

Pfad: 

/Pylovara-FileManager-System/P-Module/clean_logs.p-nodes

Funktion: 

Automatische Bereinigung von Log-Dateien.
Beschreibung: Löscht Log-Dateien in /Pylovara-FileManager-System/P-Error, die älter als 7 Tage sind. Das Skript ist robust und gibt farbige Statusmeldungen aus (Grün für Erfolg, Rot für Fehler).
Nutzung:clean_logs.p-nodes

Ausgabe:[ OK ] 3 Log(s) älter als 7 Tage gelöscht.


Code-Auszug:logs_to_delete=$(find "$log_dir" -type f -name "errorlog_*.log" -mtime +"$max_age_days" | wc -l)
if [ "$logs_to_delete" -gt 0 ]; then
  find "$log_dir" -type f -name "errorlog_*.log" -mtime +"$max_age_days" -delete
  status 0 "$logs_to_delete Log(s) älter als $max_age_days Tage gelöscht."
else
  status 0 "Keine alten Logs gefunden. Alles sauber."
fi


Verweis: 

Siehe [p-module.wiki-notes](https://github.com/Pylovara/Pylovara-FileManager-System/wiki/_new?wiki%5Bname%5D=_Sidebar#p-module-wiki-notes).

errorlog.p-nodes

Pfad: 

/Pylovara-FileManager-System/P-Module/errorlog.p-nodes

Funktion: Einfacher Fehler-Logger.

Beschreibung: 

Protokolliert Fehler in /Pylovara-FileManager-System/P-Error mit Zeitstempel, Fehlerbeschreibung und betroffenem Skript. Jeder Eintrag wird in einer neuen Datei errorlog_<timestamp>.log gespeichert.
Nutzung:errorlog.p-nodes "Datei nicht gefunden" "script.sh"

Ausgabe:[ FEHLER ] Datei nicht gefunden → Log: /Pylovara-FileManager-System/P-Error/errorlog_2025-05-03_1234.log


Code-Auszug:{
  echo "--------------------------------------"
  echo "Fehlerzeit: $(date)"
  echo "Fehlerbeschreibung: $error_message"
  echo "Betroffenes Skript: $affected_script"
  echo "--------------------------------------"
} >> "$logfile"


Verweis: Siehe [p-module.wiki-notes](https://github.com/Pylovara/Pylovara-FileManager-System/wiki/_new?wiki%5Bname%5D=_Sidebar#p-module-wiki-notes).

IN WORK : log_size_guard.p-nodes

Pfad: 

/Pylovara-FileManager-System/P-Module/log_size_guard.p-nodes

Funktion: 

Löscht Log-Dateien, die größer als 1,2 MB sind.
Beschreibung: Überwacht Log-Dateien in /Pylovara-FileManager-System/P-Error und löscht sie, wenn sie die Größengrenze von 1,2 MB überschreiten. Der Puffer kann bei Bedarf angepasst werden.

Nutzung: log_size_guard.p-nodes

Ausgabe:[ OK ] Großes Log gelöscht: errorlog_2025-05-03_1234.log


Code-Auszug:for logfile in "$log_dir"/*.log; do
  [ -e "$logfile" ] || break
  filesize_kb=$(du -k "$logfile" | cut -f1)
  if [ "$filesize_kb" -gt "$size_limit_kb" ]; then
    rm -f "$logfile"
    ((deleted_logs++))
    echo "[ OK ] Großes Log gelöscht: $(basename "$logfile")"
  fi
done


Hinweis: 

Bei Problemen mit großen Logs den size_limit_kb-Wert in der Konfiguration erhöhen.

Verweis: 

Siehe [p-module.wiki-notes](https://github.com/Pylovara/Pylovara-FileManager-System/wiki/_new?wiki%5Bname%5D=_Sidebar#p-module-wiki-notes).

pylovaracontrol.p-nodes

Pfad: 

/Pylovara-FileManager-System/P-Module/pylovaracontrol.p-nodes
Funktion: Zentrale Steuerung für Alias-Management.

Beschreibung: 

Führt aliasreset, aliasloader und aliaslist nacheinander aus, um Aliase zurückzusetzen, neu zu laden und anzuzeigen. Es dient als „One-Click“-Lösung für die Verwaltung der Pylovara-Umgebung.
Nutzung:pylovaracontrol.p-nodes

Ausgabe:

============================
 Pylovara Alias-Tool
============================
[1] Entferne alte Aliase:
...
[2] Lade neue Aliase:
...
[3] Aktive Aliase:
...
[✓] Pylovara-Werkzeuge abgeschlossen.


Code-Auszug:echo "[1] Entferne alte Aliase:"
bash "$modul_dir/aliasreset.p-nodes"
echo "[2] Lade neue Aliase:"
bash "$modul_dir/aliasloader.p-nodes"
echo "[3] Aktive Aliase:"
bash "$modul_dir/aliaslist.p-nodes"


Hinweis: 

Der Pfad zu aliasreset.p-nodes muss korrekt sein (im Skript als modul_dir definiert).

Verweis: Siehe [p-module.wiki-notes](https://github.com/Pylovara/Pylovara-FileManager-System/wiki/_new?wiki%5Bname%5D=_Sidebar#p-module-wiki-notes).

update_ls-scripts.p-nodes

Pfad: 

/Pylovara-FileManager-System/P-Module/update_ls-scripts.p-nodes
Funktion: Aktualisiert ls*.sh-Skripte mit Header-Logik.

Beschreibung: 

Fügt ls*.sh-Skripten im P-Module/Search-Verzeichnis die Logik von HeaderMaker.p-nodes hinzu, überspringt bereits aktualisierte Skripte und protokolliert Fehler in /Pylovara-FileManager-System/P-Error.
Nutzung:update_ls-scripts.p-nodes

Ausgabe:→ aktualisiert: ls_example.sh
→ übersprungen (bereits aktualisiert): ls_other.sh


Code-Auszug:for script in "Pylovara-FileManagerp/P-Module"/Search/ls*.sh; do
  if grep -q "show_header" "$script"; then
    echo "→ übersprungen (bereits aktualisiert): $(basename "$script")"
    continue
  fi
  temp=$(mktemp)
  {
    echo "#!/bin/bash"
    echo "source \"$header_path\""
    echo "cd \"$(dirname "$script")\" || { echo 'Fehler: Pfad ungültig'; exit 1; }"
    echo "show_header"
  } > "$temp"


Verweis: 

Siehe [p-module.wiki-notes](https://github.com/Pylovara/Pylovara-FileManager-System/wiki/_new?wiki%5Bname%5D=_Sidebar#p-module-wiki-notes).

show-help.p-nodes

Pfad: 

/Pylovara-FileManager-System/P-Module/show-help.p-nodes
Funktion: Dynamische CLI-Hilfe für p-Module.

Beschreibung: 

Parst die [main]-Sektion aus /Pylovara-FileManager-System/Pylovara-DirectoryManager/cli-hilfsausgabe.pv.conf und zeigt Hilfeinformationen, Module, Pfade, Systemstatus oder setzt die Umgebung zurück. Unterstützt folgende Optionen:
--help: Zeigt Hilfe für alle p-Module.
--modules: Listet alle .p-nodes, .pylo-nodes, .nano-nodes.
--dir: Zeigt Pfadzuweisungen aus pv-dir.
--info: Zeigt Systemstatus und Laufzeitumgebung.
--reset: Setzt Aliase und Umgebungen zurück.
--tutorial: Zeigt Beispiele für die Nutzung.


Nutzung:show-help.p-nodes --help

Ausgabe:Pylovara Hilfe:
[main] --help: Übersicht & Hilfe für alle Module anzeigen
[main] --modules: Alle aktiven Module und .p/.pylo/.nano-Nodes anzeigen
...


Code-Auszug:case "$1" in
  --help)
    echo "Pylovara Hilfe:"
    parse_ini main --help
    parse_ini main --modules
    ...
  --tutorial)
    echo "Pylovara Tutorial:"
    echo "Beispiel 1: Navigiere zu Downloads"
    echo "  p pdownloads"
    echo "Beispiel 2: Öffne Musikdatei"
    echo "  pylo Musik/song.mp3 vlc"
    ;;


Verweis: 

Siehe [p-module.wiki-notes](https://github.com/Pylovara/Pylovara-FileManager-System/wiki/_new?wiki%5Bname%5D=_Sidebar#p-module-wiki-notes).

p-module.wiki-notes

Pfad: 

/Pylovara-FileManager-System/P-Module/p-module.wiki-notes
Funktion: Dokumentation und Entwurf der p-Module.

Beschreibung: 

Enthält eine Übersicht der Struktur und Funktionen des P-Module-Verzeichnisses sowie Details zu den .p-nodes. 