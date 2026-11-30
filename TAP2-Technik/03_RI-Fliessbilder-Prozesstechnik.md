---
tags: [TAP2, RI-Fließbild, Prozesstechnik, Regelungstechnik, Messtechnik, FuSy, Systementwurf]
stand: 2026-11-30
---

# R&I-Fließbilder, Prozessmesstechnik und Regelkreis

Zurück zu [[00_Index-Systementwurf-FuSy]] · Antriebe (Pumpe/Verdichter/Rührer): [[02_Frequenzumrichter-Antriebe]] · Feldbus PA/IO-Link: [[06_Bussysteme-Feldbus-Industrial-Ethernet]] · Ex-Schutz: [[07_Schutzeinrichtungen-Elektroschutz-Ex-IP]] (Teil D) · Skalierung: [[04_Funktions-und-Systemanalyse]]

## 1 Fließbildarten (verfahrenstechnische Anlagen)

| Fließbild | Inhalt | Zweck |
|---|---|---|
| Grundfließbild (Blockschema) | Prozessschritte als Blöcke, Hauptströme | Überblick |
| Verfahrensfließbild | Apparate, Hauptleitungen, Stoffströme, Bilanzdaten | Verfahrensentwurf |
| **R&I-Fließbild** (Rohrleitungs- und Instrumentenfließbild, engl. P&ID) | alle Apparate, Rohrleitungen, Armaturen, Antriebe **und** Mess-, Steuer- und Regeleinrichtungen (PLT-Stellen) | Planung, Aufbau, Inbetriebnahme, Instandhaltung, Fehlersuche |

Normen: **DIN EN ISO 10628-1/-2** (Fließschemata verfahrenstechnischer Anlagen: Regeln und graphische Symbole), **DIN EN 62424** (Darstellung von Aufgaben der Prozessleittechnik im R&I-Fließbild, löste DIN 19227 ab), **DIN EN ISO 14617** (Graphische Symbole für Schaltpläne/Fließbilder). Ausgabestände vor der Prüfung kurz prüfen; in der Prüfung ist immer eine **Legende** beigefügt.

## 2 Symbole im R&I-Fließbild

### 2.1 Linien

| Linie | Bedeutung |
|---|---|
| dicke durchgezogene Linie | Hauptproduktleitung (Rohrleitung) |
| dünne durchgezogene Linie | Nebenleitung, Hilfsleitung, Energie |
| gestrichelte/dünne Linie | Mess-/Steuer-/Signalleitung (elektrisch/pneumatisch) |
| Pfeil an Linie | Strömungsrichtung |
| Kennzeichnung an der Leitung | Nennweite **DN** (z. B. DN 80), Nenndruck **PN**, Werkstoff, Medium |

### 2.2 Apparate und Armaturen (typisch)

| Symbol/Element | Beschreibung |
|---|---|
| Behälter / Tank | Rechteck mit gewölbten Böden; Kennzeichen z. B. **B** |
| Kreiselpumpe | Kreis mit Auslass-Dreieck; Antrieb **M** (Motor) |
| Verdichter (Kolben/Turbo) | Kreis mit Zahnrad/Dreieck, je nach Bauart |
| Rührer (z. B. Scheibenrührer) | Welle mit Rührorgan im Behälter, Antriebsmotor oben |
| Wärmeübertrager (Wärmetauscher) | Kreis/Rechteck mit zwei Strömen, Schlangensymbol |
| **Ventil/Absperrarmatur** | zwei Dreiecke Spitze an Spitze („Schmetterlingssymbol“) |
| **Regelventil** | Ventilsymbol + Membranantrieb (Halbkreis) darüber + Stellungsregler |
| **Sicherheitsventil** (gegen Überdruck) | Winkelventil mit Feder, öffnet ab Ansprechdruck |
| Rückschlagventil/-klappe | Absperrung gegen Rückströmung |
| Kugelhahn, Klappe, Schieber | Handarmaturen mit Handantriebssymbol (T-Form) |
| Filter/Sieb | Strichdreieck/Netz in Leitung |
| Messblende, Mess-Sonde | Messstelle in der Leitung |

