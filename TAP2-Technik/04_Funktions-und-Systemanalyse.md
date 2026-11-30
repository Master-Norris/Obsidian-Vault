---
tags: [TAP2, FuSy, Analogtechnik, SPS, Schutzmaßnahmen, Fehlersuche, Formelsammlung]
stand: 2026-11-30
---

# Funktions- und Systemanalyse (FuSy) – Wissensdatenbank

Zurück zu [[00_Index-Systementwurf-FuSy]] · Netzwerk/IP: [[01_Netzwerk-IP-Adressen]] · Busse/Diagnose: [[06_Bussysteme-Feldbus-Industrial-Ethernet]] · Antriebe: [[02_Frequenzumrichter-Antriebe]] · Prozess/R&I: [[03_RI-Fliessbilder-Prozesstechnik]] · Entwurf: [[05_Systementwurf]] · Schutz: [[07_Schutzeinrichtungen-Elektroschutz-Ex-IP]] · SPS/GRAFCET: [[08_SPS-Programmierung-GRAFCET]] · Pneumatik: [[09_Pneumatik-Hydraulik]] · Stromlaufpläne: [[10_Schuetzsteuerungen-Stromlaufplaene]]

Kernauftrag laut Verordnung: **ein bestehendes Automatisierungssystem analysieren** – Dokumentation auswerten, Signale zuordnen, Programme interpretieren, Diagnose auswerten, Fehlerursachen bestimmen, Schutzmaßnahmen beurteilen.

## 1 Systematische Fehlersuche

```mermaid
flowchart TD
    A["Fehler aufnehmen<br/>(Symptom, Zeitpunkt, Betriebszustand, Meldungen)"] --> B["Unterlagen sichten<br/>(Stromlaufplan, R&I, Programm, Parameter)"]
    B --> C["Hypothese bilden"]
    C --> D["Fehler eingrenzen<br/>Signalverfolgung · Halbierungsmethode"]
    D --> E["Messen / Prüfen<br/>(unter Beachtung 5 Sicherheitsregeln)"]
    E --> F{"Ursache gefunden?"}
    F -- nein --> C
    F -- ja --> G["Beheben"]
    G --> H["Funktions- und Sicherheitsprüfung"]
    H --> I["Dokumentation / Protokoll"]
```

**Signalweg bei Ausfall eines Aktors:** Sensor/Taster → Eingangsmodul (LED) → SPS-Programm (Online-Status) → Ausgangsmodul (LED) → Koppelrelais/Schütz → Motorschutz → Aktor → mechanische Last. Die Kette in der Mitte „halbieren“: Ist das Signal an der Klemme der SPS da? Ja → Fehler hinter der SPS; nein → davor.

**Typische Ursachen:** Sicherung/Motorschutz ausgelöst · fehlende Hilfsenergie 24 V · Wackelkontakt/Drahtbruch · Sensor verschmutzt/falsch justiert · Endschalter nicht betätigt · falscher Parameter · Kommunikationsfehler · Schütz Kontakte verschweißt/verschlissen · mechanische Blockade.

### Messgeräte und Messtechnik

| Gerät | Zweck | Hinweis |
|---|---|---|
| Multimeter | U, I, R, Durchgang, Diode | **CAT-Kategorie** beachten (CAT III 600 V für Verteilungen); Strommessung in Reihe |
| Zweipoliger Spannungsprüfer | Spannungsfreiheit feststellen (Sicherheitsregel 3) | **kein** Phasenprüfer (einpolig) |
| Zangenstrommesser | Strom ohne Auftrennen (AC; Hall-Sensor auch DC) | Messung am einzelnen Leiter |
| Oszilloskop | Signalverläufe, Frequenz, Störungen | Tastkopf 10:1 |
| Isolationsmessgerät | Isolationswiderstand | Messspannung 500 V DC |
| Installationstester | Schleifenimpedanz, RCD, Schutzleiterwiderstand | Prüfung nach DIN VDE 0100-600 |
| Kabel-/Netzwerktester | Wire-Map, Länge | siehe [[01_Netzwerk-IP-Adressen]] |

Oszilloskop: $f=\dfrac1T$; Periodendauer = Kästchenanzahl × Zeit/Div; Spannung = Kästchen × V/Div; Sinus: $\hat u=\sqrt2\cdot U_{eff}$, $U_{ss}=2\hat u$.

## 2 Analogtechnik

### 2.1 Normsignale

| Signal | Bereich | Eigenschaften |
|---|---|---|
| **0…10 V** | Spannung | einfach, störanfälliger, Leitungslänge begrenzt, **kein** Drahtbruch erkennbar |
| **4…20 mA** | Strom | **Live Zero** (4 mA = Nullpunkt): Drahtbruch/Gerätefehler erkennbar (< 3,6 mA), unempfindlich gegen Leitungswiderstand, lange Leitungen, Bürde z. B. 250 Ω (→ 1…5 V) |
| 0…20 mA | Strom | kein Live Zero |
| ±10 V | Spannung | Vorzeichen (bipolar) |
| NAMUR NE 43 | Ausfallinformation | Messbereich 3,8…20,5 mA, Fehler < 3,6 mA oder > 21 mA |

