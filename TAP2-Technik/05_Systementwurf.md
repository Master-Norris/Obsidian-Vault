---
tags: [TAP2, Systementwurf, GRAFCET, SPS, Sicherheit, Sensorik, Auslegung]
stand: 2026-11-30
---

# Systementwurf – Wissensdatenbank

Zurück zu [[00_Index-Systementwurf-FuSy]] · Rechenwerkzeuge/Formeln: [[04_Funktions-und-Systemanalyse]] (Abschnitt 10) · Antriebsauslegung: [[02_Frequenzumrichter-Antriebe]] · Mess- und Regelaufgaben: [[03_RI-Fliessbilder-Prozesstechnik]] · IP/Netz: [[01_Netzwerk-IP-Adressen]] · Busse: [[06_Bussysteme-Feldbus-Industrial-Ethernet]] · Schutz: [[07_Schutzeinrichtungen-Elektroschutz-Ex-IP]] · GRAFCET/SPS: [[08_SPS-Programmierung-GRAFCET]] · Pneumatik: [[09_Pneumatik-Hydraulik]] · Schütze/Stromlaufpläne: [[10_Schuetzsteuerungen-Stromlaufplaene]]

Kernauftrag laut Verordnung: **eine Änderung in einem Automatisierungssystem entwerfen** – Problem analysieren, Lösungskonzept entwickeln (unter Beachtung von Vorschriften, Wirtschaftlichkeit, Betriebsabläufen), Spezifikationen festlegen, Komponenten auswählen/konfigurieren/programmieren, Schaltungsunterlagen anpassen.

## 1 Vorgehen beim Entwurf

```mermaid
flowchart LR
    A["Anforderung<br/>(Lastenheft)"] --> B["Analyse<br/>Prozess, Schnittstellen,<br/>Vorschriften"]
    B --> C["Konzept<br/>Varianten bewerten"]
    C --> D["Spezifikation<br/>(Pflichtenheft)"]
    D --> E["Auswahl + Auslegung<br/>Hardware"]
    E --> F["Programmierung<br/>Konfiguration"]
    F --> G["Test / Inbetriebnahme"]
    G --> H["Dokumentation<br/>Übergabe"]
```

Bewertungskriterien für Lösungsvarianten (**Nutzwertanalyse**): Funktion, Kosten (Investition + Betrieb), Verfügbarkeit/Lieferbarkeit, Wartungsaufwand, Sicherheit/Normenkonformität, Umweltwirkung/Energiebedarf, Platzbedarf, Erweiterbarkeit, Know-how im Betrieb.

## 2 Ablaufsteuerungen: GRAFCET / Schrittkette
GRAFCET-Elemente, Umsetzung in SPS (SR-/Merkermethode, ST, FUP), Verzweigungen, Beispiele, bibliotheksfähige Bausteine: **[[08_SPS-Programmierung-GRAFCET]]**.

## 3 SPS-Programmentwurf

| Aufgabe | Hinweise |
|---|---|
| **Zuordnungsliste (Symboltabelle)** | Operand ↔ Symbol ↔ Betriebsmittel ↔ Kommentar; verständliche Namen, Präfix für Typ (z. B. `i`/`q`/`b`/`dp`/`rl`) |
| **HMI-Variablen** | Prozessvariablen im **Datenbaustein** (DB) für HMI: Soll-/Istwerte, Betriebsmeldungen, Störmeldung (Bool), Bedientasten; HMI-Variable ↔ SPS-Variable verbinden (Name, Datentyp REAL/INT/BOOL) |
| **Betriebsarten** | Hand/Einrichten/Automatik, Referenzfahrt, Reset, Quittierung |
| **Grundstellung & Anlaufverhalten** | definierte Ausgangsstellung nach Spannungswiederkehr (retentive/nicht retentive Merker) |
| **Störungs-/Alarmkonzept** | Alarmklassen, Meldungen, Quittieren, Verriegelungen |
| **Analogwertbearbeitung** | Skalieren (NORM_X/SCALE_X), Glätten (Mittelwert), Grenzwertüberwachung HH/H/L/LL, Drahtbruch (< 3,6 mA) |
| **Regelungen** | PID-Baustein (z. B. `PID_Compact`): Istwert, Sollwert, Stellwert; Parameter, Autotuning, Anti-Windup, Stellgrößenbegrenzung |
| **Datentypwahl** | Zählerwerte DINT/INT, Messwerte REAL, Temperatur INT (10-fach skaliert) oder REAL; auf Wertebereich achten |
| **Bausteinstruktur** | OB1 ruft FB/FC auf; Wiederverwendung (Motor-FB mit Instanz-DB) |
| **Flanken und Zeiten** | Zähler/Timer mit eindeutigen Instanzen |