Antriebsarten am Ventil: Handantrieb · Membran-/Kolbenantrieb pneumatisch · Motorantrieb · Magnetantrieb. **Sicherheitsstellung:** **FC** (fail close, Federkraft schließt bei Energieausfall) / **FO** (fail open, öffnet) / FL (fail last).

### 2.3 PLT-Stelle (PCE-Aufgabe) – Kennzeichnung

PLT-Stellen = Mess-, Steuer- und Regelaufgaben der Prozessleittechnik (PLT). Die Norm **DIN EN 62424 (VDE 0810-24:2017-12, = IEC 62424:2016)** spricht von **PCE-Aufgaben** (**P**rocess **C**ontrol **E**ngineering) und hat die frühere DIN 19227 abgelöst; im Alltag sind „PLT-Stelle“ und „PCE-Stelle“ gleichbedeutend. Darstellung im R&I-Fließbild: **Kreis (Symbol) mit Buchstabencode oben und Nummer unten**.

| Position im Symbol | Beispiel | Bedeutung |
|---|---|---|
| 1. Buchstabe | **F** | gemessene/aufgabenbestimmende Größe |
| Folgebuchstaben | **I R C** | Verarbeitung/Funktion (Anzeige, Registrierung, Regelung …) |
| Zahl | 218 | laufende Nummer/Kreisnummer, ggf. Anlagenbereich |

**Erstbuchstaben (Messgröße)** – Auswahl, DIN EN 62424 / ISA-Konvention:

| Buchstabe | Messgröße | Buchstabe | Messgröße |
|---|---|---|---|
| **F** | Durchfluss (Flow) | **T** | Temperatur |
| **L** | Füllstand (Level) | **P** | Druck (Pressure) |
| **Q** | Qualität/Analyse (pH, Leitfähigkeit …) | **D** | Dichte |
| **W** | Gewicht/Masse | **S** | Geschwindigkeit, Drehzahl, Frequenz (Speed) |
| **E** | elektrische Größe | **H** | Handeingabe/-eingriff |
| **G** | Abstand, Länge, Stellung | **K** | Zeit |
| **M** | Feuchte | **V** | Viskosität/Schwingung |

**Folgebuchstaben (Funktion):**

| Buchstabe | Funktion |
|---|---|
| **I** | Anzeige (Indication) |
| **R** | Registrierung (Recording, Protokoll/Archiv) |
| **C** | Regelung (Control) – Regelfunktion mit Stellsignal |
| **A** | Alarm / Meldung (Grenzwertmeldung, Störung) |
| **S** | Schalten, binäre Steuerung (Switch) |
| **Z** | Sicherheits-/Not-Eingriff (in der Norm als Schutz-/Notfunktion gekennzeichnet) |
| **H / L** | Grenzwert hoch / niedrig (HH, LL = Alarmgrenzen) |

Beispielcodierung (eigene Beispiele): **TIRC 10.35** = Temperaturmessung mit Anzeige, Registrierung und Regelung, Ort der Bedienung zentral; **FIC 218** = Durchflussmessung mit Anzeige und Regelung; **LSH 30** = Füllstand, Schalter, Grenzwert hoch; **PSA** = Drucküberwachung mit Alarm.

**Ort der Bedienung/Beobachtung** (Darstellung der PLT-Stelle):

| Darstellung | Ort |
|---|---|
| Kreis, **kein Strich** | Feld/Vor-Ort-Gerät (am Behälter, an der Leitung) |
| Kreis mit **durchgehendem waagerechtem Strich** | Leitstand/Leitwarte, zentrale Warte (PLS) |
| Kreis mit **gestricheltem Strich** | Hilfs-/Nebenraum, Schaltraum, örtlicher Leitstand |
| weitere Sonderformen (z. B. Quadrat im Kreis, Sechseck) | Rechenfunktion/Leitsystem – Bedeutung nur nach **Legende der Aufgabe**, nicht auswendig |

