---
tags: [TAP2, Bussysteme, Feldbus, ASi, PROFIBUS, PROFINET, IO-Link, CAN, Modbus, FuSy, Systementwurf]
stand: 2026-11-30
---

# Bussysteme: Feldbus und Industrial Ethernet (Merkmale, Stecker, Kabel, Prüfungswissen)

Zurück zu [[00_Index-Systementwurf-FuSy]] · IP-Adressen, Subnetting, Ports, Switch/Router, IT-Sicherheit: [[01_Netzwerk-IP-Adressen]] · FU-Ansteuerung per Bus (PROFIdrive): [[02_Frequenzumrichter-Antriebe]] · Diagnose allgemein: [[04_Funktions-und-Systemanalyse]] · PROFIBUS PA im Ex-Bereich: [[07_Schutzeinrichtungen-Elektroschutz-Ex-IP]] (Teil D)

## 0 Was in den letzten fünf Prüfungen gefragt wurde (Themenradar)

Treffer pro Stichwort in W21/22 · W22/23 · W23/24 · S24 · S25 (grobe OCR-Zählung):

| Thema | Treffer | Schwerpunkt der Fragen |
|---|---|---|
| Abschlusswiderstand/Terminierung | 18 · 24 · 19 · 22 · 19 (auch Elektrotechnik-Kontexte) | wo, wie viele, warum, Wert |
| PROFIBUS | 3 · 5 · 0 · 1 · 12 | DP vs. PA, Länge/Baudrate, Repeater, Topologie, Segment, Adresse, Token/Telegramm |
| AS-Interface | 0 · 1 · 0 · 5 · 11 | gelbe Profilleitung, Netzteil, Zugriffsverfahren, Spannung, Slave-Adresse, Datenzuordnung |
| IO-Link | 2 · 2 · 2 · 2 · 2 | **jede Prüfung**: Vorteile ggü. Analogsensor, Normierung, keine IP-Adressierung, Master/Device |
| PROFINET | 6 · 2 · 2 · 3 · 0 | RJ45, Unterschied zu PROFIBUS, IP/Gerätename, Anbindung dezentrale Peripherie |
| Repeater / Gateway / Master-Slave / Multimaster | – | Begriffe, Aufgabe im Bussystem |
| CAN / Modbus / EtherCAT | 0 | nicht direkt abgefragt, nur Allgemeinwissen („Multimaster-Feldbus“) |

**Reihenfolge fürs Lernen:** IO-Link → AS-i → PROFIBUS (DP/PA) → PROFINET → Begriffe (Repeater, Terminator, Gateway, Token) → CAN/Modbus (Basis).

## 1 Einordnung

```mermaid
flowchart TB
    L["Leitebene / Büro-IT<br/>Ethernet, OPC UA, MQTT"] --> S["Steuerungsebene<br/>PROFINET · EtherNet/IP · Modbus TCP · EtherCAT"]
    S --> F["Feldebene<br/>PROFIBUS DP/PA · PROFINET · CANopen · Modbus RTU"]
    F --> A["Sensor-/Aktorebene<br/>AS-Interface · IO-Link · digitale/analoge I/O"]
```

**Warum Bussysteme?** Weniger Leitungen und Klemmen, schnellere Inbetriebnahme, einfache Erweiterung, digitale (störsichere) Übertragung in Telegrammen, Diagnose und Parametrierung bis zum Feldgerät, mehrere Teilnehmer an einem Kabel. Daten werden **digital in Telegrammen** übertragen; Sensoren **und** Aktoren können angeschlossen werden.

### 1.1 IP-basiert oder nicht?

| Bus | IP-basiert? | Adressierung |
|---|---|---|
| AS-Interface | nein | Slave-Adresse 0…31 (A/B) |
| IO-Link | **nein** | Port am Master (kein IP, keine Adresse am Device) |
| PROFIBUS DP/PA | nein | Teilnehmeradresse 0…126 |
| CAN/CANopen | nein | Identifier (11 Bit) / Node-ID 1…127 |
| Modbus RTU | nein | Slave-Adresse 1…247 |
| **PROFINET** | zyklische RT-Daten **ohne IP** (Ethernet-Frame, EtherType 0x8892); Engineering/azyklisch/Diagnose über IP | MAC · **Gerätename** · IP |
| EtherCAT | nein (Ethernet-Frame, EtherType 0x88A4) | Position/Adresse im Ring |
| Modbus TCP · EtherNet/IP · OPC UA · MQTT | **ja** | IP + Port |
| KNX | nein | physikalische/Gruppenadresse |

Merke: **RJ45-Schnittstelle** = Ethernet-basiert (PROFINET, EtherNet/IP, Modbus TCP, EtherCAT …).

### 1.2 Übersicht Kenndaten