### Analogregelung mit Zwischenspeichern
Beispiel: Temperatur `T_BR30` aus Analogkanal → in HMI-Variable kopieren (`MOVE`), Sollwert aus HMI in Regler; Freigabe durch Betriebszustand (Befüllen/Produktion). Namen sind frei wählbar, wichtig sind **Datentyp, Richtung (Lesen/Schreiben) und Einheit**.

## 4 Sensorik

| Sensor | Prinzip | Bemerkungen |
|---|---|---|
| **Induktiver Näherungsschalter** | Dämpfung eines HF-Schwingkreises durch Metall | Schaltabstand $s_n$ (Normmessplatte St37); Reduktionsfaktor (Cu 0,3 … Fe 1); bündig/nichtbündig einbaubar |
| **Kapazitiver** | Änderung Kapazität durch Material | auch Nichtmetalle/Füllstand durch Wand |
| **Optisch** | Einweg (Sender/Empfänger), Reflex (mit Reflektor), Taster (direkt) | Reichweite, Verschmutzung; Lichtschranke für Teilerkennung |
| **Magnetisch** (Reed, Hall) | Magnetfeld schaltet Kontakt/Halbleiter | Zylinder-Endlagenerkennung |
| **Ultraschall** | Laufzeit | Abstand/Füllstand, unabhängig von Farbe/Transparenz |
| **Induktiv/Resolver/Encoder** | Winkel-/Positionsmessung | inkremental (Zählen, Referenz) vs. absolut |
| **Druck** | piezoresistiv/DMS, piezoelektrisch | siehe [[03_RI-Fliessbilder-Prozesstechnik]] |
| **Temperatur** | Pt100, Thermoelement, NTC | siehe ebenda |
| **Durchfluss** | MID, Vortex, Coriolis | siehe ebenda |
| **Strömungswächter** | Grenzwert-Strömung | Ein-/Auslaufstrecken beachten |

Auswahlkriterien: Messbereich, Genauigkeit, Medium/Material, Umgebung (Temperatur, Druck, Staub, Feuchte, Ex), Schutzart, Einbaulage/Platz, Ausgangssignal (Schalt-/Analog-/Bus), Kosten, Normzulassung (ATEX, SIL).

**Dehnungsmessstreifen (DMS):** Widerstandsänderung $\dfrac{\Delta R}{R}=k\cdot\varepsilon$ ($k\approx2$); Viertel-/Halb-/Vollbrücke; Vollbrücke: höchste Empfindlichkeit, temperaturkompensiert; Viertelbrücke wird von Eigenerwärmung verfälscht → Wärme verformt DMS.

## 5 Aktorik

| Aktor | Auswahlkriterien |
|---|---|
| **Schütz/Relais** | Gebrauchskategorie (AC-1 ohmsch, **AC-3** Motoranlauf Käfigläufer, AC-4 Tippen/Gegenstrom), Bemessungsstrom, Spulenspannung (24 V DC/230 V AC), Lebensdauer; Freilaufdiode/Löschglied → [[10_Schuetzsteuerungen-Stromlaufplaene]] |
| **Motor/FU** | siehe [[02_Frequenzumrichter-Antriebe]] |
| **Ventile pneumatisch** | 3/2, 5/2, 5/3; Betätigung (elektrisch, pneumatisch); Durchflusswert; Spannung; Sicherheitsstellung → [[09_Pneumatik-Hydraulik]] |
| **Zylinder** | Kraft $F=p\cdot A\cdot\eta$, Hub, Dämpfung, Endlagenschalter; Kolbengeschwindigkeit $v=\dot V/A$ |
| **Regelventil** | Stellsignal 4…20 mA/0…10 V, Kennlinie linear/gleichprozentig, **Sicherheitsstellung FC/FO** |
| **Magnetventil** | direktgesteuert/servogesteuert, Leistung (W), Mindestdruck |
| **Schrittmotor/Servo** | Positionierung, Moment, Geber |
| **Heizung** | Halbleiterrelais (SSR) oder Leistungssteller, Temperaturbegrenzer (STB) |

