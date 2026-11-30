---
tags: [TAP2, Schütz, Stromlaufplan, Stern-Dreieck, Wendeschaltung, Verriegelung, Gebrauchskategorie, Relais, FuSy, Systementwurf]
stand: 2026-11-30
---

# Schützsteuerungen und Stromlaufpläne lesen/ergänzen

Zurück zu [[00_Index-Systementwurf-FuSy]] · Betriebsmittelkennzeichnung, Anschlussbezeichnung, Farben: [[04_Funktions-und-Systemanalyse]] (Abschnitt 6) · Motorschutz/Leitungsschutz: [[07_Schutzeinrichtungen-Elektroschutz-Ex-IP]] (Teil B) · Anlaufverfahren, Sanftstarter, FU: [[02_Frequenzumrichter-Antriebe]] · SPS-Seite: [[08_SPS-Programmierung-GRAFCET]] · Sicherheitsrelais: [[05_Systementwurf]] (6.6)

Der Prüfungsbereich fragt hier typischerweise: **Stromlaufplan ergänzen** (Kontakt, Verriegelung, Rückführkreis), Funktion einer Schaltung erklären, **Schütz auswählen**, **Fehler suchen**. Beispielzahlen sind eigene Werte.

## 1 Aufbau eines Stromlaufplans

- **Hauptstromkreis** (Last, 400 V): Sicherung/MSS → Schütz-Hauptkontakte (1/2, 3/4, 5/6) → Überlastrelais/Motorschutz → Motor (U1/V1/W1, PE).
- **Steuerstromkreis** (meist 24 V DC, früher 230 V AC): Reihenfolge von oben nach unten bzw. links nach rechts: Spannungsquelle → Schutzorgan → Schaltglieder (Taster, Endschalter, Kontakte) → Spule (A1/A2) → Bezugspotenzial. **Spulen stehen stets am unteren Ende** (gemeinsames Bezugspotenzial).
- **Kontaktspiegel** (Schützkontakte mit Querverweis auf den Strompfad der Spule), Klemmen mit Klemmenplan; Kennzeichnung nach DIN EN 81346-2, Plan-Darstellung DIN EN 61082 (Details in [[04_Funktions-und-Systemanalyse]] 6.1).
- **Anschlussbezeichnung Schütz:** Spule **A1/A2**; Hauptkontakte **1-2, 3-4, 5-6**; Hilfskontakte: Schließer **13-14, 23-24 …**, Öffner **21-22, 31-32 …** (Funktionsziffern 1/2 = Öffner, 3/4 = Schließer; Zeitverzögerte Kontakte 5/6, 7/8). Die erste Ziffer ist die laufende Nummer des Kontakts am Gerät.
- **Schütz vs. Relais:** Schütz schaltet Leistung (Hauptkontakte, Lichtbogenlöschung, Gebrauchskategorie); Koppelrelais trennt/verstärkt SPS-Signale (Spulenstrom des SPS-Ausgangs begrenzt).
- **Spulenbeschaltung:** DC-Spule → **Freilaufdiode** (parallel zur Spule, Sperrrichtung) oder Varistor; AC-Spule → RC-Glied/Varistor. Zweck: Abschaltspannungsspitze vom induktiven Abschalten begrenzen (EMV, Schutz der SPS-Ausgänge).

## 2 Grundschaltungen