Entscheidend in der Prüfung: **Legende lesen**. Typische Fragen: „Was bedeutet PCE 10.35?“ – Temperaturregelung mit Anzeige und Registrierung im zentralen Leitstand; „PCE 10.60: Regelventil, Ort der Bedienung zentraler Leitstand“.

### 2.4 Typische Leseaufgaben
1. **Symbole zuordnen:** Verdichter, Rührer, Sicherheitsventil, Wärmeübertrager.
2. **PLT-Stellen beschreiben:** Messgröße, Funktion, Ort.
3. **Wirkungsweg beschreiben:** Sensor → Messumformer → Regler (SPS/PLS) → Stellglied (Regelventil/FU-Pumpe).
4. **Strömungsweg verfolgen:** Welche Ventile müssen offen/geschlossen sein, um Behälter A mit Medium zu befüllen? Geschlossene Ventile (ausgefüllt) blockieren.
5. **Ergänzungen planen:** z. B. Volumenstrommessung vor dem Regelventil mit Anzeige und Registrierung in der Leitwarte = FIR (Messstelle + Signalweg zum Leitsystem einzeichnen).

## 3 Prozessgrößen messen: Verfahren und Formeln

### 3.1 Durchfluss

$$\dot V = A\cdot v = \frac{\pi\, d^2}{4}\cdot v\qquad \dot m = \rho\cdot\dot V\qquad A_1 v_1 = A_2 v_2\ \ (\text{Kontinuität})$$

**Beispiel (eigene Zahlen):** Rohr $d=50$ mm, $v=2{,}5$ m/s:
$A=\dfrac{\pi\cdot0{,}05^2}{4}=1{,}9635\cdot10^{-3}\ \text{m}^2$ → $\dot V = 4{,}909\cdot10^{-3}\ \text{m}^3/\text{s}=17{,}67\ \text{m}^3/\text{h}=17\,671\ \text{L/h}$.

Umrechnung: $1\ \text{m}^3/\text{s}=3600\ \text{m}^3/\text{h}=3{,}6\cdot10^6\ \text{L/h}$. Halber Durchmesser → der Querschnitt sinkt auf **ein Viertel**; bei gleichem Volumenstrom steigt die Strömungsgeschwindigkeit auf das **Vierfache** ($v\sim1/d^2$).

| Verfahren | Prinzip | Medium/Einsatz | Hinweis |
|---|---|---|---|
| **MID** (magnetisch-induktiv) | Induktionsspannung $U = k\cdot B\cdot d\cdot v$ | **leitfähige Flüssigkeiten** (≥ ca. 5 µS/cm), kein Gas | keine Drosselstelle, Rohr muss voll sein; Ein-/Auslaufstrecke nach Herstellerangabe |
| **Coriolis** | Rohrschwingung → Massestrom, Dichte | Flüssigkeit/Gas, hohe Genauigkeit | teuer |
| **Vortex** | Wirbelablösefrequenz $\sim v$ | Dampf/Gas/Flüssigkeit | Mindestgeschwindigkeit |
| **Ultraschall** | Laufzeitdifferenz | Flüssigkeit/Gas, auch aufschnallbar | Luftblasen stören |
| **Wirkdruck** (Blende, Venturi, Staudruck) | $\dot V\sim\sqrt{\Delta p}$ | Gas/Dampf/Flüssigkeit | Druckverlust, Wurzelziehen |
| **Schwebekörper** (Rotameter) | Auftrieb/Gleichgewicht | Anzeige vor Ort | mechanisch |
| **Strömungswächter** (Grenzwert) | Stau-/Kalorimetrisch | Überwachung (Ist Strömung ja/nein) | nur Schaltsignal |

**Ein-/Auslaufstrecken:** Messgeräte benötigen gerade, ungestörte Rohrstrecke vor (z. B. 5…10 × DN) und hinter (≈ 2…5 × DN) dem Einbauort, damit das Strömungsprofil ausgebildet ist. Die genauen Längen stehen im Datenblatt/der Aufgabe (Tabelle der Norm-Rohrdurchmesser).