**Messumformer** (Transmitter): wandelt Sensorsignal (z. B. Pt100-Widerstand) in Normsignal. 2-Leiter-Transmitter wird über die Stromschleife selbst versorgt (4…20 mA), **Schleifenspeisung** 24 V.

### 2.2 Skalierung (lineare Umrechnung)

$$y = y_{min}+\frac{x-x_{min}}{x_{max}-x_{min}}\,(y_{max}-y_{min})$$

Beispiele:
- Temperaturmessumformer 0…150 °C ↔ 4…20 mA: Bei 12 mA: $\vartheta=\dfrac{12-4}{16}\cdot150=75\ ^\circ\text{C}$.
- Füllstand 0…5 m ↔ 0…10 V: bei 7,5 V: $h=\dfrac{7{,}5}{10}\cdot5=3{,}75$ m.
- **S7-Analogeingang (normalisiert):** 0…10 V ↔ **0…27648**; 4…20 mA ↔ 0…27648 (nach NORM_X/SCALE_X). Rohwert für 7,5 V: $27648\cdot\dfrac{7{,}5}{10}=20\,736$. Rückrichtung: $U=\dfrac{\text{Wert}}{27648}\cdot10\ \text{V}$.
- Analogwert → Prozesswert in REAL: `NORM_X` → 0.0…1.0, dann `SCALE_X` auf technische Einheit.

### 2.3 AD-/DA-Wandlung

$$\text{Auflösung (LSB)}=\frac{U_{max}}{2^n}\qquad\text{Wandlungen/s}=\frac{1}{t_{conv}}$$

Beispiele: 12 Bit, 10 V: $10/4096=2{,}44\ \text{mV}$ · 16 Bit, 10 V: $0{,}153\ \text{mV}$ · $t_{conv}=167\ \mu\text{s}$ → ≈ 6 000 Wandlungen/s.
Anzahl der Stufen $=2^n$; Abtasttheorem (Shannon): $f_{Abtast}\ge2\,f_{max}$.

### 2.4 Pt100 und Spannungsteiler

$$R(\vartheta)=R_0\,(1+\alpha\,\vartheta)\qquad R_0=100\ \Omega,\ \alpha=3{,}85\cdot10^{-3}\ \text{K}^{-1}$$

Bei 100 °C: $R=100\cdot(1+0{,}385)=138{,}5\ \Omega$. **Vierleiterschaltung:** Strom über zwei Leitungen, Spannung über zwei weitere → Leitungswiderstand fällt weg.

$$U_a=U_e\cdot\frac{R_2}{R_1+R_2}\qquad\text{(unbelasteter Spannungsteiler)}$$

Messbrücke siehe [[03_RI-Fliessbilder-Prozesstechnik]] (DMS).

### 2.5 Sensor-Anschlussarten (Schaltausgänge)

| Begriff | Bedeutung |
|---|---|
| **PNP** | schaltet +24 V auf den Ausgang (Last gegen 0 V) – Standard in Europa |
| **NPN** | schaltet 0 V (Last gegen +24 V) |
| 3-Leiter | BN (braun) +24 V · BU (blau) 0 V · BK (schwarz) Signal |
| 4-Leiter | zusätzlich WH (weiß) Gegentakt-/Komplementärausgang |
| Schließer (NO) / Öffner (NC) | schaltet bei Betätigung ein / aus |
| **Drahtbruchsicherheit** | Öffner-Logik im Sicherheitskreis (Ruhestromprinzip) |

### 2.6 Allgemeine Umrechnung 4…20 mA

$$I=4\ \text{mA}+16\ \text{mA}\cdot\frac{T-T_{min}}{T_{max}-T_{min}}\qquad T=T_{min}+(T_{max}-T_{min})\cdot\frac{I-4\ \text{mA}}{16\ \text{mA}}$$

| Beispiel (eigene Zahlen) | Rechnung | Ergebnis |
|---|---|---|
| Messbereich 20…100 °C, Anzeige 11 mA | $T=20+80\cdot\frac{11-4}{16}$ | **55 °C** |
| gleicher Sensor, 42 °C | $I=4+16\cdot\frac{42-20}{80}$ | **8,4 mA** |
| Pt100-Umformer 0…135 °C, 37 °C | $I=4+16\cdot\frac{37}{135}$ | **8,39 mA** |
| Umformer 0…135 °C, 17,4 mA | $T=135\cdot\frac{17{,}4-4}{16}$ | **113 °C** |

### 2.7 Zahlenwert in der SPS, Über- und Unterschreitung (S7: 0…27648)

