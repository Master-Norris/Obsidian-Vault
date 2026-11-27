# Übersicht Frequenzumrichter (FU) – prüfungsrelevant für TAP2

> Übersichtsdatei, **keine Karteikarten-Datei** (bewusst kein `#flashcards`-Tag, damit Spaced Repetition sie nicht als Deck einliest). Grundlage für spätere Decks unter `#flashcards/Systementwurf/...` bzw. `#flashcards/FSA/...`.
> Bezug: Elektroniker/-in für Automatisierungstechnik, Systementwurf und Funktions- und Systemanalyse, IHK Köln, Winter 2026/27.
> Verwandte Notizen: [[01_Stoppkategorien-EN60204]], [[02_NotAus-NotHalt-Abgrenzung]]

**Stand der Normenrecherche (27.11.2026):** Geprüft wurde, dass die Produktnorm **DIN EN IEC 61800-5-1 (VDE 0160-105-1):2024-11** (Sicherheit, elektrisch/thermisch/energetisch) die Ausgabe 2017-11 ersetzt hat. Alle anderen genannten Normen (61800-3, 61800-5-2, VDE 0100-530/-540, 60034-25) sind hier aus Fachwissen angegeben und **vor dem Erstellen von Karten einzeln auf die aktuelle Ausgabe zu prüfen**.

---

## 1. Grundlagen und Aufbau

**Aufgabe:** Ein FU erzeugt aus dem festen Netz (50 Hz, 400 V) ein Drehstromsystem mit **variabler Spannung und Frequenz**, um die Drehzahl von Drehstrommotoren stufenlos zu verstellen.

**Aufbau (Spannungszwischenkreis-Umrichter):**

1. **Gleichrichter** (ungesteuerte B6-Brücke) wandelt die Netzspannung in Gleichspannung um.
2. **Zwischenkreis** mit Kondensatoren glättet. Bei 400 V Netz gilt U_ZK ≈ 1,35 · 400 V ≈ **540 V DC** (Spitze ≈ 565 V).
3. **Wechselrichter** (IGBT-Brücke) erzeugt per **PWM** (Pulsweitenmodulation) die Ausgangsspannung.
4. **Steuer-/Regelteil** mit Mikroprozessor, Sollwertvorgabe, Schutzfunktionen.
5. Optional: **Bremschopper** mit Bremswiderstand, Netzdrossel, EMV-Filter.

**Wichtige Formeln:**

- Synchrone Drehzahl: $n_s = 60 · \frac{\text{f}}{\text{p}}$ (f in Hz, p = Polpaarzahl, n_s in 1/min)
- Schlupf: s = (n_s − n) / n_s
- Drehmoment: M = 9550 · P / n (P in kW, n in 1/min, M in Nm)
- Pumpen/Lüfter (Affinitätsgesetze): Q ~ n, p ~ n², **P ~ n³**. Halbe Drehzahl bedeutet nur ca. 1/8 der Leistung.

---

## 2. Anforderungen an den Motor

