---
tags: [TAP2, Systementwurf, FuSy, Übersicht, Index]
stand: 2026-11-30
---

# TAP 2 – Übersicht: Systementwurf & Funktions- und Systemanalyse (FuSy)

> Elektroniker/-in für Automatisierungstechnik · IHK Köln (PAL-Aufgaben, IHK Region Stuttgart) · Winter 2026/27
> Fachwissen in eigenen Worten und mit eigenen Beispielzahlen, keine Aufgabentexte (die Prüfungsaufgaben sind urheberrechtlich geschützt, © IHK Region Stuttgart). Stoppkategorien, Not-Halt/Not-Aus und Sicherheitsrelais stehen in [[05_Systementwurf]] Abschnitt 6.

## 1 Dateien dieser Wissensdatenbank

Jedes Thema steht an **genau einer** Stelle; andere Dateien verweisen dorthin.

| Datei | Inhalt | Priorität |
|---|---|---|
| [[01_Netzwerk-IP-Adressen]] | MAC, IPv4, Subnetting, CIDR, Ports/Protokolle, Industrial Ethernet (Verkabelung, Topologien), IPv6, IT/OT-Sicherheit, Netzwerkdiagnose | sehr hoch (IP-Rechnung in jeder Prüfung) |
| [[02_Frequenzumrichter-Antriebe]] | ASM, Typenschild, Ökodesign, Anlaufverfahren, FU, U/f, Bremsen, PROFIdrive, Sanftstarter, Fehlanschluss | sehr hoch (Dauerbrenner) |
| [[03_RI-Fliessbilder-Prozesstechnik]] | R&I-Symbole, PCE-Stellen, Messtechnik (Durchfluss, Füllstand, Druck, Temperatur), Regelkreis, Regelungsarten, Wirkungsplan, Stellventile | hoch (Projekt 2) |
| [[04_Funktions-und-Systemanalyse]] | Fehlersuche, Analogtechnik (4–20 mA, 0…27648), Digitaltechnik, SPS-Diagnose, Schaltplan lesen, **Prüfen/Messen**, Fehlerfälle Drehstrom, Formelsammlung | Pflichtstoff FuSy |
| [[05_Systementwurf]] | Entwurfsvorgehen, SPS-Programmentwurf, Sensorik/Aktorik, **Sicherheitstechnik** (PL, Kategorien, Stopp, Not-Halt, Sicherheitsrelais), Dimensionierung, Wirtschaftlichkeit, Dokumentation | Pflichtstoff Systementwurf |
| [[06_Bussysteme-Feldbus-Industrial-Ethernet]] | AS-i, IO-Link, PROFIBUS DP/PA, PROFINET, CAN, Modbus, EtherCAT, KNX, HART, Stecker/Kabel, Terminierung | sehr hoch (jede Prüfung IO-Link/AS-i/PROFIBUS) |
| [[07_Schutzeinrichtungen-Elektroschutz-Ex-IP]] | Schutz gegen elektrischen Schlag (RCD, Isolationswächter), LS/Sicherung/Motorschutz, IP-Code, Ex-Schutz | sehr hoch |
| [[08_SPS-Programmierung-GRAFCET]] | GRAFCET, Schrittkette → SPS, ST-Beispiele, Timer/Zähler, bibliotheksfähige Bausteine | sehr hoch |
| [[09_Pneumatik-Hydraulik]] | Kraft/Geschwindigkeit/Luftverbrauch, Schaltzeichen, Elektropneumatik, Hydraulik, Fehlersuche | mittel–hoch |
| [[10_Schuetzsteuerungen-Stromlaufplaene]] | Selbsthaltung, Wenden, Stern-Dreieck, Verriegelung, Gebrauchskategorien, Schützauswahl, Fehlersuche | mittel–hoch |
| [[11_Rechtsstand-Normen]] | Normen- und Rechtsstand mit Prüfstatus, Checkliste vor der Prüfung | Pflicht (vor der Prüfung lesen) |

## 2 Prüfungsstruktur (Teil 2)

| Prüfungsbereich | Zeit | Gewicht in Teil 2 | Form |
|---|---|---|---|
| Arbeitsauftrag | Variante 1: 18 h + Fachgespräch ≤ 30 min · Variante 2: 14 h (davon 6 h Durchführung) + Fachgespräch ≤ 20 min | 50 % | betrieblicher Auftrag bzw. praktische Aufgabe |
| **Systementwurf** | max. 120 min | 20 % | schriftlich: Teil A gebunden, Teil B ungebunden (Projekt 1 **oder** 2) |
| **Funktions- und Systemanalyse** | max. 120 min | 20 % | schriftlich: Teil A gebunden, Teil B ungebunden (Projekt 1 **oder** 2) |
| WiSo | max. 60 min | 10 % | schriftlich |

