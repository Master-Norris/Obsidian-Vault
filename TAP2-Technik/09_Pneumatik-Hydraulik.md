---
tags: [TAP2, Pneumatik, Hydraulik, Elektropneumatik, Zylinder, Ventile, FuSy, Systementwurf]
stand: 2026-11-30
---

# Pneumatik und Hydraulik (Lesen, Rechnen, Prüfen)

Zurück zu [[00_Index-Systementwurf-FuSy]] · Aktorik-Auswahl: [[05_Systementwurf]] (Abschnitt 5) · Elektrischer Teil (Magnetventilansteuerung, Schütze, Relais): [[10_Schuetzsteuerungen-Stromlaufplaene]] · Fehlersuche allgemein: [[04_Funktions-und-Systemanalyse]] (Abschnitt 1) · Schaltpläne und SPS: [[08_SPS-Programmierung-GRAFCET]]

Pneumatik/Hydraulik erscheint in beiden Prüfungsbereichen (Lernfeld 6 und 8 des Rahmenlehrplans: Pneumatik-/Hydraulikpläne, Servoventile). Typische Aufgaben: Schaltplan ergänzen, Kraft/Geschwindigkeit/Luftverbrauch rechnen, Bauteile bezeichnen, Fehlerursache bestimmen. Alle Beispiele sind eigene Zahlen.

## 1 Größen und Formeln

| Größe | Formel | Hinweis |
|---|---|---|
| Druck | $p=\dfrac{F}{A}$ | 1 bar = $10^5$ Pa = 0,1 MPa; Manometer zeigen **Überdruck** |
| Kolbenfläche (Ausfahren) | $A=\dfrac{\pi\,d^2}{4}$ | $d$ = Kolbendurchmesser |
| Ringfläche (Einfahren) | $A_{ring}=\dfrac{\pi\,(D^2-d_{St}^2)}{4}$ | $D$ Kolben, $d_{St}$ Kolbenstange |
| Kolbenkraft | $F=p\cdot A\cdot\eta$ | $\eta\approx0{,}9$ (Reibung, Dichtungen) |
| Geschwindigkeit | $v=\dfrac{\dot V}{A}$ | $\dot V$ Volumenstrom **am Zylinder** |
| Luftverbrauch je Hub | $V_N=A\cdot s\cdot\dfrac{p_e+p_{amb}}{p_{amb}}$ | $p_{amb}\approx1{,}013$ bar; Ergebnis in **Normvolumen** |
| Hydraulikleistung | $P_{hyd}=p\cdot\dot V$ ; mit $p$ in bar, $\dot V$ in l/min: $P[\text{kW}]=\dfrac{p\cdot\dot V}{600}$ | Antriebsleistung $P_{an}=P_{hyd}/\eta_{ges}$ |
| Kontinuität | $A_1\,v_1=A_2\,v_2$ | gilt auch im Zylinder |

**Beispiel Pneumatikzylinder** (eigene Zahlen): $D=50$ mm, Kolbenstange $d_{St}=20$ mm, $p=6$ bar, $\eta=0{,}9$, Hub $s=200$ mm.

- $A=\dfrac{\pi\cdot0{,}05^2}{4}=1{,}963\cdot10^{-3}\ \text{m}^2$ → $F_{aus}=6\cdot10^5\cdot1{,}963\cdot10^{-3}\cdot0{,}9\approx1\,060\ \text{N}$
- $A_{ring}=\dfrac{\pi\,(0{,}05^2-0{,}02^2)}{4}=1{,}649\cdot10^{-3}\ \text{m}^2$ → $F_{ein}\approx890\ \text{N}$ (**kleiner**, weil Stange die Fläche verringert)
- Luftverbrauch: Faktor $\dfrac{6+1{,}013}{1{,}013}=6{,}92$; Ausfahren $1{,}963\cdot10^{-3}\cdot0{,}2\cdot6{,}92\cdot1000=2{,}72$ l, Einfahren $2{,}28$ l → **5,0 l je Doppelhub**; bei 12 Doppelhüben/min **60 l/min** (Normliter).
- Geschwindigkeit bei $\dot V=12$ l/min am Zylinder: $v=\dfrac{12/60\,000}{1{,}963\cdot10^{-3}}=0{,}10\ \text{m/s}$.