| Thema | Wichtig für die Prüfung |
|---|---|
| Motorart | Meist Drehstrom-**Asynchronmotor** (Käfigläufer). Auch möglich: PMSM, Reluktanzmotor, Servomotor. Nicht alle Motoren sind FU-tauglich (Datenblatt/Typenschild prüfen). |
| Schaltungsart | Motorwicklung muss zur **FU-Ausgangsspannung** passen. Bei 400 V FU und Typenschild 230/400 V gilt: **Sternschaltung**. |
| 87-Hz-Kennlinie | Motor 230/400 V in **Dreieck** an 400 V FU. Der Motor erreicht bei 87 Hz seine Nennspannung, die Leistung steigt um **√3 ≈ 1,73**. Voraussetzung: Wicklung, Lager und Mechanik sind für die höhere Drehzahl geeignet. Der FU muss den höheren Strom liefern. |
| Auslegung | Nach **Motornennstrom** auslegen (I_FU,N ≥ I_Motor,N), nicht nur nach kW. Zusätzliche Verluste durch Oberschwingungen beachten. |
| Isolation | PWM erzeugt hohe **du/dt** und Spannungsspitzen (Reflexionen bei langen Leitungen). Bei 400 V Netz ist die Standardisolation meist ausreichend, bei höheren Netzspannungen sind verstärkte Isolation oder Filter nötig (siehe IEC 60034-25). |
| Kühlung | Der **Eigenlüfter** verliert bei kleiner Drehzahl an Wirkung. Bei Dauerbetrieb im unteren Drehzahlbereich mit hohem Moment ist ein **Fremdlüfter** nötig oder ein **Derating**. |
| Oberhalb Nenndrehzahl | Feldschwächbereich: Moment sinkt, mechanische Grenzdrehzahl, Lagerbelastung, Lüftergeräusche und -verluste steigen. |
| Lagerströme | Hochfrequente Gleichtaktströme können **Lagerschäden** (Riffelbildung) verursachen. Gegenmaßnahmen: isolierte Lager, Wellenerdungsring, geschirmte Leitung, Filter. Bei größeren Motoren relevant. |
| Temperaturschutz | Motor mit **PTC (Kaltleiter)**, PT100 oder Bimetallschalter ausrüsten und am FU auswerten. Zusätzlich elektronischer **I²t-Motorschutz** im FU. |
| Mehrmotorbetrieb | Nur mit **U/f-Steuerung**, je Motor eigener Schutz, Summenstrom beachten. Kein Vektorbetrieb. |
| Motorleitung | Geschirmt, möglichst kurz. Lange Leitungen: Ausgangsdrossel, du/dt-Filter oder Sinusfilter. Herstellerangaben zur maximalen Länge beachten. |

---

## 3. Kennlinien und Betriebsarten

### 3.1 U/f-Kennlinie (Skalarbetrieb)

Damit der Magnetisierungsfluss konstant bleibt, werden Spannung und Frequenz **proportional** verstellt (U/f = konstant). Dadurch bleibt das Moment im Grundstellbereich konstant.

- **Boost (Spannungsanhebung)** bei kleinen Frequenzen: gleicht den Spannungsfall am Ständerwiderstand aus und sichert das Anlaufmoment.
- **Eckfrequenz** (meist 50 Hz): Hier erreicht die Spannung ihren Maximalwert (Netzspannung).
- **Quadratische Kennlinie** (U ~ f²) für Pumpen und Lüfter: spart Energie bei Teillast.

<svg viewBox="0 0 420 270" width="100%" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="U/f-Kennlinie mit Boost, Eckfrequenz und quadratischer Kennlinie">
<line x1="50" y1="210" x2="400" y2="210" stroke="currentColor" stroke-width="1.5"/>
<line x1="50" y1="210" x2="50" y2="12" stroke="currentColor" stroke-width="1.5"/>
<text x="396" y="228" font-size="12" text-anchor="end" fill="currentColor">f in Hz</text>
<text x="56" y="16" font-size="12" fill="currentColor">U in V</text>
<text x="220" y="226" font-size="11" text-anchor="middle" fill="currentColor">50</text>
<text x="345" y="226" font-size="11" text-anchor="middle" fill="currentColor">87</text>
<text x="44" y="24" font-size="11" text-anchor="end" fill="currentColor">400</text>
<line x1="220" y1="210" x2="220" y2="20" stroke="currentColor" stroke-width="0.7" stroke-dasharray="3 3"/>
<line x1="345" y1="210" x2="345" y2="20" stroke="currentColor" stroke-width="0.7" stroke-dasharray="3 3"/>
<line x1="50" y1="210" x2="220" y2="20" stroke="currentColor" stroke-width="1" stroke-dasharray="5 4" opacity="0.6"/>
<polyline points="50,191 220,20 390,20" fill="none" stroke="#378ADD" stroke-width="2.5"/>
<path d="M50 210 Q 135 210 220 20" fill="none" stroke="#1D9E75" stroke-width="2" stroke-dasharray="2 3"/>
<text x="62" y="186" font-size="11" fill="#378ADD">Boost</text>
<text x="132" y="118" font-size="11" fill="currentColor">U/f = konst.</text>
<text x="140" y="172" font-size="11" fill="#1D9E75">quadratisch (Pumpe/Lüfter)</text>
<text x="300" y="14" font-size="11" text-anchor="middle" fill="currentColor">U = konst.</text>
<line x1="220" y1="248" x2="50" y2="248" stroke="currentColor" stroke-width="1"/>
<text x="135" y="262" font-size="11" text-anchor="middle" fill="currentColor">Grundstellbereich</text>
<line x1="220" y1="248" x2="390" y2="248" stroke="currentColor" stroke-width="1"/>
<text x="305" y="262" font-size="11" text-anchor="middle" fill="currentColor">Feldschwächbereich</text>
</svg>