**Warum Messwert kleiner als berechnet?** Reibungsverluste, Querschnittsverengung (Ablagerungen), teilgefüllte Leitung, Leckage, Messfehler/Kalibrierung, Medium nicht vollständig leitfähig/Luftblasen.

### 3.2 Füllstand

| Verfahren | Prinzip | Hinweis |
|---|---|---|
| **Hydrostatik** (Drucksensor am Behälterboden) | $p=\rho\,g\,h$ ⇒ $h=\dfrac{p}{\rho g}$ | Dichte muss bekannt/konstant; überlagerter Druck im geschlossenen Behälter: Differenzdruck |
| Radar (FMCW 80 GHz) | Laufzeit der Mikrowelle | berührungslos, auch Dampf/Schaum |
| Ultraschall | Echolaufzeit | schlechter bei Dampf/Schaum |
| Kapazitiv | Kapazität ändert sich mit Füllhöhe (Dielektrizitätszahl) | kontinuierlich oder Grenzstand |
| Vibrationsgrenzschalter | Gabel schwingt frei/gedämpft | Grenzstand (voll/leer) |
| Schwimmer/Magnet | mechanisch | einfach |
| Wägezelle (DMS) | Gewicht | unabhängig vom Medium |

**Beispiel:** Wasser ($\rho=1000\ \text{kg/m}^3$), $h=3$ m: $p=1000\cdot9{,}81\cdot3=29\,430\ \text{Pa}=0{,}294\ \text{bar}$.

### 3.3 Druck

$$p=\frac{F}{A}\qquad 1\ \text{bar}=10^5\ \text{Pa}=100\ \text{kPa}\qquad p_{abs}=p_{\ddot u}+p_{amb}$$

| Sensorprinzip | Wirkung |
|---|---|
| Piezoresistiv / **DMS** (Dehnungsmessstreifen) | Membran verformt sich, Widerstandsänderung → Brückenspannung |
| **Piezoelektrisch** | Kraft verschiebt Ladungen im Kristall → Ladung/Spannung; **nur für dynamische Drücke** (Ladung fließt ab), braucht Ladungs-/Messverstärker, keine Hilfsenergie am Aufnehmer, hohe Steifigkeit, temperaturunempfindlich |
| Kapazitiv | Membranabstand ändert Kapazität |
| Bourdon-/Plattenfeder | mechanisch, Anzeige vor Ort |

**Wheatstone-Brücke / DMS:**

$$U_D = U_B\left(\frac{R_2}{R_1+R_2}-\frac{R_4}{R_3+R_4}\right)$$

Viertelbrücke (ein DMS aktiv): $U_D\approx U_B\cdot\dfrac{k\,\varepsilon}{4}$ · Halbbrücke: $\dfrac{k\,\varepsilon}{2}$ · **Vollbrücke**: $k\,\varepsilon$ (höchste Empfindlichkeit, Temperatur kompensiert; $k\approx2$).

### 3.4 Temperatur

| Fühler | Prinzip | Daten |
|---|---|---|
| **Pt100** | Platin-Widerstand, $R(\vartheta)=R_0\,(1+\alpha\,\vartheta)$ | $R_0=100\ \Omega$ bei 0 °C, $\alpha\approx3{,}85\cdot10^{-3}\ \text{K}^{-1}$, Bereich ca. −200…+600 °C, **Vierleiterschaltung** eliminiert Leitungswiderstand |
| Pt1000 | wie Pt100, 1000 Ω | weniger Leitungseinfluss, kleinerer Messstrom |
| NTC / PTC | Halbleiterwiderstand | nichtlinear, günstig |
| **Thermoelement** (Typ K: NiCr–Ni) | Seebeck-Spannung | Vergleichsstelle notwendig, bis > 1000 °C |
| Bimetall/Kapillar | mechanisch | vor-Ort |

