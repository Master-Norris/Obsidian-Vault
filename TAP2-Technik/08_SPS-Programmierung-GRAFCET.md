---
tags: [TAP2, SPS, GRAFCET, SFC, IEC-61131-3, ST, FUP, Schrittkette, Systementwurf, FuSy]
stand: 2026-11-30
---

# SPS-Programmierung und GRAFCET

Zurück zu [[00_Index-Systementwurf-FuSy]] · Entwurf/Schnittstellen: [[05_Systementwurf]] · Datentypen, Zähler, Zeiten, Selbsthaltung: [[04_Funktions-und-Systemanalyse]] (Abschnitt 3) · Analogwerte skalieren: [[04_Funktions-und-Systemanalyse]] (Abschnitt 2) · Sicherheitsprogramm: [[05_Systementwurf]] (Abschnitt 6) · Stromlaufpläne zur SPS-Peripherie: [[10_Schuetzsteuerungen-Stromlaufplaene]]

Beispielzahlen sind eigene Werte, keine Prüfungstexte. Normenstand (IEC 61131-3 Ausgabe 4:2025, DIN EN 60848): [[11_Rechtsstand-Normen]].

## 1 Einordnung und Aufgabentypen

In **Systementwurf** (Teil B Projekt 1 und 2) und in **FuSy** (Programm interpretieren) kommen fast immer vor: Schrittkette/GRAFCET in SR-Netzwerke umsetzen, Zähler/Timer einsetzen, HMI-Variablen anlegen, ein gegebenes Programm lesen und Fehler finden, bibliotheksfähigen Baustein bewerten.

| Aufgabentyp | Vorgehen |
|---|---|
| GRAFCET zeichnen/ergänzen | Schritte, Transitionen (Bedingung), Aktionen; Verzweigungen sauber trennen (Alternative = einfacher Strich, Parallel = Doppelstrich) |
| GRAFCET → SPS | je Schritt ein Merker: **Setzen** durch Vorgänger ∧ Transition, **Rücksetzen** durch Nachfolger, Aktionen aus Schrittmerkern |
| Programm lesen | Netzwerk für Netzwerk Eingänge → Ausgänge, Zustände prüfen, Flanken/Zeiten beachten |
| Fehler suchen | doppelte Zuweisung, fehlende Rücksetzbedingung, Flanke statt Pegel, absolute Adresse im Baustein, vergessene Initialisierung |
| Baustein bewerten | bibliotheksfähig? FB oder FC? Static oder Temp? (Abschnitt 7) |

## 2 GRAFCET-Elemente (DIN EN 60848 / IEC 60848)

| Element | Darstellung | Bedeutung |
|---|---|---|
| Initialschritt | Doppelrahmen | Grundstellung, bei Start aktiv |
| Schritt | Rechteck mit Nummer | aktiver Zustand der Steuerung |
| Transition | Querstrich + Bedingung | Weiterschaltbedingung |
| Aktion | Rechteck rechts am Schritt | Befehl solange Schritt aktiv ist |
| Wirkverbindung | senkrechte Linie (Pfeil bei Rücksprung) | Ablaufrichtung |
| **Alternativverzweigung** | einfacher Strich, eine Transition je Zweig | **entweder–oder** (nur ein Zweig läuft) |
| **Parallelverzweigung** | **Doppelstrich** | **alle Zweige gleichzeitig**; Synchronisation am Doppelstrich unten: weiter erst, wenn **alle** Vorgängerschritte aktiv und Transition TRUE |
| Sprung | Pfeil zu Schritt | Wiederholung/Rücksprung |

**Wichtig – zwei verschiedene Notationen:** Die Aktionsarten **N, S, R, L, D, P, SD, DS, SL** (Qualifier) gehören zur **Ablaufsprache AS/SFC nach IEC 61131-3**, nicht zu GRAFCET nach IEC 60848. In GRAFCET beschreibt man Aktionen als **kontinuierlich wirkende Zuweisung** (Ausgang gilt, solange der Schritt aktiv ist), **speichernd wirkende Zuweisung** (setzen/rücksetzen bei Ereignis) und über zeitabhängige Transitionen, z. B. „3 s / X5“ = drei Sekunden nach Aktivierung von Schritt 5. In der Prüfung die **Legende der Aufgabe** beachten.

Transitionsbedingungen: Sensorzustand (z. B. Endlage `B1`), Zähler-/Vergleichsergebnis (`Menge >= Soll`), Zeit, Merker/Meldung; Flanke nur, wenn ausdrücklich gefordert (steigende Flanke ↑).