### 3.2 Moment und Leistung über der Drehzahl

| Bereich | Spannung | Fluss | Moment | Leistung |
|---|---|---|---|---|
| **Grundstellbereich** (0 bis Eckfrequenz) | steigt mit f | konstant | **konstant** (M = M_N) | steigt linear |
| **Feldschwächbereich** (über Eckfrequenz) | konstant (U_max) | sinkt (Φ ~ 1/f) | sinkt ~ 1/f | **konstant** (P = P_N) |
| weit im Feldschwächbereich | konstant | sinkt weiter | fällt ~ 1/f² (Kippgrenze) | sinkt |

<svg viewBox="0 0 420 270" width="100%" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Moment und Leistung über der Frequenz mit Grundstellbereich und Feldschwächbereich">
<line x1="50" y1="210" x2="400" y2="210" stroke="currentColor" stroke-width="1.5"/>
<line x1="50" y1="210" x2="50" y2="12" stroke="currentColor" stroke-width="1.5"/>
<text x="396" y="228" font-size="12" text-anchor="end" fill="currentColor">f bzw. n</text>
<text x="56" y="16" font-size="12" fill="currentColor">M, P (bezogen)</text>
<text x="44" y="44" font-size="11" text-anchor="end" fill="currentColor">1,0</text>
<text x="220" y="226" font-size="11" text-anchor="middle" fill="currentColor">Nenn (50 Hz)</text>
<line x1="220" y1="210" x2="220" y2="40" stroke="currentColor" stroke-width="0.7" stroke-dasharray="3 3"/>
<line x1="50" y1="40" x2="390" y2="40" stroke="currentColor" stroke-width="0.5" stroke-dasharray="3 3" opacity="0.5"/>
<path d="M50 40 L220 40 Q 300 85 390 125" fill="none" stroke="#378ADD" stroke-width="2.5"/>
<path d="M50 210 L220 40 L390 40" fill="none" stroke="#E24B4A" stroke-width="2" stroke-dasharray="6 3"/>
<text x="120" y="32" font-size="11" fill="#378ADD">M = konstant</text>
<text x="300" y="118" font-size="11" fill="#378ADD">M ~ 1/n</text>
<text x="290" y="34" font-size="11" fill="#E24B4A">P = konstant</text>
<text x="80" y="150" font-size="11" fill="#E24B4A">P steigt linear</text>
<line x1="220" y1="248" x2="50" y2="248" stroke="currentColor" stroke-width="1"/>
<text x="135" y="262" font-size="11" text-anchor="middle" fill="currentColor">Grundstellbereich</text>
<line x1="220" y1="248" x2="390" y2="248" stroke="currentColor" stroke-width="1"/>
<text x="305" y="262" font-size="11" text-anchor="middle" fill="currentColor">Feldschwächbereich</text>
</svg>

### 3.3 Regelungsarten im Vergleich