Pt100 Vor-/Nachteile: **Genauer** bei kleinem Messstrom (weniger Eigenerwärmung), aber höherer Preis (reines Platin). Hoher Messstrom → Eigenerwärmung → Messfehler. Dünnschicht (schnell, günstiger) vs. Drahtwiderstand (stabil, genauer).

Messumformer für Pt100 häufig 4…20 mA oder 0…10 V in einem Temperaturbereich (z. B. 0…150 °C ↔ 4…20 mA):

$$I=4\ \text{mA}+\frac{\vartheta-\vartheta_{min}}{\vartheta_{max}-\vartheta_{min}}\cdot16\ \text{mA}$$

Siehe [[04_Funktions-und-Systemanalyse]] für Skalierung auf SPS-Eingänge.

## 4 Regelkreis im Prozess

```mermaid
flowchart LR
    W["Führungsgröße w<br/>(Sollwert)"] --> D(("Σ"))
    D -->|"Regeldifferenz e = w − x"| R["Regler"]
    R -->|"Stellgröße y"| ST["Stellglied<br/>Regelventil / FU"]
    ST --> S["Regelstrecke<br/>Behälter, Rohr, Wärmetauscher"]
    S -->|"Regelgröße x"| M["Messeinrichtung<br/>Sensor + Messumformer"]
    M -->|"Rückführung"| D
    Z["Störgröße z"] --> S
```

Begriffe: **Regeln** = geschlossener Wirkungsablauf (Rückführung), **Steuern** = offener Wirkungsablauf. Regeldifferenz $e=w-x$; Stellgröße $y$; Störgröße $z$.

### 4.1 Regelstrecken

| Typ | Verhalten | Beispiele |
|---|---|---|
| **P-Strecke ohne Ausgleich** (I-Strecke) | Ausgang integriert Eingang, läuft weg | Füllstand ohne Abfluss, Behälter füllen |
| **P-Strecke mit Ausgleich** (PT1/PTn) | Ausgang nähert sich Endwert | Temperatur, Durchfluss, Druck mit Abfluss |
| Totzeitstrecke | verzögerter Beginn $T_t$ | Förderband, Rohrleitung (Transportzeit) |

Kennwerte aus der Sprungantwort (**Wendetangenten-Verfahren**): Verzugszeit $T_u$, Ausgleichszeit $T_g$, Streckenverstärkung $K_S=\dfrac{\Delta x}{\Delta y}$.

**Regelbarkeit:**
- $T_g/T_u > 10$ → **gut** regelbar
- $3<T_g/T_u<10$ → noch regelbar
- $T_g/T_u<3$ → **schwer** regelbar

### 4.2 Reglertypen

| Regler | Verhalten | Regelgeschwindigkeit | bleibende Regelabweichung |
|---|---|---|---|
| **P** | $y=K_P\cdot e$ – Stellgröße proportional zur Regeldifferenz | schnell | **ja** |
| **I** | $y=\dfrac{1}{T_I}\int e\,dt$ – definierte Änderungsgeschwindigkeit der Stellgröße | langsam | **nein** (regelt Abweichung aus) |
| **D** | $y=K_P\,T_V\,\dot e$ – reagiert auf Änderungsgeschwindigkeit der Regeldifferenz | sehr schnell (nur Dynamik) | allein nicht einsetzbar |
| **PI** | P + I | mittel-schnell | **nein** |
| **PID** | P + I + D | sehr schnell, Dämpfung | **nein** |

Stetige Regler können im Stellbereich **jeden** Wert annehmen (P, I, PI, PID), **unstetige** (Zwei-/Dreipunktregler) nur feste Werte (z. B. Heizung ein/aus mit Hysterese).