| Schaltung | Funktion und Kernpunkte |
|---|---|
| **Selbsthaltung (Start/Stop)** | Start (Schließer) parallel zum Hilfskontakt 13-14 des Schützes; Stop (**Öffner**) in Reihe davor → Stop dominiert; Drahtbruch im Stopkreis schaltet ab |
| **Tippbetrieb** | Selbsthaltung durch zusätzlichen Öffner-Taster „Tippen“ unterbrochen; Motor nur während der Betätigung |
| **Wendeschützschaltung** | zwei Schütze K1 (rechts), K2 (links); im Hauptkreis **zwei Außenleiter vertauscht**; Drehrichtungsumkehr nur über Stopp oder mit Wartezeit; **Verriegelung** Öffner K2 im Spulenkreis K1 und umgekehrt (Pflicht, sonst **Kurzschluss** über beide Schütze) |
| **Stern-Dreieck-Anlauf** | Netzschütz K1, Dreieckschütz K2, Sternschütz K3; **Reihenfolge: K3 (Stern) → K1 (Netz) → Wartezeit → K3 ab → Pause (ca. 50…100 ms) → K2 (Dreieck)**; K2/K3 gegenseitig verriegelt (Hardware + Programm), Umschaltzeit aus Zeitrelais/SPS; Motor muss in Dreieck an der Netzspannung laufen dürfen (**400/690 V Δ/Y am 400-V-Netz**) |
| **Motorstarter-Kombination** | Kurzschlussschutz (Sicherung/MSS) + Schütz + Überlastschutz; **Zuordnungsart 1** (Gerät darf nach Kurzschluss beschädigt sein) bzw. **Typ 2** (keine Beschädigung, höchstens leicht trennbare Verschweißung der Kontakte) nach DIN EN IEC 60947-4-1 |
| **Zweihandschaltung** | zwei Taster, beide **innerhalb einer kurzen Zeit (≈ 0,5 s)** betätigen, loslassen und neu betätigen für neuen Hub; nur mit zertifizierter Sicherheitsauswertung (DIN EN ISO 13851), kein Brücken eines Tasters möglich |

**Beispiel Stern-Dreieck mit Bemessung** (11 kW, 400 V, $\cos\varphi=0{,}85$, $\eta=0{,}9$): $I_N=\dfrac{11\,000}{\sqrt3\cdot400\cdot0{,}85\cdot0{,}9}=20{,}8\ \text{A}$. Schützströme (klassische Schaltung): **Netzschütz K1** führt im Dreieckbetrieb den Leiterstrom $I_N=20{,}8\ \text{A}$, **Dreieckschütz K2** den Strangstrom $I_N/\sqrt3=12{,}0\ \text{A}$ (≈ $0{,}58\,I_N$), **Sternschütz K3** nur $I_N/3=6{,}9\ \text{A}$ (≈ $0{,}33\,I_N$, kurzzeitig). Anlaufstrom im Netz bei Direktanlauf z. B. $7\cdot I_N=145\ \text{A}$, in Stern nur $145/3\approx48\ \text{A}$; Moment sinkt ebenfalls auf **ein Drittel**. Daher Anlauf nur gegen kleines Lastmoment; Umschalten, wenn der Motor ca. 80…90 % der Drehzahl erreicht hat.

## 3 Auswahl eines Schützes (Checkliste)

1. **Gebrauchskategorie** zur Last wählen (Tabelle in Abschnitt 4): Motor anlaufen/ausschalten im Lauf → AC-3; Tippen/Reversieren → AC-4; Heizung → AC-1.
2. **Bemessungsbetriebsstrom** $I_e$ (in der Kategorie!) ≥ Motorstrom aus dem Typenschild; bei Stern-Dreieck: K1 ≥ $I_N$, K2 ≥ $0{,}58\,I_N$, K3 ≥ $0{,}33\,I_N$.
3. **Spulenspannung** (24 V DC / 230 V AC) und Leistungsaufnahme (SPS-Ausgang oder Koppelrelais).
4. **Hilfskontakte** (Anzahl Öffner/Schließer) für Selbsthaltung, Verriegelung, Rückmeldung an die SPS.
5. **Schaltfrequenz und Lebensdauer** (mechanisch/elektrisch), Umgebungstemperatur, Einbauhöhe.
6. **Kurzschlussschutz-Zuordnung** laut Hersteller (Koordination Typ 1/2).

## 4 Verriegelung, Drahtbruchsicherheit, Gebrauchskategorien

| Begriff | Umsetzung |
|---|---|
| **Hardwareverriegelung** zweier Schütze (Wenden) | **Öffner des jeweils anderen Schützes** im eigenen Spulenkreis; unabhängig von der SPS-Ausgabe |
| **Gleichzeitige Betätigung** zweier Taster (Ein/Aus) | Aus-Taster dominiert (Öffner, Ruhestrom); bei Programm „Aus vor Ein“ bleibt der Antrieb aus |
| **Drahtbruchsicherheit** | Ruhestromprinzip: Stop/Not-Halt als **Öffner** (NC) → Leitungsbruch wirkt wie Betätigung → sicherer Zustand |
| **Schützrückführung** | Öffner des Hilfskontakts im Rückführkreis des Sicherheitsrelais prüft Abfall (Verschweißerkennung) → [[05_Systementwurf]] 6.3 |