| Betriebsart | Prinzip | Vorteile | Nachteile / Einsatz |
|---|---|---|---|
| **U/f-Steuerung** (VFC, Skalar) | Spannung und Frequenz proportional, keine Rückführung | einfach, robust, kein Geber, Mehrmotorbetrieb möglich | Drehzahl lastabhängig (Schlupf), geringes Moment bei kleiner Drehzahl. Pumpen, Lüfter, Förderbänder |
| **Vektorregelung ohne Geber** (SLV) | Strom in i_d (Fluss) und i_q (Moment) getrennt geregelt, Motormodell | gutes Moment ab wenigen Hz, dynamisch | Motordaten und Autotuning nötig, bei sehr kleiner Drehzahl ungenau |
| **Vektorregelung mit Geber** (CLV) | wie oben, mit Drehgeber | volles Moment im Stillstand, hohe Genauigkeit | Geber, Verkabelung, Kosten. Hubwerke, Positionierung, Servo |
| **Drehmomentregelung** | Moment ist die Regelgröße | Zugkraft-/Wicklerantriebe | Geberlos eingeschränkt |

Die Funktionsweise des Vektorbetriebs steht in der vorherigen Erklärung (Zerlegung in i_d und i_q, Clarke-/Park-Transformation).

### 3.4 Rampen, Bremsen, Vier-Quadranten-Betrieb

- **Hochlaufzeit** zu kurz führt zu Überstrom/Abschaltung. **Auslaufzeit** zu kurz führt zu **Überspannung im Zwischenkreis**, weil der Motor generatorisch Energie zurückspeist.
- **Bremsarten:** Bremswiderstand (Bremschopper), DC-Bremsung (Gleichstrom in die Wicklung), Zwischenkreiskopplung mehrerer Antriebe, **Netzrückspeisung** (Active Front End), mechanische Haltebremse. Die mechanische Bremse hält nur im Stillstand und ist keine Betriebsbremse.
- **Lastarten:** konstantes Moment (Förderband, Kran, Kolbenpumpe), quadratisches Moment (Kreiselpumpe, Lüfter), konstante Leistung (Wickler, Hauptspindel).
- **Schlupfkompensation** gleicht bei U/f-Steuerung den lastabhängigen Drehzahlabfall aus.

---

## 4. Wichtiges zur Installation

### 4.1 Netzseite und Schutz

- **Netzdrossel** (z. B. u_k ≈ 4 %): verringert Oberschwingungen und Netzrückwirkungen, schützt den Gleichrichter vor Spitzen.
- **Absicherung** nach Herstellerangabe (Leitungsschutz, ggf. Halbleiterschutzsicherungen) und ein **Netzschütz**/Trennschalter.
- **Fehlerstromschutz (RCD):** FU erzeugen glatte Gleichfehlerströme. Es ist ein allstromsensitiver **RCD Typ B** (bzw. B+) erforderlich, ein Typ A oder AC genügt nicht. Anforderung nach DIN VDE 0100-530 und Herstellerangaben (aktuelle Ausgabe prüfen).
- **Ableitstrom:** Durch EMV-Filter und Leitungskapazitäten fließt im Normalbetrieb **mehr als 3,5 mA** Ableitstrom über PE. Dann gelten nach DIN EN IEC 61800-5-1 und DIN VDE 0100-540 **verstärkte PE-Anforderungen**. Üblich: Schutzleiterquerschnitt von mindestens 10 mm² Cu oder ein zweiter Schutzleiter, dauerhafter Festanschluss, Warnhinweis.

### 4.2 EMV-gerechte Installation (DIN EN 61800-3)

- Ziel: Störaussendung begrenzen und Störfestigkeit sichern. Die Norm unterscheidet **erste Umgebung** (Wohnbereich) und **zweite Umgebung** (Industrie) sowie Kategorien (C1 bis C3) mit Grenzwerten.
- **Geschirmte Motorleitung**, Schirm **beidseitig und großflächig (360°)** auflegen, keine "Schweineschwänze".
- Alle Komponenten auf **blanker, leitfähiger Montageplatte** montieren, kurze Erdungsverbindungen.
- **Leistungs- und Signalleitungen getrennt** verlegen (Abstand), Kreuzungen im Winkel von 90°.
- Motorleitung nicht parallel zu Mess-, Bus- oder Geberleitungen verlegen. Analoge Sollwerte geschirmt.
- Netzfilter möglichst nah am FU und mit kurzer Verbindung.