## 3 Umsetzung in der SPS (Merker-/SR-Methode)

Regeln für **Schritt n**:
- **Setzen** (S): Vorgängerschritt (n−1) aktiv **und** Transitionsbedingung (z. B. Endschalter) erfüllt.
- **Rücksetzen** (R): Nachfolgerschritt (n+1) aktiv (oder Reset/Not-Halt).
- **Ausgang**: Aktion = Merker des Schritts (ggf. mit Zusatzbedingung).
- Initialschritt: wird durch **Grundstellung/Reset** gesetzt, alle anderen zurückgesetzt.
- Bei **Parallelverzweigung**: Nachfolgeschritte aller Zweige werden vom selben Vorgänger gesetzt; Synchronisation setzt den Schritt nach dem Doppelstrich, wenn alle Zweig-Endschritte aktiv und Bedingung erfüllt.

Beispiel in ST (eigenes Beispiel):

```pascal
// Schritt 20 setzen/rücksetzen (SR-Prinzip)
Step20 := (Step10 AND Transition_10_20) OR (Step20 AND NOT Step30) ;
// Ausgang
Ventil_Y1 := Step20 ;
// Initialisierung
IF Reset THEN Step10 := TRUE; Step20 := FALSE; Step30 := FALSE; END_IF;
```

## 4 Typisches Beispiel: Abfüllanlage (eigene Variante)
Ablauf: Start → Flasche positionieren → Befüllen bis Sollmenge (Durchflusszähler/Zähler CTU) → Abtropfen (Zeit TON) → Flasche weitertransportieren → neue Flasche → Zähler hochzählen → bei Sollstückzahl Stopp.
- **Zähler**: `Count_bottle := Count_bottle + 1` (bei Flankenerfassung am Sensor) bzw. CTU; Rücksetzen bei neuem Auftrag.
- **Rezeptur:** Sollmengen als Variablen (Soll_A, Soll_B, …), Summe $\sum Soll\le$ Behältervolumen; Vergleich REAL/DINT.
- **Messwertvergleich** (`>=`, `<=`) mit Hysterese vermeiden Flattern.

## 5 Weitere ST-Bausteine (eigene Beispiele)

**Skalieren eines Analogeingangs (FC, keine statischen Daten nötig):**

```pascal
// Rohwert 0..27648 (4..20 mA) -> Temperatur T_min..T_max
Temp_real := T_min + (T_max - T_min) * INT_TO_REAL(Rohwert) / 27648.0;
// Drahtbruch bei 4..20 mA: unter 3,6 mA = Rohwert < -691
Drahtbruch := Rohwert < -691;
```

Herleitung: $27648\cdot\dfrac{3{,}6-4}{16}=-691{,}2$. Ergebnisbegrenzung und Plausibilität (Grenzwerte HH/H/L/LL) in eigenen Netzwerken; Werte vor der Division als REAL wandeln (Ganzzahldivision rundet ab).

**Start/Stop mit Verriegelung (Wenden):**

```pascal
// Stop und Endschalter als Öffner (Ruhestrom, drahtbruchsicher): TRUE = in Ordnung
Rechts := (Taster_R OR Rechts) AND Stop AND NOT Links AND Motorschutz_OK;
Links  := (Taster_L OR Links)  AND Stop AND NOT Rechts AND Motorschutz_OK;
```

Zusätzlich im Stromlaufplan **Hardwareverriegelung** (Öffner des jeweils anderen Schützes), weil die SPS-Verriegelung bei SPS-Fehler oder verschweißtem Schütz nicht schützt ([[10_Schuetzsteuerungen-Stromlaufplaene]]).

## 6 Zeitverhalten der Standardtimer (Impulsdiagramm lesen)

| Timer | Ausgang Q | Hinweis |
|---|---|---|
| **TON** | geht PT nach IN = 1 auf 1; fällt sofort mit IN; ist IN kürzer als PT, kommt **kein** Impuls | Einschaltverzögerung |
| **TOF** | geht sofort mit IN auf 1; fällt PT nach IN = 0 ab | Ausschaltverzögerung (Nachlauf Lüfter) |
| **TP** | Impuls fester Länge PT bei steigender Flanke; erneute Flanke während des Impulses wird ignoriert | unabhängig von der Dauer von IN |
| **ET** | zeigt die abgelaufene Zeit | wird bei IN = 0 zurückgesetzt |