Pneumatik-Beispiel: $d=63$ mm, $p=6$ bar: $A=3{,}117\cdot10^{-3}\ \text{m}^2$ → $F=6\cdot10^5\cdot3{,}117\cdot10^{-3}\cdot0{,}9\approx1683$ N (mit $\eta=0{,}9$). Weitere Rechnungen: [[09_Pneumatik-Hydraulik]].

## 6 Sicherheitstechnik im Entwurf

### 6.1 Ablauf
**Risikobeurteilung (DIN EN ISO 12100)** → Schutzmaßnahmen (1. inhärent sichere Konstruktion, 2. technische Schutzmaßnahmen, 3. Benutzerinformation) → Sicherheitsfunktionen festlegen → erforderliches **Performance Level (PL r)** bestimmen (Risikograph: Schwere S, Häufigkeit F, Vermeidbarkeit P) → Realisierung/Validierung nach **DIN EN ISO 13849-1/-2** (oder IEC 62061 mit SIL).

### 6.2 Performance Level

| PL | mittlere Wahrscheinlichkeit eines gefährlichen Ausfalls je Stunde $PFH_d$ | ≈ SIL |
|---|---|---|
| a | $\ge10^{-5}$ bis $<10^{-4}$ | – |
| b | $\ge3\cdot10^{-6}$ bis $<10^{-5}$ | 1 |
| c | $\ge10^{-6}$ bis $<3\cdot10^{-6}$ | 1 |
| d | $\ge10^{-7}$ bis $<10^{-6}$ | 2 |
| e | $\ge10^{-8}$ bis $<10^{-7}$ | 3 |

Einflussfaktoren: **Kategorie** (B, 1, 2, 3, 4 – Struktur: Einkanal, Zweikanal, Testung), **MTTF_d** (mittlere Zeit bis gefährlicher Ausfall), **DC** (Diagnosedeckungsgrad), **CCF** (Ausfälle gemeinsamer Ursache). **Kategorie B/1** = Einkanal, Fehler kann zum Verlust führen (Kat. 1: bewährte Bauteile und Prinzipien). **Kategorie 2** = Einkanal mit regelmäßigem Test. **Kategorie 3** = zweikanalig, ein Einzelfehler führt nicht zum Verlust der Sicherheitsfunktion, wird möglichst erkannt, **Fehleranhäufung** kann zum Verlust führen. **Kategorie 4** = zweikanalig, Einzelfehler wird bei oder vor der nächsten Anforderung erkannt, auch angehäufte Fehler führen nicht zum Verlust.

**Diagnosedeckungsgrad (DC)** nach EN ISO 13849-1: **keine** < 60 % · **niedrig** 60 % bis < 90 % · **mittel** 90 % bis < 99 % · **hoch** ≥ 99 %. **MTTF_d** je Kanal: niedrig 3 bis < 10 Jahre · mittel 10 bis < 30 Jahre · hoch 30 bis 100 Jahre.

**Welche Kategorie erreicht welchen PL (Kernaussagen):** Kat. B → höchstens PL b · Kat. 1 → höchstens PL c · Kat. 2 → höchstens PL d · **Kat. 3 → bis PL e** (nur mit hoher MTTF_d **und** mittlerem DC; mit niedrigem DC höchstens PL d) · **Kat. 4 → PL e** (DC hoch, MTTF_d hoch). Kat. 3 verlangt mindestens **niedrigen** DC (≥ 60 %) und bewährte Sicherheitsprinzipien. Die genaue Zuordnung entnimmt man in der Prüfung dem Balkendiagramm (Bild 5 der Norm) bzw. der Aufgabe; die Norm liegt in der 4. Ausgabe EN ISO 13849-1:2023 vor (Details: [[11_Rechtsstand-Normen]]).

### 6.3 Bausteine einer Sicherheitsfunktion (Eingang – Logik – Ausgang)

