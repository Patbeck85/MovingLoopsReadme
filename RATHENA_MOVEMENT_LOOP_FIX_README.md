# rAthena Movement Loop Fix - Komplette Anleitung

## 📋 Inhaltsverzeichnis
- [Problembeschreibung](#problembeschreibung)
- [Symptome](#symptome)
- [Hauptfix #9098 (Empfohlen)](#hauptfix-9098-empfohlen)
- [Zusätzliche Fixes](#zusätzliche-fixes)
- [Konfigurationsanpassungen](#konfigurationsanpassungen)
- [Installation & Kompilierung](#installation--kompilierung)
- [Alternativer Workaround](#alternativer-workaround-ohne-kompilierung)
- [Troubleshooting](#troubleshooting)
- [Changelog der Fixes](#changelog-der-fixes)

---

## Problembeschreibung

**Problem:** Charaktere und Mobs geraten in Endlosschleifen beim Versuch, sich zu bewegen und anzugreifen. Der Charakter läuft zum Ziel, erreicht die Angriffsreichweite, beginnt aber sofort wieder mit der Bewegung, anstatt anzugreifen.

**Betroffene Versionen:** rAthena vor Februar 2025

**Ursache:**
- Pathfinding-Algorithmus berechnet den Pfad während der Bewegung neu
- Zell-Überlappungen zwischen Einheiten
- Fehlende Verzögerung zwischen Bewegungsende und Angriffsbeginn
- `OFFICIAL_WALKPATH` Konfigurationsprobleme

---

## Symptome

✅ **Typische Anzeichen:**
- Charakter läuft zum Mob, springt aber hin und her
- Keine Angriffsanimation wird ausgeführt
- Charakter bewegt sich zwischen 2-3 Zellen in einer Schleife
- Mobs verfolgen Spieler, aber greifen nicht an
- Items können nicht aufgehoben werden (Infinity Loop)

---

## Hauptfix #9098 (Empfohlen)

### 🔥 Endless Loop Emergency Quick Fix
**Datum:** 25. Februar 2025  
**GitHub Issue:** #9098  
**Priorität:** KRITISCH

### Was dieser Fix löst:
- Endlosschleifen beim Angreifen von Mobs während der Bewegung
- Verhindert sofortige Neuberechnung des Pfades
- Erzwingt mindestens eine Zellbewegung vor dem Angriff

### Code-Änderung:

**Datei:** `src/map/unit.cpp`

**Suche nach (ca. Zeile 2850):**
```cpp
if (tbl != nullptr && tbl->m == bl.m && check_distance_bl(&bl, tbl, ud->chaserange)) {
    if (unit_walktobl_sub(&bl, tbl))
        return 0;
}
```

**Ersetze durch:**
```cpp
if (tbl != nullptr && tbl->m == bl.m && ud->walkpath.path_pos > 0 && 
    check_distance_bl(&bl, tbl, ud->chaserange)) {
    if (unit_walktobl_sub(&bl, tbl))
        return 0;
}
```

### Erklärung:
Die Bedingung `ud->walkpath.path_pos > 0` stellt sicher, dass die Einheit mindestens eine Zelle gelaufen ist, bevor sie versucht, erneut zum Ziel zu laufen. Dies verhindert die Endlosschleife beim Erreichen der Angriffsreichweite.

---

## Zusätzliche Fixes

### Fix #9095 - OFFICIAL_WALKPATH Endless Loop
**Datum:** 22. Februar 2025

**Problem:** Endlosschleifen wenn `OFFICIAL_WALKPATH` deaktiviert ist

**Dateien:**
- `src/config/core.hpp`
- `src/map/path.cpp`

**Lösung:**
Stelle sicher, dass `OFFICIAL_WALKPATH` korrekt konfiguriert ist:

**In `src/config/core.hpp`:**
```cpp
/**
 * Official walk path (recommended)
 * Enables official pathfinding behavior
 */
#define OFFICIAL_WALKPATH
```

**Hinweis:** Verbesserte Dokumentation, was das Deaktivieren von OFFICIAL_WALKPATH bedeutet.

---

### Fix #9262 - Position Synchronization
**Datum:** 26. April 2025

**Problem:** Client wird nicht korrekt benachrichtigt, wenn Pfadende erreicht wurde

**Verbesserungen:**
- Client erhält korrekte Benachrichtigung beim Erreichen des Ziels
- "Ende des Gehpfads"-Event wird auch ausgelöst, wenn durch Schaden erreicht
- Bessere Synchronisation zwischen Server und Client

**Dateien:**
- `src/map/unit.cpp`
- `src/map/clif.cpp`

---

### Fix #9259 - Legacy Walk Delay Behavior
**Datum:** 26. April 2025

**Problem:** Falsche Verzögerung bei Skills wie Firewall, Sanctuary

**Dateien:**
- `src/map/unit.hpp`
- `src/map/unit.cpp`

**Verbesserung:** Wiederherstellung des korrekten Legacy-Verzögerungsverhaltens

---

## Konfigurationsanpassungen

### 1. Client-Konfiguration
**Datei:** `conf/battle/client.conf`

```conf
// Maximum walk path length
// Default: 14
// Recommended: 17
max_walk_path: 17

// Official walk path behavior
// Default: yes
// Recommended: yes
official_walkpath: yes
```

### 2. Monster-Konfiguration
**Datei:** `conf/battle/monster.conf`

```conf
// Mob chase refresh rate (in cells)
// Default: 3
// Recommended: 5 (höher = weniger Neuberechnungen)
mob_chase_refresh: 5

// Mob update interval (in milliseconds)
// Default: 100
// Recommended: 200 (weniger CPU-Last)
mob_update_interval: 200
```

### 3. Battle-Konfiguration
**Datei:** `conf/battle/battle.conf`

```conf
// Pathfinding algorithm
// 0 = Default
// 1 = Alternative (oft besser bei Loops)
pathfinding_algorithm: 1

// Maximum path search length
// Default: 100
// Recommended: 100-150
path_search_max: 100

// Official cell stack limit
// Default: 1
// Recommended: 1
official_cell_stack_limit: 1
```

### 4. Core-Konfiguration
**Datei:** `src/config/core.hpp`

```cpp
// WICHTIG: Aktiviere OFFICIAL_WALKPATH
#define OFFICIAL_WALKPATH

// Optional: MAX_WALKPATH anpassen
// Default ist 14, kann bis 32 erhöht werden
#define MAX_WALKPATH 17
```

---

## Installation & Kompilierung

### Schritt 1: Repository aktualisieren
```bash
cd /pfad/zu/rathena
git pull origin master
```

### Schritt 2: Code-Änderungen anwenden
Falls du nicht die neueste Version hast, wende die Fixes manuell an (siehe oben).

### Schritt 3: Konfigurationsdateien anpassen
Bearbeite die `.conf` Dateien wie oben beschrieben.

### Schritt 4: Source kompilieren
```bash
# Cleanup
make clean

# Konfigurieren (falls noch nicht geschehen)
./configure

# Kompilieren
make server

# Oder nur Map-Server neu kompilieren:
cd src/map
make clean
make
cd ../..
```

### Schritt 5: Server neustarten
```bash
# Alle Server stoppen
./athena-start stop

# Server neu starten
./athena-start start

# Oder alles auf einmal:
./athena-start restart
```

### Schritt 6: Testen
1. Logge dich ein
2. Greife einen Mob an
3. Beobachte die Bewegung
4. ✅ Charakter sollte: Laufen → Stoppen → Angreifen
5. ❌ NICHT: Hin und her springen

---

## Alternativer Workaround (ohne Kompilierung)

Falls du nicht kompilieren kannst oder möchtest:

### Quick Fix via Konfiguration

**1. `conf/battle/monster.conf` ändern:**
```conf
mob_chase_refresh: 7
mob_update_interval: 300
```

**2. `conf/battle/battle.conf` ändern:**
```conf
pathfinding_algorithm: 1
official_cell_stack_limit: 1
```

**3. Server neustarten:**
```bash
./athena-start restart
```

### ⚠️ Einschränkungen:
- Behebt nicht die Ursache, nur die Symptome
- Mobs reagieren langsamer
- Kann zu verzögerter Verfolgung führen
- Nicht so effektiv wie der Code-Fix

---

## Troubleshooting

### Problem: Fix funktioniert nicht
**Lösung:**
1. Stelle sicher, dass alle Dateien korrekt kompiliert wurden
2. Prüfe mit `./map-server --version` die Build-Zeit
3. Lösche alte `.o` Dateien: `make clean`
4. Kompiliere komplett neu

### Problem: Charakter springt immer noch
**Lösung:**
1. Prüfe `OFFICIAL_WALKPATH` in `core.hpp`
2. Erhöhe `max_walk_path` auf 17 oder höher
3. Setze `mob_chase_refresh` auf 5-7
4. Stelle sicher, dass Map-Cache aktuell ist

### Problem: Map-Cache Fehler
**Lösung:**
```bash
cd tools
./mapcache
cd ..
./athena-start restart
```

### Problem: Kompilierungsfehler
**Lösung:**
```bash
# Dependencies installieren (Debian/Ubuntu)
sudo apt-get update
sudo apt-get install -y git make gcc g++ libmysqlclient-dev zlib1g-dev libpcre3-dev

# Cleanup und neu versuchen
make clean
./configure
make server
```

### Problem: Mobs greifen gar nicht mehr an
**Lösung:**
- `mob_update_interval` ist zu hoch (max. 300)
- `mob_chase_refresh` zurück auf 3-5 setzen
- AI-Files überprüfen (`db/mob_avail.txt`)

---

## Changelog der Fixes

### Februar 2025
- **#9098** - Endless Loop Emergency Quick Fix (25.02.2025)
  - Kritischer Fix für Movement Loops beim Angriff
  - Fügt `ud->walkpath.path_pos > 0` Bedingung hinzu
  
- **#9095** - OFFICIAL_WALKPATH Loop Fix (22.02.2025)
  - Behebt Loops wenn OFFICIAL_WALKPATH deaktiviert
  - Verbesserte Dokumentation

### April 2025
- **#9262** - Position Synchronization Fix (26.04.2025)
  - Verbesserte Client-Server Synchronisation
  - Pfadende-Events werden korrekt ausgelöst

- **#9259** - Legacy Walk Delay Fix (26.04.2025)
  - Korrektes Verzögerungsverhalten für bestimmte Skills

---

## Bekannte Limitierungen

### MAX_WALKPATH Grenze
- Client zeigt Pfade über 14 Zellen nicht an
- Führt zu Position-Desynchronisation
- Empfehlung: `max_walk_path: 17` als guter Kompromiss

### Cell Stack Limit
- Nur 1 Einheit pro Zelle (Official)
- Kann zu Problemen bei engen Bereichen führen
- Nicht ändern ohne Grund

### Zell-Überlappungen
- Können bei Custom Maps auftreten
- Überprüfe GAT-Files mit Map-Tools
- Regeneriere Map-Cache bei Problemen

---

## Zusätzliche Ressourcen

### Offizielle Links
- **rAthena GitHub:** https://github.com/rathena/rathena
- **Issue Tracker:** https://github.com/rathena/rathena/issues
- **Documentation:** https://rathena.org/board/
- **Discord:** https://discord.gg/rathena

### Verwandte Issues
- #9098 - Endless Loop Emergency Fix
- #9095 - OFFICIAL_WALKPATH Loop
- #9092 - Original Loop Report
- #9262 - Position Sync
- #9259 - Walk Delay

### Tools
- **Map Cache Generator:** `tools/mapcache`
- **GRF Editor:** GRF Editor (für Map-Analyse)
- **Pathfinding Visualizer:** Custom Scripts im Forum

---

## Credits

**Fixes entwickelt von:** rAthena Development Team  
**Dokumentation:** Community Contributions  
**Testing:** rAthena Beta Testers

**Letzte Aktualisierung:** Februar 2026  
**Version:** 1.0

---

## Support

Bei weiteren Problemen:

1. **GitHub Issues:** https://github.com/rathena/rathena/issues
2. **Discord:** Stelle Fragen im #support Channel
3. **Forum:** https://rathena.org/board/forum/3-support/

**⚠️ Wichtig:** Gib immer deine rAthena Version, Client Version und einen detaillierten Fehlerbericht an!

---

## Lizenz

Diese Fixes sind Teil von rAthena und unterliegen der GNU General Public License v3.0

---

**Ende der Dokumentation**