### 4.3 Montage, Umgebung, Parametrierung

- **Einbaulage und Abstände** einhalten (Kühlluft), Schaltschrankklima beachten. **Derating** bei hoher Umgebungstemperatur (über ca. 40 °C), Aufstellhöhe (über 1000 m) und hoher Taktfrequenz. Schutzart (IP) passend zur Umgebung.
- **Motordaten** vom Typenschild eingeben (U, I, f, n, cos φ), **Autotuning** durchführen. Außerdem einstellen: Strombegrenzung, Min-/Max-Frequenz, Rampen, Motorschutz, Taktfrequenz.
- **Nicht im Betrieb am Ausgang schalten** (Schütz zwischen FU und Motor nur im Stillstand oder mit Freigabe), sonst Überspannung und Schäden.

### 4.4 Sicherheit und Prüfung

- **Zwischenkreiskondensatoren** bleiben nach dem Abschalten geladen. Entladezeit laut Hersteller abwarten (oft mehrere Minuten) und danach die **Spannungsfreiheit feststellen**. Dazu die fünf Sicherheitsregeln nach **DIN VDE 0105-100** anwenden.
- **Funktionale Sicherheit:** FU mit Sicherheitsfunktion **STO** (Safe Torque Off) nach **DIN EN 61800-5-2**. Not-Halt über Stoppkategorie 0 oder 1 (siehe [[01_Stoppkategorien-EN60204]], [[02_NotAus-NotHalt-Abgrenzung]]).
- **Isolationsmessung:** Den FU **nie** mit der Prüfspannung beaufschlagen. Zur Messung am Motor oder an der Leitung den FU vorher abklemmen, sonst wird die Leistungselektronik zerstört.
- **Erst- und Wiederholungsprüfung** nach DIN VDE 0100-600 bzw. DGUV Vorschrift 3.
- **Produktsicherheit des Umrichters:** DIN EN IEC 61800-5-1 (VDE 0160-105-1):2024-11.

---

## 5. Anlaufverfahren und Softstarter

### 5.1 Warum Anlaufhilfen?

Ein Drehstrom-Asynchronmotor am Netz hat beim **Direktanlauf** einen Anlaufstrom von etwa **4 bis 8 · I_N** und ein Anlaufmoment von etwa 1,5 bis 2,5 · M_N. Das belastet Netz und Mechanik (Spannungseinbrüche, Schläge im Antriebsstrang, Wasserschlag bei Pumpen).

### 5.2 Vergleich der Anlaufstrom-Verläufe