| Teil | Beispiele |
|---|---|
| Eingang | Not-Halt-Taster (zwangsöffnend), Schutztürschalter (mit/ohne Zuhaltung), **Lichtvorhang**, Laserscanner, Zweihandschaltung, Trittmatte |
| Logik | **Sicherheitsrelais/-schaltgerät** (fest verdrahtet, kategoriefähig), Sicherheitssteuerung (F-CPU, Safety PLC) |
| Ausgang | **zwangsgeführte Schütze** (Kontaktüberwachung), sichere Abschaltung am FU (**STO**), Ventile mit Rückmeldung |

**Merkmale solider Sicherheitsschaltungen:** Zweikanaligkeit · Ruhestromprinzip (Drahtbruch → sicherer Zustand) · **Querschlusserkennung** · **Rückführkreis** (Überwachung der Schütz-Öffner vor Wiedereinschaltung, Kontaktverschweißung erkennen) · Quittierung manuell/überwacht (**Wiederanlaufsperre**) · Teststaster/Testimpulse · Stoppkategorie passend zum Antrieb.

Sicherheitsrelais-Zuordnung: Not-Halt-Taster an Kanal S11/S12 + S21/S22 (zweikanalig), Rückführkreis über X1/X2, Freigabekontakte 13/14, 23/24 zu den Schützen (Einheit „Si_xx“, Überwachung z. B. Taktzeit/Zeitüberwachung der Rückmeldung per SPS).

### 6.4 Rechtsrahmen
- **Maschinenrichtlinie 2006/42/EG** wird durch die **EU-Maschinenverordnung (EU) 2023/1230** abgelöst, anwendbar ab **20.01.2027** (Übergang: bis dahin 2006/42/EG). Inhalte: u. a. Cybersicherheit/KI-relevante Sicherheitsbauteile, Konformitätsbewertung.
- **BetrSichV** + **TRBS 1111, 1115, 1201, 2131** für bestehende Arbeitsmittel, Prüfung durch zur Prüfung befähigte Personen.
- **DIN EN 60204-1** (VDE 0113-1) – elektrische Ausrüstung von Maschinen; **DGUV V3**.
- **IEC 62443** – Cybersicherheit in Automatisierungssystemen.

### 6.5 Stoppkategorien, Not-Halt und Not-Aus (DIN EN 60204-1, EN ISO 13850)

| Stoppkategorie | Ablauf | Beispiel |
|---|---|---|
| **0** | **sofortiges** Abschalten der Energie zu den Antriebselementen (ungesteuert, Antrieb trudelt aus) | Schütz fällt ab, STO am FU |
| **1** | **gesteuerter Stopp**: Antrieb bremst aktiv, Energie bleibt bis zum Stillstand, **dann** Abschalten | FU fährt Rampe, danach STO bzw. Schütz ab; Sicherheitsrelais mit verzögert abfallenden Kontakten |
| **2** | gesteuerter Stopp, Energie **bleibt** auch im Stillstand anliegend | Lageregelung hält Position |

| Einrichtung | Zweck | Wirkung |
|---|---|---|
| **Not-Halt** (Stopp im Notfall, EN ISO 13850) | gefährliche Bewegung/Gefahr schnell stoppen | **Stoppkategorie 0 oder 1**; Steuerspannung bleibt ggf. anliegend; Betätigung rastet ein, **Entriegeln allein darf nicht wieder anlaufen lassen** (Quittieren/Neustart nötig) |
| **Not-Aus** (Ausschalten im Notfall, EN 60204-1) | Gefahr durch **elektrischen Schlag oder Brand**: Energiezufuhr trennen | Trennen der Energie, **Stoppkategorie 0** (Kategorie 1 nur, wenn die Gefährdung eine verzögerte Abschaltung zulässt); Betätigung rastet ein |

Merke: **Not-Halt = Bewegung stoppen, Not-Aus = Energie trennen.** Betätigungselement beider: **roter Pilz auf gelbem Grund**, rastend, zwangsöffnender Öffner (Ruhestrom, drahtbruchsicher). Ein Not-Halt ersetzt keine **Schutzeinrichtung** (Schutztür, Lichtvorhang) und keine **Freischaltung** für Wartung (5 Sicherheitsregeln). Der erforderliche PL der Not-Halt-Funktion folgt aus der Risikobeurteilung; sie muss **in allen Betriebsarten** wirksam bleiben.