| Bus | Medium | Rate | Teilnehmer | max. Länge | Zugriff | Ebene |
|---|---|---|---|---|---|---|
| **AS-i** | 2-adrige ungeschirmte Profilleitung (Daten + Energie) | 167 kbit/s | 31 (V2.0) / 62 (V2.1/V3, A/B) | 100 m (300 m mit Repeater/Extender) | Master-Slave **zyklisches Polling** | Sensor/Aktor |
| **IO-Link** | 3-/5-adrig ungeschirmt, Punkt-zu-Punkt | 4,8 / 38,4 / 230,4 kbit/s | 1 Device je Port | **20 m** | Master-Slave | Sensor/Aktor |
| **PROFIBUS DP** | RS-485, geschirmt verdrillt (violett) | 9,6 kbit/s … 12 Mbit/s | 32 je Segment, ≤ 126 gesamt | 1200 m … 100 m (je Baudrate) | Token-Passing (Master) + Master-Slave | Feld |
| **PROFIBUS PA** | MBP, blau, bus-gespeist | 31,25 kbit/s | ≤ 32 je Segment (Ex weniger) | 1900 m | wie DP (über Koppler) | Feld, **Ex** |
| **PROFINET** | Ethernet (Cu 100 m / LWL) | 100 Mbit/s, 1 Gbit/s | praktisch beliebig viele | 100 m je Segment (Cu) | Switched Ethernet, RT/IRT | Steuerung/Feld |
| **CANopen** | 2-adrig verdrillt, 120 Ω | 10 kbit/s … 1 Mbit/s | ≤ 127 | 5 km … 25 m | **Multimaster, CSMA/CR** | Feld/Maschine |
| **Modbus RTU** | RS-485 (2/4-Draht), RS-232 | 1,2 … 115,2 kbit/s | ≤ 247 (Slave-Adr.) | 1200 m | Master-Slave | Feld |
| **Modbus TCP** | Ethernet | 10/100 Mbit/s | – | 100 m je Segment | Client-Server (TCP 502) | Steuerung |
| **EtherCAT** | Ethernet, Summenrahmen | 100 Mbit/s | ≤ 65 535 | 100 m zwischen Teilnehmern | Master + Slaves „on the fly“ | Motion/Feld |
| **KNX TP** | 2-adrig, grüner Mantel | 9,6 kbit/s | 64 je Linie | 1000 m | CSMA/CA | Gebäude |

## 2 AS-Interface (AS-i) – Aktor-Sensor-Interface

**Zweck:** Sensoren/Aktoren der untersten Ebene (Endschalter, Näherungsschalter, Ventile, Meldeleuchten, Taster) mit **einem** Kabel anbinden, das **Daten und Energie** überträgt.

### 2.1 Aufbau und Merkmale
- **Single-Master** (Master = SPS-Kommunikationsbaugruppe/Gateway) + bis zu 31 (V2.0) bzw. **62 Slaves (V2.1/V3, A/B-Adressen 1A…31A, 1B…31B)**; Adresse 0 = Auslieferungszustand (noch nicht vergeben).
- Pro Standard-Slave **4 Bit Eingänge + 4 Bit Ausgänge**: V2.0: 31 · 4 = 124 E / 124 A; V2.1: 248 E / 186 A (A/B-Slaves 3 Ausgangsbits).
- **Zykluszeit:** ≤ 5 ms (bis 31 Slaves), ≤ 10 ms (bis 62 Slaves) – deterministisch.
- **Buszugriffsverfahren: Master-Slave mit zyklischem Polling.** Der Master fragt die Slaves nacheinander ab (Aufruf mit Adresse und Ausgangsdaten), der angesprochene Slave antwortet innerhalb einer Pause mit seinen Eingangsdaten (Telegrammaustausch Aufruf – Antwortpause – Antwort). Slaves senden nie von sich aus. Modulation: Alternierende Pulsmodulation (APM), Strom-/Spannungsimpulse auf der Gleichspannung.
- **Topologie frei:** Linie, Stern, Baum, Stichleitung; **kein Abschlusswiderstand**.
- **Länge:** max. **100 m** gesamt (Summe aller Zweige); bis **300 m** mit Repeater/Extender.
- **Spannung:** AS-i-Netzteil ≈ **30 V DC** (Bereich 26,5…31,6 V am Master/Netzteil; Slave-Betrieb ca. **18,5…31,6 V**). Hilfsenergie für Aktoren über eigene Leitung (**AUX 24 V DC**).
- **Kein** normales 24-V-Netzteil verwenden!

### 2.2 AS-i-Netzteil (zwei Aufgaben – häufig gefragt)
1. **Energieversorgung** der Slaves (und der angeschlossenen Sensoren, ca. 30 V DC, Strom z. B. 2,4/4/8 A).
2. **Datenentkopplung:** Induktivität/Drossel trennt den Datenkanal vom Netzteil-Innenwiderstand, damit die hochfrequenten Datenimpulse nicht kurzgeschlossen werden; zusätzlich Symmetrierung, Überwachung.

### 2.3 Kabel und Anschlusstechnik

| Eigenschaft | Wert |
|---|---|
| **Profilleitung (gelb)** | **ungeschirmte Zweidrahtleitung ohne PE** (2 × 1,5 mm², Adern braun = AS-i +, blau = AS-i −), Gummi/TPE-Profil mit **Trapezform → verpolungssicher** |
| **Schwarze Profilleitung** | **AUX 24 V DC** (Hilfsenergie Aktoren), gleiches Profil, andere Farbe |
| Rote Profilleitung | **230 V AC**-Hilfsenergie (nicht verwechseln, nicht mit gelb mischen) |
| **Durchdringungstechnik** | Slave/Modul wird **an beliebiger Stelle** auf die Leitung gedrückt, Kontaktdorne **durchstechen die Isolation**, Leitung schließt sich selbst wieder (Gummiprofil); **keine Auftrennung**, keine Klemmen |
| **FK-Unterteil** (Flachkabel-Unterteil) | Anschlusssockel für Module: nimmt Flachkabel auf, **verpolungssicher**, Oberteil (Modul) aufsteckbar |
| Rundkabel | M12-Steckverbinder (auch **M12 für AS-i**), ungeschirmt, bei kurzen Abgängen |
| Sensoranschluss am Modul | M12 A-codiert (4-/5-pol) oder M8 |
| Adressierung | Handadressiergerät oder Adressierung durch Master; Adresse im Slave gespeichert (Austausch ohne Neuadressierung durch „Automatische Adressierung“ im Master möglich) |