<svg viewBox="0 0 420 300" width="100%" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Anlaufstrom über der Drehzahl für Direktanlauf, Stern-Dreieck, Softstarter und Frequenzumrichter">
<line x1="50" y1="210" x2="400" y2="210" stroke="currentColor" stroke-width="1.5"/>
<line x1="50" y1="210" x2="50" y2="12" stroke="currentColor" stroke-width="1.5"/>
<text x="396" y="228" font-size="12" text-anchor="end" fill="currentColor">n / n_s</text>
<text x="56" y="16" font-size="12" fill="currentColor">I / I_N</text>
<text x="44" y="190" font-size="11" text-anchor="end" fill="currentColor">1</text>
<text x="44" y="58" font-size="11" text-anchor="end" fill="currentColor">7</text>
<text x="390" y="226" font-size="11" text-anchor="middle" fill="currentColor">1</text>
<path d="M50 56 L270 62 Q340 80 360 150 Q375 188 390 190" fill="none" stroke="#E24B4A" stroke-width="2.5"/>
<path d="M50 159 L260 163 L260 111 Q340 125 365 160 L390 190" fill="none" stroke="#378ADD" stroke-width="2" stroke-dasharray="6 3"/>
<path d="M50 133 L300 135 Q360 150 375 175 L390 190" fill="none" stroke="#BA7517" stroke-width="2" stroke-dasharray="2 3"/>
<path d="M50 184 L390 190" fill="none" stroke="#1D9E75" stroke-width="2" stroke-dasharray="10 3 2 3"/>
<text x="260" y="104" font-size="11" text-anchor="end" fill="#378ADD">Stromspitze bei Umschaltung</text>
<line x1="60" y1="240" x2="90" y2="240" stroke="#E24B4A" stroke-width="2.5"/>
<text x="96" y="244" font-size="11" fill="currentColor">Direktanlauf</text>
<line x1="60" y1="262" x2="90" y2="262" stroke="#378ADD" stroke-width="2" stroke-dasharray="6 3"/>
<text x="96" y="266" font-size="11" fill="currentColor">Stern-Dreieck</text>
<line x1="220" y1="240" x2="250" y2="240" stroke="#BA7517" stroke-width="2" stroke-dasharray="2 3"/>
<text x="256" y="244" font-size="11" fill="currentColor">Softstarter</text>
<line x1="220" y1="262" x2="250" y2="262" stroke="#1D9E75" stroke-width="2" stroke-dasharray="10 3 2 3"/>
<text x="256" y="266" font-size="11" fill="currentColor">Frequenzumrichter</text>
</svg>

*Schematische Darstellung. Echte Verläufe hängen von Motor, Last und Einstellung ab.*

### 5.3 Anlaufverfahren im Überblick

| Verfahren | Funktionsprinzip | Anlaufstrom | Anlaufmoment | Typische Hinweise |
|---|---|---|---|---|
| **Direktanlauf** | Motor direkt ans Netz | 4 bis 8 · I_N | 1,5 bis 2,5 · M_N | einfach, nur kleine Motoren / starkes Netz |
| **Stern-Dreieck** | Anlauf in Stern (Strangspannung = Netz/√3), dann Umschalten auf Dreieck | **1/3** des Direktanlaufs | **1/3** des Direktanlaufs | Motor muss im Netzbetrieb Dreieck laufen (z. B. 230/400 V an 400 V). Stromspitze beim Umschalten. Nur Anlauf mit geringer Last. Schützkombination K1 (Netz), K2 (Stern), K3 (Dreieck), Verriegelung nötig. |
| **Softstarter** | Spannungsrampe durch Phasenanschnitt (Thyristoren) | einstellbar, z. B. 2 bis 4 · I_N | sinkt mit **U²** | siehe 5.4 |
| **Frequenzumrichter** | Spannung und Frequenz hochgefahren | etwa Nennstrom | bis zum Nennmoment und darüber | zusätzlich Drehzahlverstellung |
| **Anlasstransformator / Anlasswiderstand** | Spannung reduziert vor dem Motor | reduziert | sinkt mit U² | heute selten |
| **Schleifringläufer mit Läuferanlasser** | Widerstände im Läuferkreis | niedrig | hoch | Sonderfälle, Wartung der Schleifringe |

### 5.4 Softstarter: Schaltung und Funktion

- **Hauptkreis:** Pro gesteuerter Phase zwei **antiparallele Thyristoren**. Der Zündwinkel wird verstellt (Phasenanschnitt), dadurch steigt die Effektivspannung am Motor von einem Startwert bis auf die volle Netzspannung.
- Nach dem Hochlauf überbrückt ein **Bypass-Schütz** die Thyristoren, damit keine Dauerverluste entstehen.
- Bauformen: **dreiphasig gesteuert** (alle drei Phasen) oder **zweiphasig gesteuert** (günstiger, eine Phase direkt).
- Funktionen: Anlauframpe, Anfangsspannung, Strombegrenzung, **Sanftauslauf** (z. B. gegen Wasserschläge bei Pumpen), Motorschutz.
- Das Moment fällt mit **M ~ U²**. Bei 50 % Spannung bleibt nur 25 % des Moments. Unter hoher Last startet der Motor dann nicht.