Einstellregeln:
- **Ziegler-Nichols (Schwingversuch):** $K_{krit}$, $T_{krit}$ ermitteln; PID: $K_P=0{,}6\,K_{krit}$, $T_N=0{,}5\,T_{krit}$, $T_V=0{,}125\,T_{krit}$ · PI: $K_P=0{,}45\,K_{krit}$, $T_N=0{,}85\,T_{krit}$ · P: $K_P=0{,}5\,K_{krit}$.
- **Chien-Hrones-Reswick** (aus $T_u$, $T_g$, $K_S$): z. B. PI, Störverhalten ohne Überschwingen: $K_P=\dfrac{0{,}6\,T_g}{K_S\,T_u}$, $T_N=4\,T_u$; Führungsverhalten ohne Überschwingen: $K_P=\dfrac{0{,}35\,T_g}{K_S\,T_u}$, $T_N=1{,}2\,T_g$ (Faustwerte, in der Prüfung wird die Formel i. d. R. vorgegeben).
- Nachstellzeit $T_N$: Zeit, die der I-Anteil benötigt, um die Wirkung des P-Anteils zu wiederholen (aus Sprungantwort ablesen).
- Qualitätsmerkmale: **Überschwingweite**, Anregelzeit, Ausregelzeit, bleibende Regeldifferenz.

### 4.3 Fehler im Regelkreis (Ursachenliste)
- Änderung der **Streckenparameter**: Verkrustungen, Beläge, veränderte Wärmeübergänge, Verkalkung/Verstopfung der Rohre.
- **Sensor/Messkette:** Alterung, Drift, Fehlerhafte Kalibrierung, Verdrahtung (Wackelkontakt), falsche Skalierung.
- **Stellglied:** Ventil klemmt, verschlissen, falscher Hub, Stellungsregler dejustiert, Pumpe/FU Leistungsgrenze.
- **Undichtigkeit** im Rohrsystem, Lufteinschlüsse.
- **Regler:** falsche Parameter ($K_P$ zu groß → Schwingen, $T_N$ zu klein → Schwingneigung), falsche Wirkrichtung (direkt/invers), Anti-Windup.
- Maßnahmen: Rohrleitung/Dichtheit prüfen, Behälter reinigen, Regelventil überprüfen/nachjustieren, **Regelkreis neu optimieren**, Sensor austauschen/kalibrieren.

## 5 Sicherheit in verfahrenstechnischen Anlagen (Kurzüberblick)

| Thema | Inhalt |
|---|---|
| Überdruck | **Sicherheitsventil**/Berstscheibe gegen unzulässig hohen Druck; Druckgeräte (Druckgeräterichtlinie 2014/68/EU), Prüfungen nach **BetrSichV** |
| Explosionsschutz (ATEX 2014/34/EU, 1999/92/EG, GefStoffV) | Zonen **0/1/2** (Gas), **20/21/22** (Staub); **eigensichere** Stromkreise (Ex i) z. B. PROFIBUS PA; Zündschutzarten Ex d, e, i, p, n → Details [[07_Schutzeinrichtungen-Elektroschutz-Ex-IP]] Teil D |
| Leckage/Auslaufen | Auffangwannen, Füllstandsüberwachung (LSH, LSHH) |
| Verriegelungen | Ventile/Pumpen nur bei gültigen Randbedingungen, SPS-Interlocks |
| SIS/Schutzeinrichtungen | PLT-Schutzeinrichtungen nach IEC 61511 (SIL) für Prozessindustrie; Maschinen: DIN EN ISO 13849-1 (PL) → [[05_Systementwurf]] |

## 6 Automatisierungspyramide / Leitsysteme

```mermaid
flowchart TB
    E["ERP – Unternehmensebene"] --> MES["MES – Betriebsleitebene (Auftrag, Qualität)"]
    MES --> PLS["Prozessleit-/SCADA-Ebene (Leitwarte, HMI)"]
    PLS --> ST["Steuerungsebene (SPS/DCS)"]
    ST --> F["Feldebene (Sensoren, Aktoren, FU, Ventile)"]
```