**Zuordnung im SPS-Prozessabbild:** Jeder Slave belegt ein **Nibble (4 Bit)**; die Slave-Adresse bestimmt die Position im E/A-Bereich ab der **Anfangsadresse des Masters** (z. B. Master beginnt bei Byte 18 → Slave 1 und 2 im ersten Byte usw.). Genaue Reihenfolge der Nibbles steht in der Herstelleranleitung (in der Prüfung der Anlage zu entnehmen).

**AS-i Safety at Work:** sichere Signale (Not-Halt, Lichtgitter) auf demselben gelben Kabel, Sicherheitsmonitor (bis SIL 3/PL e).

### 2.4 Prüfwissen kompakt
- Nenne zwei Vorteile von AS-i: wenig Verdrahtung, schnelle Montage durch Durchdringungstechnik, flexible Topologie, auch Aktoren/Meldeleuchten, einfache Austauschbarkeit, Diagnose.
- Mechanischer Aufbau der Leitung: gelbes **Profilleitung**, trapezförmiger Querschnitt (Verpolschutz), zwei Adern ohne Schirm/PE, selbstheilende Mantelrückstellung.
- Wann verwenden? Bei vielen binären Sensoren/Aktoren in einer Anlage mit geringen Datenmengen.

## 3 IO-Link (IEC 61131-9, SDCI)

**Punkt-zu-Punkt-Verbindung** zwischen **IO-Link-Master** und **IO-Link-Device** (Sensor/Aktor). Kein Bus im klassischen Sinn, aber Feldbus-unabhängig; der Master wird per PROFINET/PROFIBUS/EtherNet/IP etc. an die SPS angeschlossen.

### 3.1 Merkmale

| Merkmal | Wert |
|---|---|
| Leitung | **max. 20 m**, **ungeschirmt**, 3-adrig (Class A) oder 5-adrig (Class B) |
| Baudraten | COM1 4,8 kbit/s · COM2 38,4 kbit/s · **COM3 230,4 kbit/s** |
| Zykluszeit | ab ≈ 400 µs (je nach Datenmenge/Baudrate) |
| Betriebsarten | **IO-Link-Mode** (Kommunikation) oder **SIO-Mode** (Standard-I/O, einfaches Schaltsignal) → abwärtskompatibel zu Standardsensoren |
| Daten | **Prozessdaten** (zyklisch, bis 32 Byte), **Servicedaten/Parameter** (azyklisch, ISDU), **Ereignisse** (Events/Diagnose) |
| Beschreibung | **IODD** (IO Device Description, XML) – Gerätebeschreibung, Parameter, Auflösung, Einheit |
| Standardisiert | **elektrische Anschlussdaten (Steckverbinder, Pegel 24 V)** und das **Kommunikationsprotokoll** |
| Adressierung | **nicht über IP**; Gerät wird über den **Port des Masters** identifiziert |

### 3.2 Steckverbinder und Aderbelegung (M12 A-codiert, Pin-Zählung am Stecker)

| Pin | Name | Aderfarbe | Funktion |
|---|---|---|---|
| 1 | **L+** | braun (BN) | +24 V DC Versorgung |
| 2 | I/Q | weiß (WH) | Zusatz-Digital-Ein/Ausgang (Class A: frei/Zusatzsignal) bzw. 2. Schaltausgang |
| 3 | **L−** | blau (BU) | 0 V (Masse) |
| 4 | **C/Q** | schwarz (BK) | **Kommunikation (IO-Link) / Schaltausgang (SIO)** |
| 5 | – | grau (GY) | **nur Class B:** zusätzliche Versorgung der Aktoren (24 V/0 V) |

**Port Class A:** 3 Leiter + 2 Zusatz (4-/5-pol), Sensorversorgung bis ≈ 200 mA. **Port Class B:** 5-polig, separate Aktorversorgung über Pin 2/5.
Auch M8, M5-Stecker sind verbreitet.

### 3.3 Vorteile gegenüber analogen Sensoren (Prüfungsfrage!)
- **Digitale Messwertübertragung:** Messwert wird **als Datenwort** übertragen – **keine Skalierung, keine Normierung, keine AD-Wandlung/Drift/Störung** (Analog 0…10 V/4…20 mA sind normiert, aber Messbereich/Auflösung müssen in der SPS skaliert werden). Das Datenwort liefert direkt das Messergebnis in technischer Einheit.
- **Einheitliche Verdrahtung** (immer 3 Leiter), ungeschirmte Standardleitung.
- **Zentrale Parametrierung und Diagnose**; Fernparametrierung ohne Anlagenstillstand; **Austausch ohne Neuparametrierung** (Parameterserver im Master).
- Schnellere Inbetriebnahme/Projektierung (IODD), reproduzierbare Einstellungen; Zusatzinformationen (Temperatur, Schaltspielzähler, Ereignisse).
- Leitungsbruch-/Kurzschlussdiagnose.