Zähler: **CTU** zählt bei steigender Flanke an CU, Q = (CV ≥ PV), R setzt auf 0; Flanke am Sensor nur einmal auswerten (R_TRIG), sonst zählt der Zähler bei jedem Zyklus mit Pegel 1.

## 7 Bibliotheksfähige Bausteine (FB/FC, Static/Temp, Multiinstanz)

| Begriff | Regel |
|---|---|
| **Bibliotheksfähig (IEC 61131-3)** | Baustein verwendet **nur** seine Schnittstelle (IN, OUT, IN_OUT, STAT, TEMP) und lokale Variablen; **keine** globalen Operanden, absoluten Adressen (%I0.0, %M, DB-Nummern) im Baustein |
| **Static (STAT)** | behält den Wert **über Zyklen** hinweg (Instanz-DB), z. B. Flankenmerker, Zustände, Timer-Instanzen |
| **Temp (TEMP)** | nur **innerhalb des Zyklus** gültig, nicht definierter Anfangswert, für Zwischenergebnisse |
| **FB vs. FC** | FB hat Gedächtnis (Instanz-DB), FC nicht; Funktion mit Gedächtnisanforderung → FB |
| **Einzelinstanz** (Timer/Zähler) | eigener Datenbaustein pro Timer, fest nummeriert → nicht bibliothekstauglich |
| **Multiinstanz** | Timer/Zähler als STAT-Variable **im Instanz-DB des aufrufenden FB** → bibliothekstauglich, beliebig oft aufrufbar |

Typische Fehler im Prüfungsprogramm: Wert „#in“ direkt an zwei UND-Verknüpfungen (Flankenauswertung nutzt Merker in Temp statt Static → Flanke geht verloren), absolute Operanden im FB, Ein-/Ausgang direkt im Baustein statt über Parameter. Korrektur: Parameter an der Schnittstelle, Flankenmerker in **Static**.

**Zählen in FBS:** Gesamtvolumen $V_{ges}$ nach jedem Vorgang addieren ($V_{ges}:=V_{ges}+V_{Teil}$), nach Reinigung durch Reset-Netzwerk auf 0 setzen; Teilvolumina in eigenem Netzwerk zurücksetzen. Der Wert muss **remanent/Static** sein.

Pneumatische Zeitverzögerung (Schaltplan ergänzen): [[09_Pneumatik-Hydraulik]].

## 8 Betriebsarten, Grundstellung, Not-Halt im Programm

- **Betriebsarten:** Hand/Einrichten, Automatik (Schrittkette läuft), Referenzfahrt; Umschaltung nur im sicheren Zustand; in Handbetrieb Verriegelungen aktiv lassen.
- **Grundstellung nach Anlauf:** Initialschritt setzen, übrige Schrittmerker zurücksetzen; Zähler/Rezeptwerte nur remanent, wenn gewollt.
- **Not-Halt** gehört in die **Hardware-Sicherheitskette** ([[05_Systementwurf]] 6.5), nicht allein ins Standardprogramm. Die SPS meldet ihn nur zurück (Rückmeldung, Störmeldung) und führt die Anlage definiert in die Grundstellung.
- **Wiederanlauf** nach Störung nur nach Quittierung und gültigen Startbedingungen.
- **Fehlerbehandlung:** Meldungen klassifizieren (Warnung/Störung), Quittieren, Verriegelungen, Zeitüberwachung (Schritt dauert länger als erwartet → Störung).

## 9 Selbsttest

1. Wodurch unterscheiden sich Alternativ- und Parallelverzweigung im GRAFCET? → einfacher Strich, es läuft **ein** Zweig / Doppelstrich, **alle** Zweige laufen; Synchronisation erst, wenn alle Endschritte aktiv.
2. Welche Bedingung setzt Schritt n, welche setzt ihn zurück? → Vorgänger aktiv ∧ Transition / Nachfolger aktiv.
3. Warum Stop als Öffner? → Drahtbruch wirkt wie Betätigung, Anlage geht in den sicheren Zustand.
4. Was macht einen Baustein bibliotheksfähig? → nur Schnittstelle und lokale Variablen, keine absoluten/globalen Adressen, Timer/Zähler als Multiinstanz.
5. Welcher Rohwert entspricht 3,6 mA bei 4…20 mA und 0…27648? → −691.
6. Wo gehört der Flankenmerker hin? → in **Static** (bleibt über Zyklen erhalten), nicht in Temp.