- Rechtsgrundlage: **IndElAusbV § 18 „Teil 2 der Abschlussprüfung“** (Arbeitsauftrag, Systementwurf, FuSy, WiSo; Zeiten geprüft, Gewichtung laut Projektanleitung). Normenstand: [[11_Rechtsstand-Normen]].
- **Teil A (gebunden):** 28 Aufgaben, davon 25 zu bearbeiten (3 abwählbar, 8 nicht abwählbar). **Teil B (ungebunden):** je Projekt 8 Aufgabenteile (U1…U8); **Projekt 1 = Fertigung/Produktionsautomation, Projekt 2 = Verfahrenstechnik mit R&I.** Es wird eines gewählt, du kannst frei wählen, es wird nicht zugelost. Beide Projekte gleichwertig vorbereiten: Netzwerk, Antriebe, Analogtechnik, SPS, Schutz und Sicherheit kommen in beiden vor; **R&I, Regelungsarten, Durchfluss/Füllstand/pH, Stellventile** vor allem in Projekt 2; **Pneumatik, GRAFCET, Schützsteuerung, Sicherheitsrelais** vor allem in Projekt 1.
- Hilfsmittel (laut Auswertung): Formelsammlung, Tabellenbuch, nicht programmierbarer Taschenrechner.
- **Systementwurf**: *Änderung* in einem Automatisierungssystem entwerfen: Problem analysieren, Lösungskonzept entwickeln (Vorschriften, Wirtschaftlichkeit, Betriebsabläufe), Spezifikationen festlegen, Hard-/Software auswählen, konfigurieren, programmieren, Schaltungsunterlagen anpassen.
- **FuSy**: *Analysieren*: Dokumentation auswerten, Prüf-/Diagnoseverfahren wählen, funktionelle Zusammenhänge analysieren, Programme interpretieren, Signale an Schnittstellen zuordnen, **netzwerkspezifische Diagnosen** auswerten, Prozesszusammenhänge bewerten, Fehlerursachen bestimmen, **elektrische Schutzmaßnahmen beurteilen**.

## 3 Lehrplan-Mapping (Lernfelder)

Lehrplan **NRW** (Elektroniker/-in für Automatisierungstechnik, auf Basis des KMK-Rahmenlehrplans); die Aufgaben stellt die PAL der IHK Region Stuttgart. Zeitrichtwerte: LF 1–4 je 80 h; LF 5 80 h; LF 6 60 h; LF 7 80 h; LF 8 60 h; LF 9 100 h; LF 10 100 h; LF 11 80 h; LF 12 60 h; LF 13 80 h. Die Positionsnummern des Ausbildungsrahmenplans (Anlage 1/4 der IndElAusbV) wurden **nicht einzeln** geprüft; deshalb ist das Mapping nach Lernfeldern aufgebaut.

| Lernfeld (Jahr) | Inhalte (Stichworte laut Lehrplan) | Datei |
|---|---|---|
| LF 1–4 (1. Jahr): Systeme analysieren, Installationen, Steuerungen analysieren, Informationstechnische Systeme | Grundlagen Elektrotechnik, Installation, Steuerungs-Grundlagen, IT-Systeme/Netzwerke | [[01_Netzwerk-IP-Adressen]], [[04_Funktions-und-Systemanalyse]], [[10_Schuetzsteuerungen-Stromlaufplaene]] |
| **LF 5** Elektroenergieversorgung und Sicherheit von Betriebsmitteln gewährleisten (2.) | Schutzeinrichtungen, Schutzklassen und Schutzarten, Netzsysteme, Prüfprotokolle | [[07_Schutzeinrichtungen-Elektroschutz-Ex-IP]], [[04_Funktions-und-Systemanalyse]] |
| **LF 6** Anlagen analysieren und deren Sicherheit prüfen (2.) | Strom-/Pneumatik-/Hydraulikpläne, Messkette, Sensoren/Aktoren, Betriebsarten, Zweihand, berührungslos wirkende Schutzeinrichtungen, Redundanz | [[04_Funktions-und-Systemanalyse]], [[09_Pneumatik-Hydraulik]], [[05_Systementwurf]] (6) |
| **LF 7** Steuerungen für Anlagen programmieren und realisieren (2.) | SPS, Feldbus, digitale/analoge Signalverarbeitung, Schrittketten, Programmiersprachen, Datenformate | [[08_SPS-Programmierung-GRAFCET]], [[04_Funktions-und-Systemanalyse]] |
| **LF 8** Antriebssysteme auswählen und integrieren (2.) | Stromrichter, Servoventile, Drehzahl-/Lageregelung, Standardregler, Feldbus, Sensorik | [[02_Frequenzumrichter-Antriebe]], [[03_RI-Fliessbilder-Prozesstechnik]] |
| **LF 9** Steuerungs- und Kommunikationssysteme integrieren (3.) | Netzwerkkomponenten/Topologien, Adressierung, Bustechnik, Echtzeit, IT-Schutzziele, HMI | [[06_Bussysteme-Feldbus-Industrial-Ethernet]], [[01_Netzwerk-IP-Adressen]] |
| **LF 10** Automatisierungssysteme in Betrieb nehmen und übergeben (3.) | Diagnoseverfahren, Fehlermöglichkeitsanalyse, Sicherheitseinrichtungen, Prozessvisualisierung | [[04_Funktions-und-Systemanalyse]], [[05_Systementwurf]] |
| **LF 11** Automatisierungssysteme in Stand halten und optimieren (3.) | Verfügbarkeit, Selbst-/Ferndiagnose, Reglereinstellung, Prozessoptimierung | [[03_RI-Fliessbilder-Prozesstechnik]], [[04_Funktions-und-Systemanalyse]] |
| **LF 12** Automatisierungssysteme planen (4.) | Pflichtenheft, Wirtschaftlichkeit, Normen, Recycling, QM | [[05_Systementwurf]], [[11_Rechtsstand-Normen]] |
| **LF 13** Automatisierungssysteme realisieren (4.) | Implementierung, Funktionsprüfung, Prozessdaten, Fehlerbaum, Dokumentation | [[05_Systementwurf]], [[08_SPS-Programmierung-GRAFCET]] |