### 3.4 Beispiel Datenworte
Füllstandsensor liefert **14-Bit-Prozesswert** (Offset 2 Bit, Einheit %) + 2 Schaltausgänge (OUT1, OUT2, je 1 Bit) → 16 Bit Prozessdaten. Auf SPS: Datenwort auslesen, Bits maskieren (z. B. Shift), in REAL umrechnen, Schaltbits als BOOL.

## 4 PROFIBUS (IEC 61158 / 61784, EN 50170)

Zwei Varianten auf gleichem Protokollkern:

| Merkmal | **PROFIBUS DP** (Dezentrale Peripherie) | **PROFIBUS PA** (Prozessautomatisierung) |
|---|---|---|
| Einsatz | Fertigung/Fabrik, schnelle I/O, Antriebe | **Verfahrens-/Prozesstechnik, Ex-Bereich** (eigensicher) |
| Physik | **RS-485** | **MBP** (Manchester Bus Powered), Stromschleife |
| Rate | 9,6 kbit/s … **12 Mbit/s** | **31,25 kbit/s** |
| Speisung | getrennte Versorgung am Gerät (24 V) | **Versorgung über das Buskabel** (9…32 V, bei Ex: begrenzt) |
| **Ex-Bereich** | **nicht** eigensicher (nur mit besonderen Maßnahmen) | **ja**, eigensicher (Ex i, FISCO-Modell) |
| Kabelfarbe | **violett** | **blau** (Ex i) |
| Verbindung DP ↔ PA | **Segmentkoppler / DP/PA-Link** (Gateway) | |
| Teilnehmer/Segment | 32 | bis 32 (Ex wegen Speiseleistung nur ≈ 10) |
| Länge | 1200 m bei ≤ 93,75 kbit/s … 100 m bei 12 Mbit/s | bis **1900 m** |

### 4.1 Länge/Baudrate (RS-485, Kabeltyp A, je Segment)

| Baudrate | max. Länge je Segment |
|---|---|
| 9,6 · 19,2 · 45,45 · 93,75 kbit/s | **1200 m** |
| 187,5 kbit/s | 1000 m |
| 500 kbit/s | 400 m |
| 1,5 Mbit/s | **200 m** |
| 3 · 6 · 12 Mbit/s | **100 m** |

Merke: **Je höher die Baudrate, desto kürzer das Segment.** Bitzeit $t_{Bit}=1/f_{Baud}$: bei 1,5 Mbit/s $=0{,}667\ \mu s$, ein UART-Zeichen (11 Bit) $=7{,}3\ \mu s$.

### 4.2 Teilnehmer und Zugriff
- Adressbereich **0…126** (126 = Auslieferungszustand/Inbetriebnahme, 127 = Broadcast).
- **Master-Slave** (Slaves = einfache Teilnehmer wie I/O, Antriebe; antworten nur auf Anfrage) + **Token-Passing** zwischen mehreren **Mastern** (Hybridverfahren). Das **Token-Telegramm** erteilt **Sendeberechtigung** (nicht Empfangsberechtigung, nicht Adressierung, nicht Kollisionserkennung).
- **Adresse einstellen:** DIP-/Drehschalter am Gerät (Bitwertigkeit 1,2,4,8,16,32,64 – Summe der gesetzten Schalter) oder per Software/Engineering-Tool. Beispiel: Schalter 2, 8, 32 gesetzt → Adresse $2+8+32=42$.
- **Segment:** max. **32 Teilnehmer** (Repeater zählen in beiden Segmenten mit). Mit **Repeatern** (RS-485-Repeater) können mehrere Segmente bis max. **126 Teilnehmer** gekoppelt werden (je Repeater +1 Segment, Kaskadierung begrenzt, ca. 9); jedes Segment benötigt **eigene Terminierung**.
- **Beispiel:** Zwei Segmente mit je 32 Anschlüssen, verbunden durch **einen** Repeater. Der Repeater belegt in **jedem** der beiden Segmente einen Anschluss → $2\cdot32-2=62$ Teilnehmer (ohne Repeater). Jedes Segment hat eigene Terminierung.

### 4.3 Verkabelung und Stecker

| Eigenschaft | Wert |
|---|---|
| Kabel Typ A | verdrillt, **geschirmt**, **Wellenwiderstand 150 Ω** (135…165 Ω), Kapazität ≤ 30 pF/m, Querschnitt 0,34 mm² (AWG 22), Schleifenwiderstand ≤ 110 Ω/km |
| Aderfarben | **A = grün** (RxD/TxD-N), **B = rot** (RxD/TxD-P) |
| Mantel | **violett** (DP), **blau** (PA, Ex i) |
| Schirm | beidseitig, **großflächig (360°)** auf PE/Schirmschiene |
| Stecker (Schaltraum) | **Sub-D 9-polig**; Pin 3 = B (RxD/TxD-P, rot), Pin 8 = A (RxD/TxD-N, grün), Pin 5 = DGND, Pin 6 = VP (+5 V), Pin 1 = Schirm (optional) |
| Stecker (Feld, IP67) | **M12, B-codiert**, 5-polig (Pin 1 VP, 2 A, 3 DGND, 4 B, 5 Schirm) |
| Abschluss | im Stecker schaltbar **ON/OFF**; „ON“ = Abschlusswiderstand aktiv, **abgehende Leitung wird abgetrennt** (Stecker ist dann Endpunkt) |
| Programmiergeräte-Buchse | zusätzlicher Anschluss am Stecker für Engineering-PC |