<svg viewBox="0 0 680 150" width="100%" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Hauptkreis eines Softstarters mit Bypass-Schütz">
<defs><marker id="arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M2 1L8 5L2 9" fill="none" stroke="currentColor" stroke-width="1.5"/></marker></defs>
<text x="20" y="44" font-size="13" fill="currentColor">L1</text>
<text x="20" y="64" font-size="13" fill="currentColor">L2</text>
<text x="20" y="84" font-size="13" fill="currentColor">L3</text>
<line x1="44" y1="40" x2="110" y2="40" stroke="currentColor" stroke-width="1.5"/>
<line x1="44" y1="60" x2="110" y2="60" stroke="currentColor" stroke-width="1.5"/>
<line x1="44" y1="80" x2="110" y2="80" stroke="currentColor" stroke-width="1.5"/>
<rect x="110" y="25" width="100" height="70" rx="4" fill="none" stroke="currentColor" stroke-width="1.2"/>
<text x="160" y="58" font-size="13" text-anchor="middle" fill="currentColor">Q1</text>
<text x="160" y="76" font-size="11" text-anchor="middle" fill="currentColor">Schutz / Trenner</text>
<line x1="210" y1="40" x2="270" y2="40" stroke="currentColor" stroke-width="1.5"/>
<line x1="210" y1="60" x2="270" y2="60" stroke="currentColor" stroke-width="1.5"/>
<line x1="210" y1="80" x2="270" y2="80" stroke="currentColor" stroke-width="1.5"/>
<rect x="270" y="25" width="150" height="70" rx="4" fill="none" stroke="#BA7517" stroke-width="2"/>
<text x="345" y="55" font-size="13" text-anchor="middle" fill="currentColor">Softstarter</text>
<text x="345" y="74" font-size="11" text-anchor="middle" fill="currentColor">Thyristoren antiparallel</text>
<line x1="420" y1="40" x2="500" y2="40" stroke="currentColor" stroke-width="1.5"/>
<line x1="420" y1="60" x2="500" y2="60" stroke="currentColor" stroke-width="1.5"/>
<line x1="420" y1="80" x2="500" y2="80" stroke="currentColor" stroke-width="1.5"/>
<circle cx="580" cy="60" r="34" fill="none" stroke="currentColor" stroke-width="1.5"/>
<text x="580" y="58" font-size="15" text-anchor="middle" fill="currentColor">M</text>
<text x="580" y="76" font-size="12" text-anchor="middle" fill="currentColor">3~</text>
<line x1="500" y1="40" x2="560" y2="40" stroke="currentColor" stroke-width="1.5"/>
<line x1="500" y1="60" x2="546" y2="60" stroke="currentColor" stroke-width="1.5"/>
<line x1="500" y1="80" x2="560" y2="80" stroke="currentColor" stroke-width="1.5"/>
<path d="M240 40 L240 120 L450 120 L450 40" fill="none" stroke="#1D9E75" stroke-width="1.5"/>
<rect x="320" y="108" width="50" height="24" rx="3" fill="none" stroke="#1D9E75" stroke-width="1.5"/>
<text x="345" y="125" font-size="12" text-anchor="middle" fill="currentColor">K1</text>
<text x="470" y="134" font-size="11" fill="currentColor">Bypass-Schütz (nach Hochlauf)</text>
</svg>

*Vereinfachtes einpoliges Prinzip, der Bypass ist je Phase vorhanden.*

### 5.5 Vor- und Nachteile

**Softstarter**