## 4 Themenhäufigkeit in den Prüfungen

**Zählmethode:** Stichwortzählung in der OCR der Aufgabenhefte (W21/22, W22/23, W23/24, S24, S25; Reihenfolge der Spalten wie in der Kopfzeile). Jede Zelle zählt **Treffer eines Oberbegriffs** (mehrere Stichwörter je Thema), nicht die Zahl der Aufgaben. Die Zahlen sind eine **grobe Gewichtung**, kein exakter Maßstab. Sie sind **nicht** mit den Einzelstichwort-Zählungen in [[06_Bussysteme-Feldbus-Industrial-Ethernet]] (Abschnitt 0, z. B. Abschlusswiderstand 18–24 je Prüfung) und [[07_Schutzeinrichtungen-Elektroschutz-Ex-IP]] (Abschnitt 0) vergleichbar: dort wird je Einzelstichwort gezählt, hier je Oberthema; deshalb kann „Bussysteme“ hier klein, dort groß ausfallen.

| Thema | FuSy W21 · W22 · W23 · S24 · S25 | Systementwurf W21 · W22 · W23 · S24 · S25 |
|---|---|---|
| Frequenzumrichter/Antrieb/Motor | 57 · 24 · 46 · 42 · 41 | 13 · 12 · 28 · 27 · 38 |
| Analogtechnik/Sensorik | 27 · 4 · 16 · 30 · 26 | 18 · 27 · 28 · 10 · 14 |
| Regelungstechnik | 15 · 12 · 9 · 31 · 17 | 22 · 23 · 37 · 22 · 2 |
| IP/Netzwerk | 7 · 10 · 10 · 7 · 1 | 0 · 1 · 0 · 0 · 4 |
| Bussysteme (PROFIBUS/PROFINET/IO-Link, Zählung Oberbegriff) | 11 · 6 · 5 · 1 · 16 | 0 · 2 · 3 · 2 · 1 |
| SPS-Programmierung/GRAFCET | 0 · 8 · 5 · 5 · 3 | 20 · 16 · 8 · 11 · 16 |
| Pneumatik/Hydraulik | 7 · 3 · 6 · 13 · 0 | 10 · 5 · 8 · 6 · 13 |
| Schutzmaßnahmen/Prüfen | 3 · 2 · 11 · 3 · 14 | 0 · 2 · 4 · 2 · 2 |
| R&I-Fließbild/Verfahrenstechnik | 2 · 1 · 0 · 6 · 0 | 1 · 2 · 0 · 5 · 2 |
| Schaltplan/Schütz/Klemmen | 6 · 4 · 1 · 2 · 0 | 1 · 1 · 1 · 1 · 9 |

**Fazit:** Antriebe/FU sind der klare Dauerbrenner, danach Analogtechnik, Regelungstechnik und SPS/Schrittketten. IP-Adressrechnung kam in jeder der fünf Prüfungen im Teil A und/oder B vor (Netz-/Broadcastadresse, Hostbereich, „kann Gerät X mit Gerät Y kommunizieren?“). R&I-Lesen taucht bei Projekt 2 (Verfahrenstechnik) auf und wird oft mit Durchfluss-/Druckberechnung kombiniert.