**Gebrauchskategorien (Schütze, Lastschalter; DIN EN IEC 60947-4-1 / -5-1):**

| Kategorie | Last |
|---|---|
| **AC-1** | ohmsch, schwach induktiv (Heizung) |
| **AC-3** | Käfigläufermotor, Anlassen, Ausschalten **im Lauf** |
| **AC-4** | Käfigläufer, **Tippen, Gegenstrombremsen** (hohe Schaltbelastung) |
| **AC-15** | Steuerstromkreis, elektromagnetische Lasten (Spulen) |
| DC-13 | Gleichstrom-Magnete |

Bei der Austauschauswahl: Betrieb mit Tippen/Reversieren → **AC-4** erforderlich; Bemessungsstrom ≥ $I_N$; Hilfskontakte (Anzahl) und **Spulenspannung** (24 V DC/230 V AC) passend.

## 5 Halbleiterschütz, Sanftstarter, FU im Steuerkreis

Halbleiterrelais/-schütz (verschleißfrei, geräuschlos, Leckstrom, Kühlkörper) und Nullspannungsschalter: [[02_Frequenzumrichter-Antriebe]] 9.4. FU-Freigabe/Sperre über Bus (STW1, Bit 3) oder Klemmen **und** zusätzlich STO für sicheren Stopp ([[02_Frequenzumrichter-Antriebe]] 5.8).

## 6 Fehlersuche an Schützsteuerungen

| Symptom | Ursache | Prüfung (Spannungsfreiheit/Sicherheitsregeln beachten) |
|---|---|---|
| Schütz zieht nicht an | Steuerspannung fehlt, Stopp-/Not-Halt-Kreis offen, Überlastrelais ausgelöst (Öffner offen), Spulenwicklung defekt, Verriegelung wirkt | Spannung an A1/A2 messen; Kette rückwärts vom Pluspol halbieren |
| Schütz zieht an, **fällt sofort wieder ab** | Selbsthaltekontakt fehlt/lose, Stopkreis öffnet, Spannungseinbruch | Hilfskontakt 13-14, Klemmen, 24-V-Netzteil unter Last |
| Schütz **brummt** (AC), klebt | Kontaktfläche am Magneten verschmutzt/Kurzschlussring defekt, zu niedrige Spulenspannung | Spulenspannung messen, Anker reinigen |
| Schütz fällt nicht ab | **Hauptkontakte verschweißt**, Hilfskontakt/Verriegelung mit Rückwirkung, Spannung hängt (Parallelleitung) | Rückführkreis/Verschweißerkennung, Kontaktwiderstand |
| Motor läuft nicht an, Schütz angezogen | eine Phase fehlt (Sicherung, Kontakt), Motorschutz hat ausgelöst, Klemmenbrett falsch gebrückt | Spannung je Außenleiter, Strom je Phase, Klemmenbrett |
| Motor läuft in falsche Richtung | zwei Außenleiter vertauscht (Drehfeld) | Drehfeldrichtung messen |
| Sicherung fällt beim Wenden | **fehlende Verriegelung** → K1 und K2 gleichzeitig | Öffnerkontakte in den Spulenkreisen |
| Sporadische Aussetzer | Wackelkontakt, Kontaktabbrand, EMV auf SPS-Eingang | Klemmen nachziehen, Sichtprüfung der Kontakte |

## 7 Selbsttest

1. Wozu dient der Öffner des jeweils anderen Schützes beim Wenden? → Hardwareverriegelung gegen gleichzeitiges Anziehen (Außenleiterkurzschluss).
2. Welche Gebrauchskategorie gilt für Tippbetrieb? → AC-4.
3. Warum sinken Strom **und** Moment beim Y-Anlauf auf ein Drittel? → Strangspannung nur $U/\sqrt3$: Strangstrom $\sim U$ (Faktor $1/\sqrt3$), dazu entfällt der Faktor $\sqrt3$ zwischen Strang- und Leiterstrom → Netzstrom $1/3$; Moment $\sim U^2$ → ebenfalls $1/3$.
4. Wofür die Freilaufdiode an der Schützspule? → Abschaltspannungsspitze begrenzen.
5. Wie ist ein Stopp-Taster anzuschließen? → Öffner in Reihe (Ruhestromprinzip).