- Feldebene: Sensoren, Aktoren (Feldbus/IO-Link/AS-i/HART/4–20 mA).
- Steuerungsebene: SPS/PLS führt Programme aus, regelt (PID).
- Leitebene: Visualisierung, Archivierung (**Registrierung**), Alarmmanagement, Bedienung/Beobachtung im **zentralen Leitstand**.
- HART: digitale Kommunikation auf dem 4…20-mA-Signal (Parametrierung/Diagnose).

## 7 Regelungsarten und Wirkungsplan (Verfahrenstechnik)

### 7.1 Regelungsarten im Verfahrenstechnik-Projekt

| Art | Merkmal | Beispiel |
|---|---|---|
| **Festwertregelung** | Sollwert konstant, Störungen ausregeln | Behältertemperatur 60 °C |
| **Folgeregelung** | Sollwert ändert sich zeitlich (Führungsverhalten) | Temperaturprogramm |
| **Verhältnisregelung** | Eine Größe folgt einer **Leitgröße** im festen Verhältnis; Leitgröße wird gemessen, nicht geregelt | Dosierung Komponente B = 0,5 · Durchfluss A |
| **Kaskadenregelung** | äußerer (Führungs-)Regler gibt Sollwert an inneren (Hilfs-)Regler, mehrere Messgrößen | Temperatur → Durchfluss des Heizdampfs |
| **Split-Range** | **ein** Regler, **zwei oder mehr Stellglieder** nacheinander, Stellbereich geteilt | pH-Regelung mit Säure- und Laugenventil |

Prüfungsformel zur Erklärung: *Verhältnisregelung* = Zusammenhang zweier Größen. *Split-Range* = ein Reglerausgang teilt sich auf zwei Ventile. *Festwert* = konstanter Sollwert.

### 7.2 Split-Range am Beispiel pH-Neutralisation

Reglerausgang $y=0\ldots100\,\%$.

| Reglerausgang | Säureventil VC1 (Hub 0…450 mm) | Laugenventil VC2 (Hub 0…300 mm) |
|---|---|---|
| 0 % | **offen** (450 mm) | zu (0 mm) |
| 50 % (pH 7 erreicht) | **zu** (0 mm) | **zu** (0 mm) |
| 100 % | zu (0 mm) | **offen** (300 mm) |

Zwischen 0 und 50 % schließt VC1 linear, zwischen 50 und 100 % öffnet VC2 linear. Die Zuordnung (welches Ventil bei welcher Stellrichtung) hängt von der Wirkrichtung des Reglers ab. Bei der Aufgabe stets die Totzone um 50 % beachten, damit nie beide Ventile gleichzeitig öffnen. Hubverhältnis folgt der Konzentration: die stärkere Lauge braucht den kleineren Hub.

### 7.3 Wirkungsplan nach DIN IEC 60050-351 (englische Fachbegriffe)

| Größe / Element | Deutsch | Englisch |
|---|---|---|
| $w$ | Führungsgröße | reference variable (setpoint) |
| $x$ | Regelgröße | controlled variable |
| $e=w-x$ | Regeldifferenz | control error (deviation) |
| $y$ | Stellgröße | manipulated variable |
| $z$ | Störgröße | disturbance variable |
| $r$ | Rückführgröße | feedback variable |
| Regler | Regler | controller |
| Stellglied / Stellgerät | Stellglied | final controlling element (actuator) |
| Regelstrecke | Regelstrecke | controlled system (plant) |
| Messeinrichtung | Messeinrichtung | measuring device (sensor) |
| Vergleicher | Vergleichsstelle | comparator (summing point) |

Aufgabentyp: Wirkungsplan mit Buchstaben, dazu die Begriffe zuordnen. Reihenfolge im Kreis: $w\to e\to$ Regler $\to y\to$ Stellglied $\to$ Strecke $\to x\to$ Messeinrichtung $\to r\to$ Vergleicher; $z$ greift an der Strecke an.

## 8 Stellgeräte und Medien

### 8.1 Stellventil und Stellantrieb (Auswahlaufgabe)