### 4.4 Terminierung (Abschlusswiderstand)
- **Zwei** Abschlusswiderstände je Segment: am **Anfang und Ende** der Leitung (Linie), nicht in der Mitte.
- Aufbau: **390 Ω** (Pull-up an VP/+5 V) – **220 Ω** (zwischen A und B) – **390 Ω** (Pull-down an DGND) → definierter Ruhepegel, Wellenanpassung gegen **Reflexionen**.
- Nur **eingeschaltet, wenn das Gerät am Ende** steht; Gerät mit Abschluss muss **eingeschaltet** (Spannung VP) sein.
- Ersatzmessung (spannungslos, Leitung ohne Stecker an den Enden): zwischen A und B ≈ **110 Ω** (zwei 220 Ω parallel).
- **Terminator** = Abschlusswiderstand zur Vermeidung störender **Reflexionen** auf der Leitung.

### 4.5 Topologien
- **Linie** (Standard, Daisy-Chain) · **Baum** (mit Repeatern) · **Stern** (nur mit Hub/Repeater; Stichleitungen vermeiden). Bei ≥ 1,5 Mbit/s **keine Stichleitungen**.

### 4.6 Typische Fehler und Maßnahmen

| Problem | Ursache | Maßnahme |
|---|---|---|
| Teilnehmer nicht erreichbar | Adresse doppelt/falsch, Stecker ON/OFF falsch | Adressen prüfen, Terminierung prüfen |
| Sporadische Ausfälle | fehlende/zu viele Abschlüsse, Schirm nicht aufgelegt, EMV, Leitung nahe Leistungsleitungen | Terminierung (2 Stück), Schirmung, Abstand |
| Länge überschritten (z. B. 1,5 Mbit/s auf > 200 m) | zu lange Leitung | Baudrate senken, **Repeater** einsetzen, LWL |
| Zu viele Teilnehmer | > 32 je Segment | **Repeater** einbauen |
| Bus ausgefallen | Kurzschluss A/B, Leitungsbruch | Messung, Kabelprüfung (Busanalyse) |

## 5 PROFINET (IEC 61158/61784-2)

Ethernet-basiert (**IEEE 802.3**), Controller – Device – Supervisor.

| Merkmal | Wert |
|---|---|
| Rate | 100 Mbit/s full duplex (Standard), 1 Gbit/s |
| Teilnehmer | IO-Controller (SPS), **IO-Devices** (I/O, FU, Ventilinsel), IO-Supervisor (Engineering-PC) |
| Verfahren | **RT** (Real Time, Frames mit Priorität, 1…10 ms), **IRT** (isochron, Zeitschlitze, < 1 ms, Antriebs-/Motion) |
| Adressierung | **Gerätename (NameOfStation)** · **IP-Adresse + Maske** · **MAC**; Zuweisung per **DCP** („Gerät taufen“) |
| Topologie | Stern, Linie, Baum, **Ring (MRP)**; Switch im Gerät (2-Port) |
| Diagnose | Alarme, Kanaldiagnose, LLDP-Topologie, SNMP |
| Sicherheit | **PROFIsafe** (sichere Signale auf demselben Netz) |

### 5.1 Kabel und Stecker

| Eigenschaft | Wert |
|---|---|
| Kabel | **Cat5e**, 4-adrig (2 Paare), **grüner Mantel** (PROFINET), Wellenwiderstand 100 Ω |
| Typen | **Typ A** (fest verlegt, starre Adern) · **Typ B** (flexibel, gelegentlich bewegt) · **Typ C** (**hochflexibel**: Schleppkette, Torsion, Roboter) |
| Länge | max. **100 m** je Segment (Kupfer); LWL für größere Strecken, EMV-Trennung |
| Aderfarben/Belegung | **gelb** (TD+), **orange** (TD−), **weiß** (RD+), **blau** (RD−) |
| **RJ45** (IP20, Schaltschrank) | Pin 1 = TD+ (gelb), Pin 2 = TD− (orange), Pin 3 = RD+ (weiß), Pin 6 = RD− (blau); Pins 4, 5, 7, 8 unbelegt (bei 100 Mbit/s) |
| **Push-Pull-RJ45 / M12 D-codiert** (IP65/67, Feld) | **M12 D-codiert 4-polig:** Pin 1 = TD+ (gelb), Pin 2 = RD+ (weiß), Pin 3 = TD− (orange), Pin 4 = RD− (blau) |
| Schirm | S/FTP bzw. geschirmt, Schirm an beiden Enden |
| Auto-Crossing | Auto-MDI/MDI-X – Patch- oder Crossoverkabel egal |

**Standard-Ethernet-Patchkabel (zum Vergleich):** 8-adrig, **T568B**: 1 weiß-orange, 2 orange, 3 weiß-grün, 4 blau, 5 weiß-blau, 6 grün, 7 weiß-braun, 8 braun · **T568A** vertauscht Orange und Grün. Gigabit nutzt alle 4 Paare. Crossover: Pin 1↔3, 2↔6.