**Beispiel Hydraulikzylinder:** $D=63$ mm, $p=160$ bar, $\eta=0{,}95$: $A=3{,}117\cdot10^{-3}\ \text{m}^2$, $F=160\cdot10^5\cdot3{,}117\cdot10^{-3}\cdot0{,}95\approx47{,}4\ \text{kN}$. Pumpe $\dot V=12$ l/min: $P_{hyd}=\dfrac{160\cdot12}{600}=3{,}2$ kW, bei $\eta_{ges}=0{,}8$ → $P_{an}=4{,}0$ kW (Motorleistung wählen: [[02_Frequenzumrichter-Antriebe]]).

Pneumatik: Medium **komprimierbar**, schnell, sauber, begrenzter Druck (6…8 bar), Geschwindigkeit schwankt mit Last. Hydraulik: Öl **praktisch inkompressibel**, sehr große Kräfte (bis > 300 bar), genaues Positionieren/Halten, aber Leckage-/Ölproblematik und höhere Kosten.

## 2 Schaltzeichen und Kennzeichnung (DIN ISO 1219-1/-2)

- **Wegeventil „n/m“**: n Anschlüsse, m Schaltstellungen (3/2, 5/2, 5/3, 4/3). Jede Stellung = ein Kästchen; Pfeile zeigen Strömungsrichtung, Querstriche (⊤) gesperrte Wege.
- **Anschlüsse Pneumatik (ISO 5599/DIN ISO 1219):** **1** Druckluft (P) · **2, 4** Arbeitsanschlüsse (A, B) · **3, 5** Entlüftung (R, S) · Steueranschlüsse: **12** verbindet 1→2, **14** verbindet 1→4, **10** hebt Durchgang 1 auf. Hydraulik: P Pumpe, T Tank, A/B Arbeitsanschlüsse, L Leckölanschluss.
- **Betätigungen:** Handhebel, Taster, Rolle (mechanisch), Magnet (elektrisch, **Y…**), pneumatisch/hydraulisch (Druck, Steuerleitung), Feder (Rückstellung), Federzentrierung (5/3).
- **Zylinder:** einfachwirkend (eine Druckseite + Feder) oder doppeltwirkend; **Endlagendämpfung** (einstellbar); Magnet-Kolben für Reed-/Hall-Sensoren.
- **Bauteilkennzeichnung im Schaltplan (DIN ISO 1219-2):** Kennzahl des Steuerungskreises + Buchstabe + laufende Nummer: **A** Antrieb/Zylinder (1A1), **V** Ventil (1V1), **S** Signalglied (1S1), **Z** Energieversorgung/Wartungseinheit (0Z1). Die Zahl vor dem Buchstaben ist der Kreis, 0 = Energieversorgung.
- **Wartungseinheit:** Filter (mit Kondensatablass) → Druckregelventil mit Manometer → (Öler nur wenn nötig) → Absperrventil. Druckluftqualität nach ISO 8573-1 (Partikel, Feuchte, Öl).

## 3 Grundschaltungen

| Aufgabe | Lösung |
|---|---|
| Einfachwirkender Zylinder ansteuern | 3/2-Wegeventil (Feder zurück) |
| Doppeltwirkender Zylinder ansteuern | 5/2-Wegeventil |
| **Geschwindigkeit** einstellen | **Drossel-Rückschlagventil in der Abluft** (Abluftdrosselung) – gleichmäßige Bewegung; Zuluftdrosselung nur bei einfachwirkenden/kleinen Zylindern |
| **Schnellentlüftung** | Schnellentlüftungsventil direkt am Zylinder, Abluft entweicht ohne Umweg über das Wegeventil → schnellere Kolbenbewegung |
| ODER-Verknüpfung | Wechselventil |
| UND-Verknüpfung | Zweidruckventil |
| Zeitverzögerung (Einschaltverzögerung) | **3/2-Ventil + Drossel-Rückschlagventil + Speichervolumen** (pneumatisches Zeitglied) |
| **Selbsthaltung/Speicher** | 5/2-Impulsventil (**bistabil**, hält letzte Stellung) |
| Druck absichern | Druckbegrenzungs-/Druckregelventil, Sicherheitsventil |

**Pneumatische Zeitverzögerung (Aufgabentyp „Schaltplan ergänzen“):** Der Taster steuert über das Zeitglied das Hauptventil. Erst wenn der Speicher über die Drossel genug Druck aufgebaut hat, schaltet das Hauptventil und der Zylinder fährt aus. Taster **mindestens** die eingestellte Zeit betätigt halten; bei Dauerbetätigung bleibt der Zylinder ausgefahren, bis der Taster losgelassen wird (nicht automatisch wiederholend).