| Kriterium | Entscheidung |
|---|---|
| **Sicherheitsstellung** bei Ausfall von Hilfsenergie/Signal | Feder **schließend** (stromlos/drucklos zu) z. B. Heizdampf, Brennstoff; Feder **öffnend** (stromlos auf) z. B. Kühlwasser |
| Stellkraft | Membran-/Kolbenantrieb pneumatisch, Gegendruck des Mediums beachten |
| Stellungsrückmeldung | Endlagenschalter, Stellungsregler (4–20 mA) |
| Kennlinie des Ventils | linear, **gleichprozentig** (gute Regelbarkeit großer Bereiche), Schnellöffnung (Auf/Zu) |
| Medium | Temperatur, Druck, Aggressivität: Werkstoff und Dichtung (Lauge/Säure: PTFE-/Edelstahl-/Kunststoffausführung) |

Die Begründung in der Prüfung immer aus der **Anlagensicherheit** ableiten: Was soll das Ventil bei Stromausfall tun?

### 8.2 Sicherheitsdatenblatt und Rohrleitung (Zusatzfrage)
Zu Chemikalien (Lauge/Säure) werden **GHS-Piktogramme, H-Sätze (Gefahr) und P-Sätze (Schutzmaßnahme)** im Sicherheitsdatenblatt gelesen. Rohrwerkstoff und Dichtung nach **Medienbeständigkeit** wählen, nicht verwendbar sind z. B. Aluminium oder verzinkter Stahl bei Lauge/Säure. Hersteller rät ab von Anwendungen mit Hautkontakt oder Lebensmittelkontakt.

## 9 Sensorik und Messtechnik: Ergänzungen

### 9.1 Grenzstandserfassung
Geeignete Sensoren: **Schwimmer**, **vibronischer Grenzschalter** (Schwinggabel), **kapazitiver** Sensor, **konduktiver** Sensor (leitfähige Medien), **optischer** Sensor, Ultraschall-Grenzschalter. Für Neutralisationsbehälter mindestens **zwei** (unterer und oberer Grenzwert), meist **drei** mit Überfüllschutz. Binäre Zuordnung: unten = 0/oben = 0 → leer; unten = 1/oben = 0 → normal; unten = 1/oben = 1 → voll; **unten = 0/oben = 1 ist unplausibel** → Fehler.

### 9.2 Ultraschall-Füllstand: Einbauhinweise
1. **Blockdistanz/Totzone** beachten: Sensor mit Mindestabstand über dem maximalen Füllstand montieren.
2. **Senkrecht** auf die Oberfläche ausrichten, nicht über dem Zulaufstrahl, Rührer oder Einbauten; **Mindestabstand zur Behälterwand**; Schaum, Dampf und Temperatur beeinflussen die Messung.

Normierung: Füllhöhe $FH=H-d$, mit Echolaufzeit-Abstand $d$; Umrechnung $FH=\dfrac{Z-OG}{UG-OG}\cdot\left(FH_{max}\right)$ analog zur Skalierung in [[04_Funktions-und-Systemanalyse]] Abschnitt 2; Grenzwerte vorher als INT bestimmen.

### 9.3 Induktive Durchflussmessung (MID)
Prinzip Faraday: $U_i=B\cdot d\cdot v$ (Spannung proportional zur Strömungsgeschwindigkeit $v$). **Vorteile ggü. Normblende:** kein Druckverlust, keine bewegten Teile, unabhängig von Dichte/Viskosität/Temperatur, geradliniges Messsignal, bidirektional. Voraussetzung: Medium **leitfähig** (Wasser, Lauge, Säure), nicht für Öle, Gase.

### 9.4 Kapazitive Sensoren
Aktive Fläche bildet mit der Gegenelektrode (Referenz) einen **Kondensator**, das Medium ändert $\varepsilon_r$ → Kapazität. Einstellbare Empfindlichkeit/Hysterese: Bei konstantem Füllstand stabil; sinkende Schaltfrequenz verlangsamt die Reaktion bei steigendem/sinkendem Pegel.