### 5.2 PROFINET ↔ PROFIBUS

| Merkmal | PROFIBUS | PROFINET |
|---|---|---|
| Physik | RS-485 | Ethernet (differenziell, galvanisch getrennt) |
| Stecker | Sub-D 9 / M12 B | **RJ45**, M12 D |
| Rate | bis 12 Mbit/s | 100 Mbit/s – 1 Gbit/s |
| Teilnehmerzahl | ≤ 126 | **deutlich höher** (IP-/MAC-Raum) |
| Adressierung | Adresse 0…126 (DIP/Software) | Gerätename + IP/MAC |
| Kabelfarbe | violett | grün |
| Topologie | Linie/Baum | frei (Stern, Ring …) |
| Terminierung | **ja** | **nein** (Punkt-zu-Punkt-Verbindungen) |
| Gateways | **IE/PB-Link** verbindet beide Systeme | |

Beide Systeme können über einen **Gateway/Link** (IE/PB-Link) gekoppelt werden, benutzen aber **nicht** den gleichen Kabeltyp oder das gleiche Adressierungsverfahren.

## 6 CAN / CANopen / DeviceNet

| Merkmal | Wert |
|---|---|
| **Multimaster**-Bus | **jeder Teilnehmer kann senden**, wenn der Bus frei ist |
| Zugriff | **CSMA/CR** (Collision Resolution): bitweise **Arbitrierung** über den Identifier – kleinerer ID = höhere Priorität; dominantes Bit (0) überschreibt rezessives (1); der Unterlegene zieht sich zurück, **keine Datenverluste** |
| Telegramm | 11-Bit-ID (29 Bit extended), 0…8 Datenbyte (CAN FD bis 64), CRC, Bit-Stuffing |
| Physik | zwei verdrillte Leitungen **CAN_H / CAN_L** (differenziell), geschirmt, 120 Ω |
| **Terminierung** | **120 Ω an beiden Enden**; Messung zwischen CAN_H und CAN_L = **60 Ω** (parallel) |
| Länge/Rate | 1 Mbit/s: 25…40 m · 500 kbit/s: 100 m · 250 kbit/s: 250 m · 125 kbit/s: 500 m · 10 kbit/s: 5 km |
| Stecker | **M12 A-codiert 5-polig** (CANopen: Pin 1 Schirm, 2 V+, 3 V−/GND, 4 CAN_H, 5 CAN_L), **Sub-D 9** (Pin 2 CAN_L, Pin 7 CAN_H, Pin 3 GND), Klemmen |
| Aderfarben (CiA 303/DeviceNet) | CAN_H **weiß**, CAN_L **blau**, V+ **rot**, V− **schwarz**, Schirm blank |
| Einsatz | Fahrzeuge, Fördertechnik, Maschinen, Antriebe (CANopen), DeviceNet |

## 7 Modbus und serielle Schnittstellen

### 7.1 RS-232 / RS-422 / RS-485

| Merkmal | RS-232 | RS-422 | RS-485 |
|---|---|---|---|
| Übertragung | asymmetrisch (massebezogen) | **differenziell** | **differenziell** |
| Verbindung | Punkt-zu-Punkt | 1 Sender, bis 10 Empfänger | **Multipoint** (Bus) |
| Adern | 3 (TxD, RxD, GND) | 4 | **2 (Halbduplex)** oder 4 |
| Länge | ≈ 15 m | bis 1200 m | bis **1200 m** |
| Teilnehmer | 2 | 1 + 10 | bis 32 Unit-Loads (mehr mit Treibern) |
| Rate | bis ≈ 115 kbit/s (typ.) | bis 10 Mbit/s | bis 10 Mbit/s (kurz) |
| Terminierung | – | ja | **ja (120 Ω an beiden Enden)** |
| Typisch | PC, Programmierung | Sensoren/Geber | **PROFIBUS DP, Modbus RTU, DMX** |

Differenzielle Übertragung → hohe Störfestigkeit (Gleichtaktstörungen heben sich auf).

### 7.2 Modbus

| Merkmal | Modbus RTU | Modbus TCP |
|---|---|---|
| Medium | RS-485/RS-232 | Ethernet |
| Teilnehmer | Master + bis 247 Slaves (Adresse 1…247) | Client/Server (IP + Port 502) |
| Stecker | Klemmen, Sub-D 9, RJ45/RJ12 | RJ45 |
| Sicherung | CRC-16 | TCP |
| Verfahren | Master fragt (Polling), Slave antwortet | Anfrage/Antwort |

Datenmodell: 16-Bit-**Register** und Einzelbits (**Coils**). Wichtige Funktionscodes: 01 Read Coils · 02 Read Discrete Inputs · **03 Read Holding Registers** · 04 Read Input Registers · 05 Write Single Coil · **06 Write Single Register** · 15 Write Multiple Coils · **16 Write Multiple Registers**.

## 8 EtherCAT, EtherNet/IP, POWERLINK, SERCOS