$$Z=27648\cdot\frac{I-4\ \text{mA}}{16\ \text{mA}}\qquad T=T_{min}+\frac{Z}{27648}\cdot(T_{max}-T_{min})$$

Hex-Wert vorher in Dezimal umrechnen: z. B. $\text{16\#4000}=16384$ → bei 0…10 V: $U=10\cdot16384/27648=5{,}93\ \text{V}$.

**Übersteuerungs- und Unterschreitungsbereich** (Siemens-Analogbaugruppe, Standardverhalten):

| Bereich | Zahlenwert | 0…10 V | 4…20 mA |
|---|---|---|---|
| Nennbereich | 0…27648 | 0…10 V | 4…20 mA |
| **Übersteuerung** | 27649…32511 | bis **11,76 V** | bis **22,81 mA** |
| Überlauf (Fehler) | ≥ 32512 | – | Drahtbruch/Fehler |
| **Unterschreitung** | 0…−4864 (bei 4–20 mA) | – | bis **1,185 mA** |

Rechnung: $10\ \text{V}\cdot32511/27648=11{,}76\ \text{V}$; $4+16\cdot32511/27648=22{,}81\ \text{mA}$; $4+16\cdot(-4864)/27648=1{,}185\ \text{mA}$. Folgerung: Ein Wert unter 4 mA (Unterschreitung) bedeutet bei 4–20 mA oft **Drahtbruch** — das ist der Vorteil gegenüber 0–20 mA. Werte jenseits der Obergrenze melden Fehler; Prüfungsfrage „bis zu welcher Temperatur endet der Übersteuerungsbereich?“: Zahl 32511 in die Skalierung einsetzen.

Grenzwertkarte/Grenzwertgeber (Schaltpunkt, z. B. 85 °C): Schaltpunkt als Strom oder Dezimalwert umrechnen wie oben, Hysterese beachten. **Polarität** (Plus an Plus) bei Anzeige und Grenzwertkarte in Reihe: Strom fließt vom Umformer durch alle Geräte in Reihe zurück.

### 2.8 Bürde und Spannungsbedarf

$$U_{min}=I_{max}\cdot\left(R_B+R_{Leitung}\right)+U_{Geräte,min}$$

Beispiel: Ausgang 20 mA, Bürde (Anzeige + Karte) 250 Ω, Leitung 20 Ω, Messumformer benötigt 10 V → $U_{min}=0{,}020\cdot270+10=15{,}4\ \text{V}$. Der Ex-i-Ausgang muss diese Spannung bei **maximaler Bürde** liefern können; gilt auch bei der Ex-Auswahl ([[07_Schutzeinrichtungen-Elektroschutz-Ex-IP]] Abschnitt D5).

### 2.9 Pt100-Simulator und Zweileiterfehler
Widerstandsdekade/Simulator ersetzt den Fühler zur Prüfung: $R=U/I$ aus den Messwerten, Temperatur aus Pt100-Tabelle ($R_0=100\ \Omega$, ca. $0{,}385\ \Omega/\text{K}$ nahe 0 °C, 138,5 Ω bei 100 °C). **Zweileiterschaltung:** Leitungswiderstand $R_L=\rho\cdot2l/A$ addiert sich zur Messung. Beispiel Cu: $\rho=0{,}0178\ \Omega\text{mm}^2/\text{m}$, 37,5 m einfach, 0,75 mm² → $R_L=0{,}0178\cdot75/0{,}75=1{,}78\ \Omega$ → Fehler ≈ $1{,}78/0{,}385=4{,}6\ \text{K}$. Abhilfe: **Dreileiter- oder Vierleiterschaltung** (Leitungskompensation) oder Messumformer vor Ort.

## 3 Digitale Grundlagen

### 3.1 Zahlensysteme

| Dez | Binär | Hex | | Dez | Binär | Hex |
|---|---|---|---|---|---|---|
| 0 | 0000 | 0 | | 8 | 1000 | 8 |
| 1 | 0001 | 1 | | 9 | 1001 | 9 |
| 2 | 0010 | 2 | | 10 | 1010 | A |
| 3 | 0011 | 3 | | 11 | 1011 | B |
| 4 | 0100 | 4 | | 12 | 1100 | C |
| 5 | 0101 | 5 | | 13 | 1101 | D |
| 6 | 0110 | 6 | | 14 | 1110 | E |
| 7 | 0111 | 7 | | 15 | 1111 | F |

Umrechnung Hex → Dez: $\text{0x1F4}=1\cdot256+15\cdot16+4=500$. Binär → Hex: je 4 Bit (Nibble) zusammenfassen. **Zweierkomplement** (negative Zahlen): invertieren + 1; INT: $-1=\text{FFFF}_{16}$, höchstes Bit = Vorzeichen.

### 3.2 SPS-Datentypen

| Typ | Breite | Wertebereich/Inhalt |
|---|---|---|
| BOOL | 1 Bit | 0/1 |
| BYTE | 8 Bit | 0…255 (Bitfolge) |
| WORD | 16 Bit | 0…65 535 (Bitfolge) |
| DWORD | 32 Bit | Bitfolge |
| SINT | 8 Bit | −128…127 |
| **INT** | 16 Bit | $-2^{15}\ldots2^{15}-1$ = −32 768…32 767 |
| **UINT** | 16 Bit | $0\ldots2^{16}-1=65\,535$ |
| **DINT** | 32 Bit | $-2^{31}\ldots2^{31}-1$ = −2 147 483 648 … 2 147 483 647 |
| UDINT | 32 Bit | 0…4 294 967 295 |
| **REAL** | 32 Bit | Gleitkomma IEEE 754, ≈ ±3,4·10³⁸, 7 Stellen |
| LREAL | 64 Bit | doppelte Genauigkeit |
| TIME | 32 Bit | Zeitdauer, z. B. T#5s |
| CHAR/STRING | 8 Bit je Zeichen | Text |

**Adressierung (IEC-Schreibweise):** `%I0.0` Eingangsbit · `%IB0` Eingangsbyte · `%IW0` Eingangswort · `%Q0.0` Ausgang · `%M0.0` Merker · `%MW100` Merkerwort (Byte 100–101) · **`%MD100` Merker-Doppelwort (Byte 100–103, 32 Bit)** → ein DINT/REAL belegt MD100. Datenbausteine: `DB1.DBX0.0` (Bit), `DBW`, `DBD`. Alte Siemens-Schreibweise: E/A/M.

Merke: Die Variablenbreite bestimmt den Speicherbereich; Byte-Überlappung vermeiden (MD100 und MW102 überschneiden sich!).

### 3.3 Zähler, Zeiten, Flanken

| Baustein | Funktion |
|---|---|
| **CTU** | Aufwärtszähler: bei steigender Flanke an CU wird CV = CV + 1, Q = (CV ≥ PV), R setzt auf 0 |
| **CTD** | Abwärtszähler: bei steigender Flanke an CD CV = CV − 1, LD lädt PV |
| **CTUD** | Vor- und Rückwärtszähler |
| **TON** | Einschaltverzögerung: Q wird PT nach Aktivierung 1, fällt mit IN ab |
| **TOF** | Ausschaltverzögerung: Q bleibt PT nach Wegfall IN noch 1 |
| **TP** | Impuls fester Dauer PT, unabhängig von IN-Dauer |
| **R_TRIG / F_TRIG** | steigende / fallende Flanke → 1 Zyklus lang |
| **SR / RS** | Flip-Flop: SR = Setzen dominant, RS = Rücksetzen dominant |

**Selbsthaltung (ST):** `Motor := (Start OR Motor) AND Stop;` mit **Stop als Öffner (NC)**: Der Eingang führt im Ruhezustand 1, Betätigung **oder Drahtbruch** liefert 0 und schaltet ab (drahtbruchsicher). Ein Stop-Taster als **Schließer** würde stattdessen `AND NOT Stop` erfordern, ist aber nicht drahtbruchsicher. Weitere Beispiele: [[08_SPS-Programmierung-GRAFCET]].

Programmiersprachen (IEC 61131-3): **AWL/IL** (Anweisungsliste, ab Ausgabe 3 veraltet), **ST** (strukturierter Text), **FUP/FBD** (Funktionsbausteinsprache), **KOP/LD** (Kontaktplan), **AS/SFC** (Ablaufsprache ≈ GRAFCET), in Siemens-Welt zusätzlich SCL (≈ ST), GRAPH (≈ AS). Bausteine: **OB** (Organisationsbaustein), **FC** (Funktion, ohne Gedächtnis), **FB** (Funktionsbaustein mit Instanz-DB und statischen Variablen), **DB**.

**Funktionsbaustein vs. Funktion:** Ein FB ist nur nötig, wenn **statische Variablen** (Gedächtnis zwischen Aufrufen) gebraucht werden (z. B. Zähler, Timer, Schrittkettenmerker). Reine Berechnungen (Skalierung) genügen als FC.

### 3.4 Logik und Verknüpfungen

| Gatter | Funktion | Gleichung |
|---|---|---|
| UND (AND) | alle 1 → 1 | $Q=A\cdot B$ |
| ODER (OR) | mindestens ein 1 → 1 | $Q=A+B$ |
| NICHT (NOT) | Umkehr | $Q=\overline A$ |
| NAND / NOR | invertiert | $\overline{A\cdot B}$ / $\overline{A+B}$ |
| XOR | genau ein Eingang 1 | $Q=A\oplus B$ |

De Morgan: $\overline{A\cdot B}=\overline A+\overline B$ · $\overline{A+B}=\overline A\cdot\overline B$.

## 4 Bussysteme in der Diagnose
Eigenschaften und Vergleich der Bussysteme (PROFIBUS, PROFINET, AS-i, IO-Link, CAN, Modbus) → [[06_Bussysteme-Feldbus-Industrial-Ethernet]]; Diagnose-Kurzcheckliste Feldbus dort Abschnitt 14. IP-Netzwerkdiagnose (ping, arp, Wireshark, Schichtenablauf) → [[01_Netzwerk-IP-Adressen]] Abschnitt 11.

## 5 SPS-Hardware-Diagnose

| Anzeige | Bedeutung/Maßnahme |
|---|---|
| **RUN/STOP/ERROR/MAINT** | Betriebszustand der CPU; STOP + ERROR → Diagnosepuffer auslesen |
| **SF** (Sammelfehler) | mindestens ein Fehler in der Station/Modul |
| **BF** (Busfehler) | Kommunikation gestört (Kabel, Adresse, Baudrate, Abschluss) |
| **DC 24V / PWR** | Hilfsspannung vorhanden? aus → Spannungsversorgung prüfen, Sicherung, **U-Verbinder (Rückwandbus)** gesteckt? zu viele Module an der Station? |
| Kanal-LED rot | Kanalfehler: Drahtbruch, Kurzschluss, Messbereichsverletzung |
| Modul rot/dunkel | Hardware defekt → austauschen; oder keine Backplane-Spannung |

**Diagnosewerkzeuge:** Diagnosepuffer (CPU), Online-Status/Beobachtungstabelle, Querverweisliste, Webserver der CPU, Vergleichen Soll-/Ist-Konfiguration, Firmware-Stand.

**Beispiel Auswertung einer Stationsansicht:** Modul 1: Kanal 3 gestört → Drahtbruch/Messbereich prüfen. Modul 2: i. O. Modul 3: keine/zu geringe Rückwandbusspannung → Versorgung, U-Verbinder, Modulanzahl. Modul 4: Hardwarefehler → Austausch.

## 6 Schaltplan lesen (Stromlaufplan)

### 6.1 Betriebsmittelkennzeichnung (DIN EN 81346-2, früher DIN EN 61346 / DIN 40719)

| Buchstabe | Betriebsmittel | Beispiel |
|---|---|---|
| **A** | Baugruppe/Teilsystem | SPS-Station, FU |
| **B** | Sensoren/Umformer | Sensor, Temperaturfühler, Drucksensor |
| **F** | Schutzeinrichtung | Sicherung, Motorschutzschalter, Überspannungsableiter |
| **G** | Generatoren/Stromversorgung | Netzteil |
| **H** | Meldeeinrichtungen | Leuchte, Hupe |
| **K** | Verarbeitung/Schalten | Schütz, Relais, SPS |
| **M** | Motoren | Antrieb |
| **Q** | Schaltgeräte (Leistung) | Hauptschalter, Motorschutzschalter, Leistungsschalter |
| **S** | Schalter, Taster | Befehlsgeräte |
| **T** | Transformatoren | Steuertrafo |
| **X** | Klemmen/Steckverbinder | Reihenklemmen |
| **Y** | Aktoren (nicht elektrisch) | Magnetventil, Bremse |

(Hinweis: Teilweise gelten weiterhin die früheren Kennbuchstaben aus DIN 40719-2 – z. B. Q für Leistungsschalter, K für Schütz.)

### 6.2 Anschlussbezeichnungen

| Bauteil | Klemmen |
|---|---|
| Schütz Hauptkontakte | 1/L1–2/T1, 3/L2–4/T2, 5/L3–6/T3 |
| Schütz Spule | A1–A2 |
| Hilfskontakte | Öffner 21-22 (1. Ziffer = Platz, 2. Ziffer: 1/2 Öffner, 3/4 Schließer); Schließer 13-14 |
| Thermisches Überlastrelais | Hilfskontakte 95-96 (Öffner), 97-98 (Schließer) |
| Motor | U1, V1, W1 (Anfänge) / W2, U2, V2 (Enden); **Stern:** W2-U2-V2 brücken; **Dreieck:** U1-W2, V1-U2, W1-V2 brücken |
| Sicherheitsrelais | A1/A2 Versorgung, S11/S12 Eingangskanal, 13/14, 23/24 Freigabekontakte |

### 6.3 Farben (DIN EN 60204-1 / DIN EN 60073)

| Farbe | Leuchtmelder | Taster |
|---|---|---|
| Rot | Gefahr, Störung, Not | **Stopp/Aus**, Not-Halt (rot auf gelbem Grund) |
| Gelb | Warnung, Achtung | Eingriff bei Ausnahmefall |
| Grün | Betriebsbereit/normal/sicher | Start/Ein (alternativ weiß/grau/schwarz) |
| Blau | zwingende Handlung | Rückstellung |
| Weiß | neutral/allgemein | Start/Ein (alternativ), Hilfsfunktionen |

**Leitungsfarben (Steuer):** Hauptstromkreis schwarz, Steuer-AC rot, Steuer-DC blau, Neutralleiter hellblau, PE grün-gelb, Fremdspannung orange.

### 6.4 Elektrische Signalzuordnung
Aufgabe: Ordne Signal X (z. B. Meldeleuchte H1) dem SPS-Kanal (A20.4, A20.5 …) zu → in der **Zuordnungsliste/Belegungsplan** nachsehen: Baugruppe, Steckplatz, Kanal ↔ Betriebsmittel. Meldeleuchten: Betriebsspannung und Strombelastbarkeit des Ausgangs beachten (24 V DC, ≤ 0,5 A). Versorgung 24 V DC muss **PELV**-Anforderungen erfüllen.

## 7 Elektrische Schutzmaßnahmen beurteilen

### 7.1 Schutzklassen, Netzformen, automatische Abschaltung
Schutzklassen I/II/III, TN/TT/IT, Abschaltbedingung $Z_S\cdot I_a\le U_0$, Abschaltzeiten, RCD-Typen und Prüfung: vollständig in [[07_Schutzeinrichtungen-Elektroschutz-Ex-IP]] Teil A (A1.1–A1.4, A2). Hier nur die Prüf- und Messsicht (7.3, 7.4).

### 7.3 Erst-/Wiederholungsprüfung (DIN VDE 0100-600, DIN VDE 0105-100, DGUV V3)

Reihenfolge: **Besichtigen → Erproben → Messen**.

| Messung | Anforderung |
|---|---|
| Schutzleiter-/Potentialausgleichswiderstand | niedrig (Messstrom ≥ 200 mA) |
| **Isolationswiderstand** | Nennspannung ≤ 500 V: Messspannung **500 V DC**, Mindestwert **1 MΩ**; SELV/PELV: 250 V, 0,5 MΩ |
| Schleifenimpedanz | $Z_S\le U_0/I_a$ |
| RCD | Auslösestrom, Zeit, Berührungsspannung ≤ 50 V |
| Drehfeldrichtung | rechtes Drehfeld (L1-L2-L3) bei Motoren |
| Spannungsfall | ≤ 3 – 4 % (je nach Anlage) |

Prüffristen (DGUV V3 bzw. Durchführungsanweisungen, **Richtwerte**; rechtlich legt der Arbeitgeber die Fristen nach BetrSichV § 3 aus der Gefährdungsbeurteilung fest): ortsfeste Anlagen **4 Jahre**, Schaltschränke/Verteiler in Produktion **jährlich** (Richtwert), ortsveränderliche Betriebsmittel je nach Einsatz **6–12 Monate** (bei geringer Fehlerquote verlängerbar). Prüfung durch Elektrofachkraft (EFK) bzw. befähigte Person (TRBS 1203). Protokoll aufbewahren.

### 7.4 Fünf Sicherheitsregeln (DIN VDE 0105-100)
1. **Freischalten** (allpolig, sichtbare Trennstrecke)
2. **Gegen Wiedereinschalten sichern**
3. **Spannungsfreiheit allpolig feststellen**
4. **Erden und Kurzschließen**
5. **Benachbarte, unter Spannung stehende Teile abdecken oder abschranken**

(Reihenfolge ist verbindlich; Spannungsfreiheit mit **zweipoligem** Spannungsprüfer feststellen, nicht mit Phasenprüfer/Schraubendreher.) Grundlage: DIN VDE 0105-100 (Betrieb von elektrischen Anlagen) und DIN EN 50110-1. Zu Not-Halt/Not-Aus und Stoppkategorien: [[05_Systementwurf]] Abschnitt 6.5.

### 7.5 Weitere Schutzmaßnahmen
- **Schutzarten (IP):** [[07_Schutzeinrichtungen-Elektroschutz-Ex-IP]] Teil C.
- **EMV:** Schirmung, Potentialausgleich, Trennung von Leistungs-/Signalleitungen, Entstörung (Freilaufdioden an Spulen, RC-Glieder).
- **Überspannungsschutz** (SPD Typ 1/2/3), Blitzschutz.
- **Kurzschluss- und Überlastschutz** (LS-Schalter B/C/D, Sicherungen, Motorschutzschalter, Thermorelais): [[07_Schutzeinrichtungen-Elektroschutz-Ex-IP]] Teil B. Motorstarter-Kombination und Schütze: [[10_Schuetzsteuerungen-Stromlaufplaene]].

## 8 Regelungstechnik (Analyse)
Begriffe, Regler P/I/PI/PID, Sprungantwort, Regelbarkeit, Einstellregeln → [[03_RI-Fliessbilder-Prozesstechnik]] (Abschnitt 4).

Zusatz: **PID-Parameter zeigen** (wenn $K_P$ ↑ → schneller, aber Überschwingen; $T_N$ ↓ → schneller Ausgleich, Schwingneigung; $T_V$ ↑ → dämpft, aber verstärkt Rauschen). Regelkreis kann instabil werden bei zu hoher Verstärkung/Totzeit.

## 9 Pneumatik/Hydraulik (Lesen und Prüfen)
Größen, Formeln, Ventile, Schaltplanlesen, Fehlersuche: [[09_Pneumatik-Hydraulik]].

## 10 Formelsammlung Elektrotechnik (Querverweis für alle Teile)

| Größe | Formel |
|---|---|
| Ohmsches Gesetz | $U=R\cdot I$ |
| Leistung (Gleichstrom) | $P=U\cdot I=I^2R=\dfrac{U^2}{R}$ |
| Reihenschaltung | $R_{ges}=R_1+R_2+\dots$ |
| Parallelschaltung | $\dfrac1{R_{ges}}=\dfrac1{R_1}+\dfrac1{R_2}+\dots$, zwei: $\dfrac{R_1R_2}{R_1+R_2}$ |
| Widerstand eines Leiters | $R=\dfrac{\rho\,l}{A}=\dfrac{l}{\kappa A}$, $\kappa_{Cu}=56\ \dfrac{\text{m}}{\Omega\,\text{mm}^2}$ |
| Wechselstrom 1~ | $P=U I\cos\varphi$ |
| Drehstrom | $P=\sqrt3\,U_L I_L\cos\varphi$ |
| Stern | $U_L=\sqrt3\,U_{Str}$, $I_L=I_{Str}$ |
| Dreieck | $U_L=U_{Str}$, $I_L=\sqrt3\,I_{Str}$ |
| Kondensator | $X_C=\dfrac1{2\pi f C}$, $C=\dfrac{Q}{U}$ |
| Spule | $X_L=2\pi f L$ |
| Blindleistungskompensation | $Q_C=P\,(\tan\varphi_1-\tan\varphi_2)$, im Dreieck $C=\dfrac{Q_C}{3\cdot2\pi f\,U_L^2}$ |
| Spannungsfall 3~ | $\Delta U=\dfrac{\sqrt3\cdot I\cdot l\cdot\cos\varphi}{\kappa\cdot A}$ |
| Spannungsfall 1~ | $\Delta U=\dfrac{2\cdot I\cdot l}{\kappa\cdot A}$ |
| Wirkungsgrad | $\eta=\dfrac{P_{ab}}{P_{zu}}$ |
| Energie | $W=P\cdot t$ |
| Effektivwert Sinus | $U_{eff}=\dfrac{\hat u}{\sqrt2}$ |
| Gleichrichtung | B2: $U_d\approx0{,}9\,U$, B6: $U_d\approx1{,}35\,U_L$ |
| Trafo | $\dfrac{U_1}{U_2}=\dfrac{N_1}{N_2}=\dfrac{I_2}{I_1}$ |
| Spannungsfall Teil | $\Delta u=\dfrac{\Delta U}{U}\cdot100\ \%$ |

Beispiel Kompensation: $P=4$ kW, $\cos\varphi_1=0{,}82\ (\tan\varphi_1=0{,}698)$ auf $\cos\varphi_2=0{,}95\ (\tan\varphi_2=0{,}329)$: $Q_C=4\cdot(0{,}698-0{,}329)=1{,}48$ kvar.

Beispiel Leitung: 3~, $I=16$ A, $l=30$ m, $A=2{,}5\ \text{mm}^2$, $\cos\varphi=0{,}85$: $\Delta U=\dfrac{1{,}732\cdot16\cdot30\cdot0{,}85}{56\cdot2{,}5}=5{,}05$ V → $\dfrac{5{,}05}{400}=1{,}26\ \%$.

## 11 Typische FuSy-Aufgabenmuster (Checkliste)
- [ ] Netz-/Broadcast-/Hostadresse; kommunizieren zwei Geräte? (→ 01)
- [ ] Motordaten vom Typenschild, $P_{zu}$, $\eta$, $M$, Verluste, Energiekosten (→ 02)
- [ ] FU-Parameter zuordnen (Kennlinie, Rampen, Steuerwort) (→ 02)
- [ ] Wirkdiagramm/Regelkreis, Regler wählen, Regelbarkeit, Fehlerursachen (→ 03)
- [ ] R&I lesen: Symbol, PLT-Stelle, Strömungsweg (→ 03)
- [ ] Analogwert skalieren, ADC-Auflösung/Wandlungsrate (→ Abschnitt 2)
- [ ] Datentyp/Wertebereich/Adresse (INT, DINT, MD100) (→ Abschnitt 3)
- [ ] Zähler/Timer/Flanken im Programm interpretieren (→ Abschnitt 3.3)
- [ ] Diagnoseanzeige deuten (→ Abschnitt 5)
- [ ] Schutzmaßnahmen/Prüfung beurteilen (Schleifenimpedanz, Isolation, RCD) (→ Abschnitt 7)
- [ ] Bus-Eigenschaften nennen (IO-Link, PROFIBUS DP/PA) (→ 01)

## 12 Fehlerfälle im Drehstrom- und Schutzbereich

Falsch angeschlossene Motoren: [[02_Frequenzumrichter-Antriebe]] Abschnitt 9.1.

### 12.1 Unsymmetrische Last, Neutralleiter

Außenleiterspannung $U=400\ \text{V}$, Strangspannung $U_{Str}=230\ \text{V}$. Ströme je Strang: $I=U_{Str}/R$. Strom im N-Leiter = **vektorielle Summe** der drei Leiterströme (bei ohmscher Last 120° versetzt):

$$I_N=\left|\underline I_1+\underline I_2+\underline I_3\right|$$

Beispiel: $I_1=10\ \text{A}$, $I_2=I_3=5\ \text{A}$. $I_2$ und $I_3$ liegen bei ±120° zu $I_1$; ihre Summe hat den Betrag $5\ \text{A}$ und zeigt **gegenphasig** zu $I_1$ → $I_N=10-5=5\ \text{A}$. Gleichmäßige ohmsche Last: $I_N=0$. Bei nichtlinearer Last (Netzteile, FU) addieren sich die **3. Oberschwingungen** im N-Leiter; $I_N$ kann dann größer als der Außenleiterstrom werden.

**N-Leiter-Unterbrechung** bei Sternschaltung mit ungleichen Lasten: **Sternpunktverschiebung** — die Strangspannungen verteilen sich nach den Widerständen; das Gerät mit **größerem** Widerstand erhält eine **höhere** Spannung (bis fast 400 V statt 230 V → Zerstörung), das mit kleinerem Widerstand weniger.

### 12.2 PEN-Leiterbruch (TN-C-Netz) und Berührung

Bruch zwischen Verbraucher und Netz: Heizung läuft nicht (kein Rückleiter), aber das **Metallgehäuse** liegt über den Heizkörper am **Außenleiterpotenzial**. Fasst eine Person an, fließt der Strom über Körper und Erde:

$$I_K=\frac{U_0}{R_K+R_E}\qquad\text{z. B.}\ \frac{230\ \text{V}}{1000\ \Omega+50\ \Omega}=219\ \text{mA}$$

Das ist **lebensgefährlich** (> 30 mA, Herzkammerflimmern). Die Schutzmaßnahme „Abschaltung“ ist **wirkungslos**: der Strom ist viel zu klein für die Überstromschutzeinrichtung, in TN-C ist ein RCD nicht anwendbar. Abhilfe: Umstellung auf **TN-S** ab Hausanschluss (getrennter PE und N), RCD ≤ 30 mA nach der Trennstelle, PEN nicht schaltbar, Querschnitt ≥ 10 mm² Cu. Ein **Schutzpotentialausgleich** über die Haupterdungsschiene verbindet metallene Rohre und Gehäuse untereinander, verhindert Potentialdifferenz, aber bei PEN-Bruch bringt er die Fehlerspannung in das gesamte Gebäude (zusätzliche Gefahr).

Ersatzschaltbild Fehlerstrom: $U_0=230\ \text{V}$ gegen $R_K$ (Mensch) mit $R_E$ (Standort); Leiterwiderstände (≪ 1 Ω) werden vernachlässigt. $R_{Heiz}=U^2/P=230^2/10\,000=5{,}29\ \Omega$ (10-kW-Heizung) ist gegenüber $R_K$ ebenfalls vernachlässigbar. Motor-PE-Bruch: analog, $I=U_0/R_K$; Reihenfolge der Behebung **Freischalten → PE prüfen → wieder anschließen → Schutzleiterprüfung** (5 Sicherheitsregeln).

### 12.3 Schleifenimpedanz bei Sicherung

Sicherung gG nach **Zeitvorgabe** (z. B. in 5 s abschalten): Der zugehörige Abschaltstrom $I_a$ wird aus der **Strom-Zeit-Kennlinie** der Sicherung beim Zeitwert 5 s abgelesen; nicht aus Faustwerten.

$$Z_{S,max}=\frac{U_0}{I_a}$$

Beispiel (Platzhalterwert, in der Aufgabe aus der Kennlinie ablesen): $I_a=190\ \text{A}$ → $Z_{S,max}=230/190=1{,}21\ \Omega$. Messwert $Z_S\le Z_{S,max}$ nachweisen. Abschaltzeit **5 s** gilt im TN-Netz für Verteilerstromkreise und Stromkreise > 32 A; für Endstromkreise ≤ 32 A gilt **0,4 s** (Tabelle in [[07_Schutzeinrichtungen-Elektroschutz-Ex-IP]] A1.4).