| Vorteile | Nachteile |
|---|---|
| begrenzt Anlaufstrom und Netzbelastung | **keine Drehzahlverstellung** im Betrieb |
| schont Mechanik (Riemen, Getriebe, Kupplung), stufenloser Hochlauf | Anlaufmoment sinkt mit U², schwierig bei Last im Anlauf |
| Sanftauslauf, vermeidet **Wasserschläge** | Oberschwingungen und Verlustwärme im Anlauf |
| günstiger und kleiner als ein FU | Bei häufigem Starten Thermik und Kühlung beachten |
| kaum Filter-/EMV-Aufwand | Bypass-Schütz und Wartung nötig |

**Frequenzumrichter**

| Vorteile | Nachteile |
|---|---|
| stufenlose Drehzahl und volles Moment ab kleinen Drehzahlen | höhere Kosten, größerer Platzbedarf |
| deutliche **Energieeinsparung** bei Pumpen und Lüftern (P ~ n³) | EMV-Probleme, Oberschwingungen, Netzrückwirkungen |
| Nahezu Nennstrom beim Anlauf, Positionieren, definiertes Bremsen | Motorbelastung (du/dt, Lagerströme), Leitungslänge begrenzt |
| Diagnose, Regelung, Sicherheitsfunktionen (STO) | Ableitstrom, RCD Typ B, aufwändigere Installation |

**Stern-Dreieck**

| Vorteile | Nachteile |
|---|---|
| robust, günstig, reine Schütztechnik | nur zwei Stufen, **Stromspitze beim Umschalten** |
| Anlaufstrom auf 1/3 begrenzt | Moment ebenfalls nur 1/3, nicht für Anlauf unter Last |
| keine Elektronik | Sechs Motorleitungen nötig, kein Sanftauslauf |

### 5.6 Entscheidungshilfe

```mermaid
flowchart TD
    A[Drehzahl im Betrieb verstellen?] -->|Ja| B[Frequenzumrichter]
    A -->|Nein| C[Anlauf unter hoher Last?]
    C -->|Ja| D[FU oder Direktanlauf mit starkem Netz]
    C -->|Nein| E[Sanfter Hoch-/Auslauf nötig?]
    E -->|Ja| F[Softstarter]
    E -->|Nein| G[Netz belastbar?]
    G -->|Ja| H[Direktanlauf]
    G -->|Nein| I[Stern-Dreieck]
```

---

## 6. Prüfungsfokus (Stichpunkte für spätere Karten)

- Aufbau eines FU und typische **Zwischenkreisspannung** (540 V DC bei 400 V Netz).
- Unterschied **U/f-Steuerung** und **Vektorregelung**, Wirkung von Boost, Eckfrequenz, Feldschwächung.
- Verlauf von **Moment und Leistung** über der Drehzahl, Grundstellbereich gegenüber Feldschwächbereich.
- **Motoranforderungen:** Schaltungsart, 87-Hz-Betrieb, Fremdlüfter, PTC, Isolation, Lagerströme.
- **Installation:** EMV (Schirmauflage 360°), RCD Typ B, **Ableitstrom über 3,5 mA**, verstärkter PE, Entladezeit, keine Isolationsmessung am angeschlossenen FU.
- **Anlaufverfahren:** Strom- und Momentenverhältnisse (Y-Δ: 1/3, Softstarter: M ~ U²).
- **Vor- und Nachteile** von Softstarter, Stern-Dreieck und FU für eine konkrete Anwendung begründen können (Pumpe, Förderband, Kran).
- **STO** und Zusammenhang mit Not-Halt/Stoppkategorien.

## 7. Offene Punkte vor dem Karteikarten-Bau

- Aktuelle Ausgaben prüfen: DIN EN 61800-3, DIN EN 61800-5-2, DIN VDE 0100-530 (RCD Typ B), DIN VDE 0100-540 (PE-Querschnitte), IEC 60034-25.
- Herstellerabhängige Werte (Entladezeit, maximale Leitungslänge, Derating) nicht als feste Zahlen in Karten übernehmen, sondern als "laut Herstellerangabe" formulieren.
- Keine Übernahme aus geschützten Prüfungs- und Lehrbuchquellen, nur eigenständige Formulierungen (siehe Workflow-Anleitung).