**Zusätzliche Auswertung (W20/21, S22, S23, Projekt 2 Verfahrenstechnik):** Regelungsarten und Wirkungsplan (3 von 3), Analogwerte 4–20 mA ↔ Temperatur ↔ Zahlenwert mit Übersteuerungsbereich (3 von 3), bibliotheksfähige Bausteine (3 von 3), Fehlerfälle Drehstrom/PEN-/N-Bruch (3 von 3), Sensorik Grenzstand/Ultraschall/MID (3 von 3), Sicherheitsrelais beurteilen (2 von 3), Sanftstarter/Taktfrequenz/Halbleiterschütz (2 von 3), Ex-Kategorie/IIA–IIC (2 von 3). Eingearbeitet in [[02_Frequenzumrichter-Antriebe]], [[03_RI-Fliessbilder-Prozesstechnik]], [[04_Funktions-und-Systemanalyse]], [[05_Systementwurf]], [[07_Schutzeinrichtungen-Elektroschutz-Ex-IP]] und [[08_SPS-Programmierung-GRAFCET]].

## 5 Typische Aufgabenmuster (aus den Prüfungen abgeleitet)

```mermaid
mindmap
  root((Teil B))
    Rechnen
      Leistung Wirkungsgrad Energie
      Drehmoment aus P und n
      Volumenstrom aus d und v
      Skalierung 0 bis 27648
      Auflösung ADC
      Subnetz Netz Broadcast Hosts
    Ablesen
      Typenschild
      Kennlinie Motor Verdichter
      R&I Legende
      Parameterliste FU
      Moduldiagnose LEDs
    Programmieren
      Schrittkette zu SR Netzwerken
      Zähler Timer
      HMI Variablen
      Sicherheitsrelais Überwachung
    Begründen
      Vorteile FU gegen Sanftstarter
      Reglerwahl P PI PID
      Sensorwahl
      Fehlerursachen im Regelkreis
```

## 6 Lernplan-Vorschlag (Winter 2026/27)

| Block | Schwerpunkt | Dateien |
|---|---|---|
| 1 | Rechenwerkzeuge: Leistung, Drehmoment, Skalierung, Subnetting | 01, 02, 04 (Abschnitte 2, 10) |
| 2 | Antriebe vollständig (Typenschild, Anlaufarten, FU, PROFIdrive) | 02, 10 (Stern-Dreieck) |
| 3 | Schutz und Prüfen: RCD, Motorschutz, LS, IP, Messen, Fehlerfälle | 07, 04 (Abschnitte 7, 12) |
| 4 | Bus und Netzwerk: IO-Link, AS-i, PROFIBUS, PROFINET, Diagnose | 06, 01 |
| 5 | SPS/GRAFCET, Schützsteuerungen, Pneumatik (Projekt 1) | 08, 10, 09 |
| 6 | Regelung, R&I, Messtechnik (Projekt 2) | 03 |
| 7 | Sicherheitstechnik, Auslegung, Wirtschaftlichkeit | 05 |
| 8 | **Altprüfungen unter Zeit** (120 min), eine Prüfung je Projekt, danach Normenstand prüfen | alle, 11 |

## 7 Prüfungstaktik

- **Teil A:** Aufgaben sofort lösbar zuerst; die 3 abwählbaren Aufgaben gezielt bei den schwächsten Themen streichen (8 sind nicht abwählbar). Multiple-Choice-Aussagen einzeln als richtig/falsch prüfen.
- **Teil B:** Projekt **zu Beginn** wählen und beim Überfliegen beider Projekte die Aufgabenteile U1…U8 zählen, die du sicher lösen kannst. Nicht wechseln, wenn die Zeit knapp wird.
- **Zeit:** Minuten je Punkt grob ausrechnen (Gesamtminuten ÷ Gesamtpunkte) und danach takten; bei Rechenaufgaben **Formel, Einsetzen, Ergebnis mit Einheit** hinschreiben, Teilpunkte entstehen am Rechenweg.
- **Legende und Datenblätter** zuerst lesen (PCE-Legende, Typenschild, Kennlinie, Stationsansicht).
- **Begründungen** immer auf Sicherheit, Wirtschaftlichkeit oder Normen beziehen („Ruhestromprinzip, weil Drahtbruch sicher“).
- Einheiten, Zehnerpotenzen und Plausibilität prüfen (Strom einer 4-kW-Maschine ≈ 8 A, Drehmoment $M=9549\cdot P/n$).

## 8 Normen- und Rechtsstand

Siehe **[[11_Rechtsstand-Normen]]** (mit Prüfstatus je Eintrag und Checkliste vor der Prüfung). Wichtigste Punkte: Maschinenverordnung (EU) 2023/1230 ab 20.01.2027, DIN EN 60204-1 (VDE 0113-1):2026-06, EN ISO 13849-1:2023, Ex-Prüffristen 6/3/1 Jahre (BetrSichV Anhang 2 Abschnitt 3), IEC 61131-3:2025, Ökodesign IE3/IE4.