**Signalüberschneidung:** Liegen an einem Steuerventil beide Steuersignale gleichzeitig an, bleibt das Ventil in der vorherigen Stellung bzw. schaltet nicht. Abhilfe: Impulsgabe (Rollenhebel mit Leerrücklauf), Umschaltventil oder Speicher-Schrittschaltung; elektrisch in der SPS-Schrittkette gelöst.

## 4 Elektropneumatik

| Bauteil | Wichtig |
|---|---|
| **Magnetventil monostabil** (Einzelspule + Feder) | fällt bei Spannungsausfall in Grundstellung → **definierte Sicherheitsstellung** |
| **Magnetventil bistabil** (Doppelspule, Impulsventil) | behält Stellung bei Spannungsausfall; nie beide Spulen gleichzeitig bestromen (Verriegelung) |
| Spule Y… | Ansteuerung 24 V DC vom SPS-Ausgang (Strom ≤ Ausgangsbelastbarkeit, sonst Koppelrelais) |
| Endlagensensor | Reed/Hall am Zylinder oder induktiver Näherungsschalter, PNP/NPN beachten ([[04_Funktions-und-Systemanalyse]] 2.5) |
| Drucksensor / Druckschalter | Mindestdruck überwachen, Meldung an SPS |

Beispiel: Ein Zylinder mit 5/2-Magnetventil Y1, Endlage hinten B1, vorne B2. Programm: *Start ∧ B1 → Y1 setzen; B2 → Y1 zurück (monostabil: Y1 := 0)*. Soll bei Spannungsausfall eingefahren werden → monostabiles Ventil mit Federrückstellung.

## 5 Hydraulik: Aufbau und Besonderheiten

- **Aggregat:** Tank, Pumpe (Konstant- oder Verstellpumpe), Motor, Filter, **Druckbegrenzungsventil** (Systemschutz), Manometer, Kühler/Heizer.
- **Wegeventile** (Magnet-, Servo- oder Proportionalventil): Proportional-/Servoventile regeln Richtung **und** Durchfluss stufenlos (Lageregelung, Antriebssysteme Lernfeld 8).
- **Sperrventile/Rückschlagventile, Lastsicherung** (Bohrung gegen Absinken), Speicher (Druckspeicher) puffert Spitzen.
- **Sicherheit:** Vor Arbeiten **Druck ablassen** (auch Speicher), Systeme gegen unbeabsichtigte Bewegung sichern; Hochdruckstrahl kann Haut durchdringen; Öl umweltgerecht entsorgen. Pneumatik: vor Arbeiten **entlüften**, Restdruck im Zylinder und Speicher beachten.

## 6 Fehlersuche an Zylindern

| Symptom | mögliche Ursache | Prüfung |
|---|---|---|
| Zylinder fährt nicht aus | kein/zu niedriger Druck, Ventil nicht angesteuert (Spule defekt, SPS-Ausgang), mechanische Blockade, Schlauch abgeknickt | Manometer, Handhilfsbetätigung am Ventil, Ausgang prüfen |
| Zylinder fährt zu langsam | Drossel zu weit zu, Leckage, Filter verstopft, Schlauch/Querschnitt zu klein | Drossel öffnen, Dichtheit prüfen |
| Zylinder fährt ruckartig / stick-slip | zu geringe Schmierung, Dichtungsverschleiß, falsche Drosselung (Zuluft statt Abluft) | Abluftdrosselung |
| Endlage wird nicht gemeldet | Sensor verstellt/defekt, Magnetring fehlt, Verdrahtung | Sensor-LED, Abstand, Signal im Programm |
| Zylinder bleibt in Endlage nicht stehen | Dichtungsverschleiß, bistabil/monostabil verwechselt | Ventiltyp, Leckage |
| Druckabfall | Leckage (Zischen), Kupplung/Schlauch undicht | Lecksuchspray, Manometer |

Vorgehen immer: Symptom → Energie (Druck, 24 V) → Signal (Sensor, Ausgang) → Ventil → Zylinder/Mechanik → Last; Halbierungsmethode wie in [[04_Funktions-und-Systemanalyse]] Abschnitt 1.

## 7 Selbsttest

1. Warum ist die Einfahrkraft kleiner als die Ausfahrkraft? → Ringfläche kleiner (Kolbenstange).
2. $D=50$ mm, 6 bar, $\eta=0{,}9$: $F_{aus}$? → ca. 1 060 N.
3. Welche Drosselung bei doppeltwirkenden Zylindern? → Abluftdrosselung.
4. Was passiert bei Spannungsausfall bei monostabilem/bistabilem Magnetventil? → Grundstellung / bleibt in letzter Stellung.
5. Pumpe 12 l/min bei 160 bar: hydraulische Leistung? → 3,2 kW.