### 6.6 Sicherheitsrelais beurteilen (Eignungsaufgaben)

Normenstand beachten: Die EN 418 ist durch **EN ISO 13850** ersetzt, die EN 954-1 durch **EN ISO 13849-1** (Kategorien B, 1–4 gelten im Performance-Level-Konzept weiter). Alte Datenblätter in der Prüfung enthalten oft noch die alten Normnamen; Frage trotzdem sachlich beantworten. Abweichend von 6.5: Stoppkategorien stammen aus EN 60204-1 (Abschnitt 9.2.2).

| Frage | Prüfkriterium am Relais | Antwortmuster |
|---|---|---|
| Stoppkategorie **0** (sofort abschalten) | **unverzögerte** Freigabekontakte | ja, wenn Freigabepfade unverzögert abfallen |
| Stoppkategorie **1** (gesteuert stoppen, dann abschalten) | **verzögert abfallende** Freigabekontakte, Zeit einstellbar | ja, wenn eine Zeitstufe (z. B. 0,05…600 s) vorhanden ist |
| **Redundanter** Not-Halt-Kreis | **zwei Freigabepfade** und zweikanalige Ansteuerung | ja bei zwei Freigabepfaden und zweikanaligem Eingang |
| **Meldeleuchte** „Not-Halt aktiv“ | **Meldekontakt** (kein Freigabekontakt) | ja über den **Meldestrompfad**, nicht über Freigabepfade belasten |
| Maximale Kategorie | begrenzt durch **äußere Beschaltung** und Aufbau | nur mit zweikanaliger Beschaltung, Querschlusserkennung, Rückführkreis |

Stoppkategorie 2 (gesteuerter Stopp, Energie bleibt anliegend) ist nicht Aufgabe eines Sicherheitsrelais, sondern der Antriebsregelung (siehe 6.5). **PL e** verlangt Kategorie 4 oder Kategorie 3 mit hohem MTTF_d und mittlerem DC; Kategorie 3 mit niedrigem DC erreicht höchstens PL d. Drei Bedingungen für Kategorie 3 (Prüfungsfrage): (1) Sicherheitsfunktion bleibt bei **einem** Fehler erhalten, (2) **DC mindestens niedrig (≥ 60 %)**, (3) bewährte Sicherheitsprinzipien und Grundsätze. Ein Einzelfehler wird möglichst, aber nicht immer erkannt.

## 7 Dimensionierung (Auslegung) – Rechenwege

### 7.1 Leitung und Schutz

| Schritt | Regel |
|---|---|
| Betriebsstrom $I_B$ | $I_B=\dfrac{P}{\sqrt3\,U\cos\varphi\,\eta}$ (Motor), oder Summe der Verbraucher |
| Schutzorgan | $I_B\le I_n\le I_Z$ und $I_2\le1{,}45\cdot I_Z$ (Überlast; $I_Z$ Strombelastbarkeit nach Verlegeart, Häufung, Temperatur) |
| Kurzschluss | Ausschaltvermögen ≥ prospektiver Kurzschlussstrom; Abschaltbedingung $Z_S\cdot I_a\le U_0$ |
| Spannungsfall | $\Delta U\le3\ldots4\ \%$ (Formel in [[04_Funktions-und-Systemanalyse]]) |
| Querschnittswahl | Strombelastbarkeit **und** Spannungsfall **und** Kurzschlusswärme (Normen: DIN VDE 0100-430/-520, DIN VDE 0298-4) |
| Motorstromkreis | Kurzschlussschutz (Sicherung/MSS), Überlastschutz (MSS/Relais auf $I_N$), Schütz AC-3, ggf. Wartungsschalter |

### 7.2 Netzteil / 24-V-Versorgung
$I_{ges}=\sum I_{Verbraucher}$ · Reserve ≥ 20–30 % · Selektivität/Kurzschlussüberwachung (elektronische Sicherung) · bei PELV Netzteil mit sicherer Trennung (DIN EN 61558-2-16 / 60950).

Beispiel: SPS 0,6 A + 16 Eingänge á 10 mA + 8 Ausgänge á 0,25 A + 2 Magnetventile á 0,4 A = 0,6 + 0,16 + 2,0 + 0,8 = 3,56 A → Netzteil mit Reserve 25 %: $3{,}56\cdot1{,}25=4{,}45\ \text{A}$ → 5-A-Netzteil (bei geplanter Erweiterung 10 A).