| System | Besonderheit |
|---|---|
| **EtherCAT** | Master sendet **einen Summenrahmen**, Slaves lesen/schreiben „on the fly“ → sehr schnell, deterministisch, **Linien-/Ringstruktur** (kein Switch nötig), **Distributed Clocks** (µs-Synchronisation), RJ45 (IN/OUT) oder M8, bis 65 535 Slaves, FSoE für Safety |
| **EtherNet/IP** | CIP auf TCP/UDP (44818/2222), ODVA/Rockwell, CIP Safety |
| **POWERLINK** | offen, Zeitschlitzverfahren |
| **SERCOS III** | Antriebe/Motion |
| **CC-Link IE** | Mitsubishi |

## 9 KNX, HART und weitere

| System | Kerndaten |
|---|---|
| **KNX TP** (Gebäude) | **grünes Kabel**, Adern **rot/schwarz** (Bus +/−), **gelb/weiß** Reserve; Busspannung ≈ 29 V DC (SELV); 9,6 kbit/s; 64 Teilnehmer je Linie; Topologie Linie → Bereich (15 × 15 Linien); **Linienkoppler**; Programmierung mit ETS; Zugriff CSMA/CA |
| **HART** | digitale **FSK-Überlagerung auf 4…20 mA** (1200 Hz = 1, 2200 Hz = 0, ±0,5 mA), 1200 Baud; Parametrierung/Diagnose von Messumformern, analoges Signal bleibt erhalten |
| Interbus / LON / DeviceNet | ältere Systeme, teils noch im Bestand |
| WLAN / Bluetooth / 5G / IO-Link Wireless | Funkübertragung für mobile/flexible Anwendungen (Latenz, Sicherheit beachten) |
| OPC UA, MQTT | Datenmodelle/Transport für Leit-/Cloud-Ebene → [[01_Netzwerk-IP-Adressen]] (Abschnitt 7.4) |

## 10 Rundsteckverbinder M8/M12 – Codierungen

| Steckverbinder | Codierung | Anwendung | Pole |
|---|---|---|---|
| **M12 A** | A | Sensoren/Aktoren, **IO-Link**, DC-Versorgung, CANopen | 3/4/5/8 |
| **M12 B** | B | **PROFIBUS** (Feld) | 5 |
| **M12 D** | D | **Ethernet/PROFINET** (100 Mbit/s) | 4 |
| M12 X | X | Gigabit/10G Ethernet | 8 |
| M12 L / T / K | L, T, K | Leistungsversorgung (24 V DC, bis 16 A) | 4/5 |
| M12 S | S | Wechselspannung 230/400 V | 3/4 |
| M8 | – | kleine Sensoren, 3/4 Pole; PROFINET M8 | 3…8 |
| 7/8″ | – | Leistung, DeviceNet | 3…5 |

Merkregel: **A** wie Allgemein/Sensor · **B** wie PROFIBUS · **D** wie (Ethernet) Daten.

## 11 Allgemeine Begriffe (Bussysteme)

| Begriff | Erklärung |
|---|---|
| **Master / Slave** | Master steuert die Kommunikation und fragt ab; Slave antwortet nur auf Anfrage |
| **Multimaster** | mehrere Teilnehmer können Master/Sender sein (CAN, PROFIBUS mit Token) |
| **Token** | Sendeberechtigung wird zwischen Mastern weitergereicht |
| **Telegramm** | Datenpaket (Start, Adresse, Steuerfeld, Nutzdaten, Prüfsumme, Ende) |
| **Repeater** | **Signalverstärkung/-regenerierung**, verbindet Bussegmente, **vergrößert Ausdehnung und Teilnehmerzahl**; trennt nicht logisch |
| **Gateway/Link** | Übergang zwischen unterschiedlichen Bussystemen/Protokollen (z. B. PROFIBUS ↔ PROFINET, DP ↔ PA) |
| **Terminator** | Abschlusswiderstand zur Vermeidung **störender Reflexionen** |
| **Segment** | durch Repeater abgegrenzter Busabschnitt |
| **Baudrate/Bitrate** | Übertragungsgeschwindigkeit; $t_{Bit}=1/f_{Baud}$ |
| **Zykluszeit** | Zeit für einen kompletten Datenaustausch mit allen Teilnehmern |
| **Echtzeit/Determinismus** | garantierte maximale Antwortzeit |
| **Gerätebeschreibung** | GSD (PROFIBUS), GSDML (PROFINET), IODD (IO-Link), EDS (CANopen) |
| **Redundanz** | Ring (MRP), doppelte Master/Verbindungen |
| **PROFIsafe / ASi Safety / CIP Safety / FSoE** | **Sicherheitsprotokolle** auf demselben Bus („Schwarzer Kanal“) |

### Zugriffsverfahren im Vergleich

| Verfahren | Beispiele | Prinzip |
|---|---|---|
| **Master-Slave (Polling)** | AS-i, IO-Link, Modbus, PROFIBUS-Slaves | zyklische Abfrage durch Master |
| **Token-Passing** | PROFIBUS-Master | Sendeberechtigung wandert im logischen Ring |
| **CSMA/CD** | klassisches (Hub-)Ethernet | Kollisionen erkennen und wiederholen; bei Switch/Full Duplex nicht mehr nötig |
| **CSMA/CR (Arbitrierung)** | **CAN** | Kollision wird verlustfrei entschieden (Priorität) |
| **Summenrahmen** | EtherCAT | ein Frame durchläuft alle Slaves |
| **Zeitschlitz (TDMA)** | PROFINET IRT, POWERLINK | feste Zeitfenster |