### 7.3 Motor und Last
- Last-/Motorkennlinie überlagern: Motormoment (bei jeder Frequenz) muss das Lastmoment (z. B. Verdichter, Kolbenpumpe, Förderband) im gesamten **Drehzahlbereich** übersteigen; Beschleunigungsreserve beachten.
- Beispiel: Last $P=2{,}2$ kW bei 2800 min⁻¹ → $M=9549\cdot\dfrac{2{,}2}{2800}=7{,}5$ Nm; Anlaufmoment Last 2,5-fach → 18,8 Nm (Kennlinie: nötiges $M_A$ des Motors).
- Weiteres siehe [[02_Frequenzumrichter-Antriebe]].

### 7.4 Energie und Wirtschaftlichkeit

$$K_{Energie}=P\cdot t\cdot p_{kWh}\qquad \Delta K=(P_1-P_2)\,t\,p_{kWh}\qquad t_{Amortisation}=\frac{K_{Invest}}{\Delta K_{Jahr}}$$

Beispiel: Pumpe 5,5 kW, 6 000 h/Jahr, 0,30 €/kWh. FU senkt mittlere Leistung auf 60 % → Einsparung $0{,}4\cdot5{,}5\cdot6000\cdot0{,}30=3\,960\ \text{€/Jahr}$; Investition 2 800 € → $t_A=0{,}71$ Jahre (≈ 8,5 Monate).

Energieeffizienz-Maßnahmen: FU statt Drosselregelung, IE3-Motoren, Druckluftleckagen beheben, Standby-Abschaltung, Abwärmenutzung, Energiemanagement (ISO 50001), Lastspitzen managen.

## 8 Dokumentation und Anpassung der Schaltungsunterlagen

| Dokument | Inhalt/Norm |
|---|---|
| Stromlaufplan | Haupt-/Steuerstromkreise, Zuordnung, Klemmen, Kontaktspiegel (DIN EN 61082, Kennzeichnung DIN EN 81346) |
| Verdrahtungs-/Klemmenplan | Leitungsnummern, Klemmen |
| Zuordnungsliste (Adressliste) | E/A-Belegung |
| Aufbauplan/Layout | Schrank, Komponenten |
| Programmdokumentation | Struktur, Kommentare, Versionen |
| R&I, Fließbilder | Prozess |
| Prüfprotokolle | Inbetriebnahme, Isolationsmessungen, Funktionstest, **Sicherheitsfunktionstest** |
| Bedienungsanleitung/Wartungsplan | in der Landessprache; Konformitätserklärung/CE (Maschinenverordnung) |

**Änderung dokumentieren:** Änderungsstand/Revision, Datum, Name; Rot-Eintrag/Änderungsvermerk; Plan nach Umbau wieder aktualisieren; Datensicherung des SPS-Projekts (Offline-/Online-Vergleich).

## 9 Typische Aufgabenmuster Systementwurf (Checkliste)
- [ ] Schrittkette zeichnen oder in SR-/Merker-Netzwerke umsetzen (Parallel-/Alternativverzweigung)
- [ ] Zähler/Timer/Vergleicher für Mengen- und Zeitsteuerung programmieren
- [ ] HMI-Variablen im Datenbaustein anlegen (Datentyp, Richtung)
- [ ] Motor/Antrieb nach Typenschild und Kennlinie auswählen, Drehmoment und Leistung berechnen
- [ ] Motorschutz wählen (PTC = Motorvollschutz, Motorschutzschalter), Sicherung/Leitung bemessen
- [ ] Sicherheitsfunktion mit Sicherheitsrelais und Schützen überwachen
- [ ] Sensor auswählen und Anschluss (PNP/NPN) festlegen, Messbereich skalieren
- [ ] DMS-/Brückenschaltung berechnen
- [ ] Netzwerkadressen festlegen, Hostbereich prüfen (→ 01)
- [ ] R&I um zusätzliche Messstelle/Regelkreis ergänzen (→ 03)
- [ ] Wirtschaftlichkeit/Energieeinsparung berechnen
- [ ] Schaltplan (Stromlauf) ergänzen: Kontakte, Schütze, Klemmen, Betriebsmittelkennzeichen