## 12 Auswahlhilfe

| Anforderung | geeignetes System |
|---|---|
| viele binäre Sensoren/Aktoren, einfache Verkabelung, Nachrüstung | **AS-i** |
| intelligente Sensoren, Parametrierung/Diagnose, Austauschbarkeit | **IO-Link** |
| Prozessinstrumente im **Ex-Bereich** (Messumformer) | **PROFIBUS PA** (oder HART/4…20 mA) |
| schnelle dezentrale I/O, Antriebe, bestehende Anlagen | **PROFIBUS DP** |
| moderne Anlagen, große Datenmengen, IT-Integration, Diagnose | **PROFINET** |
| Motion Control, höchste Dynamik | **EtherCAT**, PROFINET IRT |
| mobile Maschinen/Fahrzeuge, robust | **CAN/CANopen** |
| einfache Anbindung von Messgeräten/Zählern | **Modbus** |
| Gebäudeautomation | **KNX** |

## 13 Typische Prüfungsfragen – Kurzantworten (eigene Formulierung)

| Frage | Kernaussage |
|---|---|
| Unterschied PROFIBUS DP / PA? | DP: schnell (bis 12 Mbit/s), RS-485, nicht Ex; PA: 31,25 kbit/s, MBP, Speisung über Bus, **eigensicher/Ex** |
| Welche Topologien bei PROFIBUS? | Linien-, Baum-, (Stern) mit Repeatern |
| Wie viele Teilnehmer ohne/mit Repeater? | 32 je Segment; mit Repeater bis 126 |
| Was tun, wenn die Leitungslänge überschritten wird? | Repeater einbauen, Baudrate senken, LWL |
| Wo sitzen Abschlusswiderstände? | an Anfang und Ende jedes Segments, im Stecker schaltbar |
| Aufgabe des Token-Telegramms? | Erteilung der **Sendeberechtigung** an den nächsten Master |
| Zwei Aufgaben des AS-i-Netzteils? | Versorgung der Slaves + Datenentkopplung |
| Aufbau der AS-i-Leitung? | gelbe, ungeschirmte Zweidraht-Profilleitung, verpolsicher (Trapez), Durchdringungstechnik |
| AS-i Buszugriffsverfahren? | Master-Slave, zyklisches Polling |
| Slave-Adresse bei AS-i? | 1…31 (A/B 1A…31B), 0 = ab Werk |
| Zwei Vorteile IO-Link ggü. Analog? | digital ohne Skalierung/AD-Fehler; zentrale Parametrierung/Diagnose, Austausch ohne Neuparametrierung |
| Was ist bei IO-Link standardisiert? | **Steckverbinder/elektrische Anschlusswerte und Kommunikationsprotokoll** (Master–Device) |
| Adressierung bei IO-Link? | **nicht über IP** – Port am Master |
| Welche Schnittstelle nutzt PROFINET? | Ethernet/**RJ45** (M12 D) |
| Warum Gateway/Link? | Kopplung unterschiedlicher Bussysteme |
| Was bewirkt ein Repeater? | Signalauffrischung, größere Ausdehnung/mehr Teilnehmer |
| Was bedeutet Multimaster? | mehrere Teilnehmer dürfen als Master senden (CAN) |

## 14 Diagnose-Kurzcheckliste Feldbus (FuSy)
1. **Physik:** Stecker, Kabelbruch, Schirm, Abschluss, Länge/Baudrate.
2. **Spannung:** Hilfsenergie (24 V / AS-i 30 V / PA-Speisung) vorhanden? LED „PWR“.
3. **Adresse/Name:** doppelt? falsch? (DIP/Software)
4. **Konfiguration:** GSD/GSDML/IODD passt zu Hardware? Modul-Reihenfolge?
5. **Telegramm/Statistik:** Wiederholungen, Timeouts, CRC-Fehler, Diagnosepuffer.
6. **EMV:** Trennung Leistungs-/Signalleitungen, Schirmauflage, Potentialausgleich.
7. **Dokumentation:** Fehlerbild, Maßnahmen, Protokoll.

## 15 Ergänzungen aus der Auswertung weiterer Prüfungen

**Telegrammtypen am Feldbus (Beispiele):** Datentelegramm (Nutzdaten), Token-Telegramm (Sendeberechtigung), Adressierungs-/Konfigurationstelegramm. Fehlerbilder im Telegrammverkehr: Telegrammverlust, CRC-Fehler, Timeout.

**Fehlerbilder am Bus (Übersicht):** zu lange Leitung, fehlende oder doppelte Terminierung, falsche Baudrate, doppelte Adresse, EMV-Einkopplung (Schirmung/Erdung/Potentialausgleich), zu viele Teilnehmer je Segment → Repeater. Ein Repeater verlängert das Segment bzw. erhöht die Teilnehmerzahl, **vergrößert aber nicht den Adressraum** (max. 126 Adressen).

**IO-Link in den Prüfungen:** Auch IO-Link-Sensoren mit Prozessdatenadressen und Baudrate wurden abgefragt (z. B. COM2 = 38,4 kbit/s). Merke: Adresse = Port am Master, die Prozessdaten liegen im Prozessabbild der SPS (Adressbereich je Port aus der Hardwarekonfiguration), das Device selbst hat **keine** IP- oder Busadresse.
