---
tags: [TAP2, Antriebe, Frequenzumrichter, Motor, Typenschild, FuSy, Systementwurf]
stand: 2026-11-30
---

# Antriebstechnik: Drehstrommotor, Typenschild, Anlaufarten, Frequenzumrichter

Zurück zu [[00_Index-Systementwurf-FuSy]] · Sicherheit/Schutz (RCD am FU, Motorschutz, IP): [[07_Schutzeinrichtungen-Elektroschutz-Ex-IP]] · Busanbindung: [[06_Bussysteme-Feldbus-Industrial-Ethernet]] · Skalierung analog: [[04_Funktions-und-Systemanalyse]] · Auslegung: [[05_Systementwurf]]

## 1 Drehstrom-Asynchronmotor (ASM)

### 1.1 Aufbau und Prinzip
- **Ständer (Stator)** mit Drehstromwicklung erzeugt ein **Drehfeld**; **Läufer (Rotor)** als Käfigläufer (Kurzschlussläufer) oder Schleifringläufer.
- Der Läufer dreht *asynchron* (langsamer als das Drehfeld) – ohne Drehzahldifferenz würde keine Spannung im Läufer induziert und kein Moment entstehen.

### 1.2 Grundformeln

$$n_s = \frac{f \cdot 60}{p}\quad[\text{min}^{-1}]\qquad\text{(synchrone Drehzahl, } p = \text{Polpaarzahl)}$$

$$s = \frac{n_s - n}{n_s}\quad\text{(Schlupf)}\qquad n = n_s\,(1-s)$$

$$P_{zu} = \sqrt{3}\cdot U\cdot I\cdot\cos\varphi\qquad P_{ab} = M\cdot\omega = 2\pi\, n\, M\ (n \text{ in s}^{-1})$$

$$M = \frac{P_{ab}}{2\pi n} = 9549\cdot\frac{P_{ab}\,[\text{kW}]}{n\,[\text{min}^{-1}]}\ \text{Nm}\qquad \eta = \frac{P_{ab}}{P_{zu}}\qquad P_V = P_{zu}-P_{ab}$$

$$W = P\cdot t\qquad \eta_{ges} = \eta_{FU}\cdot\eta_{Motor}\ (\cdot\,\eta_{Getriebe})$$

Einphasig: $P = U\cdot I\cdot\cos\varphi$. Scheinleistung $S=\sqrt3\,U I$, Blindleistung $Q=\sqrt3\,U I\sin\varphi$, $\cos\varphi = P/S$.

| Polpaare $p$ | Polzahl | $n_s$ bei 50 Hz | typ. Nenndrehzahl |
|---|---|---|---|
| 1 | 2 | 3000 min⁻¹ | 2850–2950 |
| 2 | 4 | 1500 min⁻¹ | 1410–1480 |
| 3 | 6 | 1000 min⁻¹ | 940–980 |
| 4 | 8 | 750 min⁻¹ | 700–735 |

Merke: Typenschilddrehzahl liegt knapp **unter** der synchronen (Schlupf 2–6 %). Die Polzahl erkennt man an $n_N$ (z. B. 1440 → 4-polig).

Frequenz für Wunschdrehzahl: $f = \dfrac{n\cdot p}{60}$ (Schlupf vernachlässigt).

### 1.3 Anlaufwerte und Kennlinie
- Anzugsstrom bei Direktanlauf $I_A \approx 4\ldots 8\cdot I_N$ (Prüfungsangabe z. B. $3{,}5\,I_N$); Anzugsmoment $M_A\approx 1{,}5\ldots 2{,}5\,M_N$ (Angabe z. B. $2{,}5\,M_N$); Kippmoment $M_K \approx 2\ldots3\,M_N$.
- Stabiler Betrieb im Bereich zwischen Leerlauf und Kippmoment (linker Ast der Drehmoment-Drehzahl-Kennlinie).
- Moment ändert sich mit Spannung quadratisch: $M\sim U^2$.

## 2 Motor-Typenschild (Leistungsschild) lesen

### 2.1 Felder im Überblick

| Angabe | Beispielwert | Bedeutung | Prüfungsrelevanz |
|---|---|---|---|
| Typ | 4-polig, Drehstrom-ASM, Käfigläufer | Bauart, Baugröße (z. B. 112M) | Auswahl/Austausch |
| $P_N$ (Bemessungsleistung) | 4,0 kW | **abgegebene** mechanische Wellenleistung | Drehmoment, Wirkungsgrad |
| Spannung / Schaltung | 230/400 V Δ/Y | Wicklungsspannung: kleinere Spannung = Dreieck, größere = Stern | Anschluss an Netz/FU |
| Bemessungsstrom $I_N$ | 14,0/8,1 A | Leiterstrom bei der jeweiligen Schaltung | Auslegung Schutz/FU/Leitung |
| $\cos\varphi$ | 0,82 | Leistungsfaktor | $P_{zu}$, Blindleistung |
| $n_N$ | 1440 min⁻¹ | Bemessungsdrehzahl | Polzahl, Schlupf, $M_N$ |
| $f_N$ | 50 Hz | Bemessungsfrequenz | **Eckfrequenz** am FU |
| Schutzart | IP55 | Fremdkörper-/Wasserschutz (DIN EN 60529) | Einsatzort |
| Isolierstoffklasse | F | max. Wicklungstemperatur 155 °C | Übertemperatur |
| Betriebsart | S1 | Dauerbetrieb | Auslegung |
| Kühlart | IC 411 (oder IC 416) | siehe 2.3 | Fremdlüfter bei FU-Betrieb |
| Wirkungsgradklasse | IE3 | nach IEC 60034-30-1 | Energieeffizienz |
| Bauform | IM B3 | Aufstellung (Fuß/Flansch) | Montage |
| Norm | IEC/EN 60034-1 | Basisnorm für drehende Maschinen | – |

**Dieses Beispiel durchgerechnet:**
- Schlupf $s=\dfrac{1500-1440}{1500}=4\,\%$
- Bemessungsmoment $M_N = 9549\cdot\dfrac{4}{1440}=26{,}5\ \text{Nm}$
- aufgenommene Leistung (Y an 400 V): $P_{zu}=\sqrt3\cdot400\cdot8{,}1\cdot0{,}82=4{,}60\ \text{kW}$
- Wirkungsgrad $\eta = 4{,}0/4{,}60 \approx 0{,}87$ · Verlustleistung $P_V\approx 0{,}6\ \text{kW}$
- Jahresverlustenergie bei 4 000 h: $W_V = 0{,}6\ \text{kW}\cdot4000\ \text{h} = 2400\ \text{kWh}$
- Frequenz/Drehzahl: 4-polig → $p=2$ → $n_s=1500$.

### 2.2 Schaltung am Netz / am Umrichter

| Typenschild | Netz/Umrichter-Ausgang | Schaltung |
|---|---|---|
| 230/400 V Δ/Y | 3 ~ 400 V | **Stern** |
| 230/400 V Δ/Y | 3 ~ 230 V (z. B. 1-phasig 230 V gespeister FU, Ausgang 3 ~ 230 V) | **Dreieck** |
| 400/690 V Δ/Y | 3 ~ 400 V | **Dreieck** |
| 400/690 V Δ/Y | 3 ~ 690 V | Stern |
| 400 V Δ (nur) | 3 ~ 400 V | Dreieck |

- Stern-Dreieck-Anlauf setzt voraus, dass der Motor im **Dreieck an der Netzspannung** laufen darf (z. B. 400/690 V Δ/Y am 400-V-Netz). Bei 230/400 V Δ/Y am 400-V-Netz ist Stern-Dreieck nicht möglich.
- Am FU gilt zusätzlich: **U/f-Verhältnis** und Eckfrequenz aus dem Typenschild eingeben (Motorparameter: $P_N, U_N, I_N, f_N, n_N, \cos\varphi$).
- Dreieck ↔ Stern beim FU: $87\,\text{Hz}$-Kennlinie (230/400 V Motor in Δ am 400-V-FU bis 87 Hz) vergrößert Drehzahlbereich bei konstantem Moment; Motor muss dafür freigegeben/thermisch geeignet sein.

### 2.3 Kühlart IC (IEC 60034-6) und Schutzart IP (DIN EN 60529)

IC-Code, Beispiel **IC 4A1A1** (kurz IC 411): 
- Ziffer 4 = Kühlung über die **Oberfläche** (Gehäuse), A = Kühlmittel **Luft**, 1 = **Selbstkühlung** (Lüfter auf der Motorwelle) · Wellenlüfter kühlt bei niedriger Drehzahl schlechter.
- **IC 416**: Fremdbelüftung durch separaten Lüfter – kühlt unabhängig von der Drehzahl → bei FU-Betrieb mit niedriger Drehzahl/hohem Moment erforderlich.

IP-Schutzart (Kennziffern, Beispiele, Auswahl nach Einsatzort): vollständig in [[07_Schutzeinrichtungen-Elektroschutz-Ex-IP]] Teil C. Motorbezug: IP55 typisch Standardmotor, IP65/IP66 bei Strahlwasser/Staub; Motor für Reinigung mit Strahlwasser mindestens IPx5.

### 2.4 Isolierstoffklassen und Betriebsarten

| Klasse | max. Temperatur |
|---|---|
| B | 130 °C |
| F | 155 °C |
| H | 180 °C |

Betriebsarten: **S1** Dauerbetrieb · **S2** Kurzzeitbetrieb · **S3** Aussetzbetrieb (ohne Einfluss Anlauf) · **S4** mit Anlauf · **S6** Dauerbetrieb mit Aussetzbelastung.

### 2.5 Wirkungsgradklassen und Ökodesign
- IE1 Standard · IE2 hoch · **IE3 Premium** · IE4 Super-Premium (IEC 60034-30-1).
- Verordnung (EU) 2019/1781 (Ökodesign, geändert durch (EU) 2021/341): Seit **01.07.2021** gilt für 3-phasige Käfigläufermotoren von **0,75 bis 1000 kW** grundsätzlich **IE3**. Die frühere Ausnahme „IE2 zulässig, wenn mit Frequenzumrichter betrieben“ ist **entfallen**. Seit **01.07.2023** gilt **IE4** für Motoren von **75 bis 200 kW** (2-, 4-, 6-polig). Ausnahmen u. a. für Ex-Motoren und Bremsmotoren (Mindestanforderung dort IE2).
- Motoren **0,12 bis < 0,75 kW** und Einphasenmotoren: mindestens IE2.

## 3 Zweipolumschaltbarer und andere Motoren

| Motorart | Merkmale | Anwendung |
|---|---|---|
| **Dahlander-Motor** | Polumschaltung im Verhältnis **1:2** (z. B. 4/2-polig: 1500/3000 min⁻¹ oder 8/4-polig: 750/1500). Schaltung Δ/YY (konstantes Moment) oder Y/YY (konstante Leistung). Symbol „Δ/YY“. Zwei feste Drehzahlen, keine stufenlose Regelung. | Lüfter, Pumpen mit 2 Drehzahlen |
| Motor mit 2 getrennten Wicklungen | beliebiges Polzahlverhältnis | Spindeln |
| **Schleifringläufer** | Läuferwiderstand extern zuschaltbar → hohes Anzugsmoment, kleiner Strom | Kran/Schwerlastanlauf (heute selten) |
| **Servomotor** (PMSM) | Permanentmagnet, hohe Dynamik, Lage-/Drehzahlgeber (Resolver, Encoder), Servoumrichter | Positionieren/Handhabung |
| **Schrittmotor** | Schrittwinkel $\alpha$ (z. B. 1,8° → 200 Schritte/U), Positionieren ohne Geber (offene Steuerung), Schrittverluste bei Überlast | einfache Positionierungen |
| **Gleichstrommotor** | Drehzahl über Ankerspannung, Moment über Strom | ältere Anlagen/Kleinantriebe |
| **Getriebemotor** | Motor + Getriebe: $n_{ab}=n_{an}/i$, $M_{ab}=M_{an}\cdot i\cdot\eta_G$ | Förderbänder, Hubwerke |

Schrittmotor: Schrittfrequenz $f_S = \dfrac{n}{60}\cdot z$ ($z$ = Schritte je Umdrehung).

## 4 Anlaufverfahren im Vergleich

```mermaid
flowchart LR
    A[Direktstart<br/>DOL] --> B[Stern-Dreieck]
    B --> C[Sanftstarter]
    C --> D[Frequenzumrichter]
    A -.- E["Stromspitze<br/>4–8 × I_N<br/>Momentenstoß"]
    D -.- F["stufenlos<br/>Drehzahl + Moment<br/>Rampen, Bremsen"]
```

| Merkmal | Direktstart | Stern-Dreieck | Sanftstarter | Frequenzumrichter |
|---|---|---|---|---|
| Anlaufstrom | 4…8 · $I_N$ | ≈ 1/3 des DOL-Stroms | einstellbar (Stromgrenze) | ≈ $I_N$ oder weniger |
| Anlaufmoment | volles $M_A$ | ≈ 1/3 des DOL-Moments | durch Spannung $M\sim U^2$ reduziert | bis ≥ $M_N$ ab 0 Hz |
| Drehzahlstellung | nein | nein | nein | **ja, stufenlos** |
| Schaltspitzen | Stromstoß | **Umschaltstoß** (Strom-/Momentspitze beim Wechsel Y→Δ) | sanft, keine Sprünge | keine |
| Bremsen/Reversieren | Gegenstrom | – | Auslauframpe/DC-Bremse | generatorisch, Zeitrampe |
| Aufwand/Kosten | sehr gering | gering (3 Schütze + Zeitrelais) | mittel | hoch |
| Motoranforderung | beliebig | Δ im Netz, 6 Anschlüsse | beliebig | geeignet für FU-Betrieb (Isolation, Kühlung) |
| Wirkungsgrad/Energie | – | – | Bypass nach Hochlauf | Energieeinsparung bei Pumpen/Lüftern |

Prüfwissen kompakt:
- **Nachteil Stern-Dreieck** gegenüber Sanftstarter/FU: Strom- und Momentspitze beim Umschalten; nur für Anlauf mit geringem Lastmoment (Mischer leer, Lüfter); nur fester Drehzahlpunkt.
- **Vorteil Sanftstarter** gegenüber Y-Δ: stufenloser, ruckfreier Anlauf ohne Umschaltstoß; Auslauframpe; weniger Verschleiß; nur 3 Leitungen.
- **Vorteile FU** gegenüber Sanftstarter: stufenlose Drehzahl-/Drehmomentsteuerung auch im Betrieb, volles Drehmoment bei niedrigen Drehzahlen, Energieeinsparung, Bremsen/Rückspeisen, Bus-Anbindung/Diagnose, Schleichgang/Positionierbetrieb, exakte Hoch-/Rücklaufzeiten.
- Stern-Dreieck: $I_Y = \frac{I_\Delta}{3}$, $M_Y=\frac{M_\Delta}{3}$ (Strangspannung sinkt um $1/\sqrt3$).

## 5 Frequenzumrichter (FU)

### 5.1 Aufbau

```mermaid
flowchart LR
    N["Netz 3 ~ 50 Hz<br/>(1 ~ oder 3 ~)"] --> F["Netzfilter / Netzdrossel"]
    F --> G["Gleichrichter<br/>(B6, Dioden)"]
    G --> Z["Zwischenkreis<br/>C + Drossel<br/>U_ZK ≈ √2 · U_Netz"]
    Z --> W["Wechselrichter<br/>IGBT, PWM"]
    W --> M["Motor<br/>variable U und f"]
    Z --> B["Bremschopper + Bremswiderstand"]
    S["Steuerung / Regelung<br/>Parameter, Feldbus,<br/>Sollwert, Strom-/Spannungsmessung"] --> W
    S --> B
```

| Baugruppe | Aufgabe |
|---|---|
| Netzfilter/-drossel | EMV, Oberschwingungen am Netz mindern |
| Gleichrichter | wandelt Netzwechselspannung in Gleichspannung |
| Zwischenkreis | glättet, speichert Energie; $U_{ZK}\approx\sqrt2\cdot U_N=\sqrt2\cdot400\ \text{V}\approx565\ \text{V}$ |
| **Wechselrichter** | erzeugt per **Pulsweitenmodulation (PWM)** aus der Gleichspannung ein Drehspannungssystem mit **variabler Frequenz und Amplitude** |
| Bremschopper/-widerstand | nimmt generatorische Energie auf, begrenzt Zwischenkreisspannung |
| Steuerung/Regelung | Kennlinie, Rampen, Strombegrenzung, Motormodell, Bus |

Aufbau-Varianten: **Spannungszwischenkreis-Umrichter** (Standard) · Direktumrichter · Matrixumrichter · 1-phasiger Eingang (Ausgang trotzdem 3 ~).

### 5.2 Steuerverfahren

| Verfahren | Prinzip | Einsatz |
|---|---|---|
| **U/f-Kennlinie** (VFC) | Spannung proportional zur Frequenz, Fluss $\Phi\sim U/f$ konstant; Boost bei kleinen Frequenzen | Pumpen, Lüfter, Förderbänder, Mehrmotorbetrieb, ohne Geber |
| **Vektorregelung ohne Geber** (sensorless) | Motormodell, entkoppelt Fluss- und Momentstrom, bessere Dynamik | Hub, Extruder, genauere Drehzahl |
| **Vektorregelung mit Geber** | Drehzahlrückführung (Encoder) → hohe Genauigkeit, Moment bei Stillstand | Krane, Wickler, Servo |
| Servoregelung | Lageregelung zusätzlich | Positionieren |

### 5.3 U/f-Kennlinie und Drehzahlbereich

$$\frac{U}{f}=\text{const.}\ \Rightarrow\ \Phi\sim\frac{U}{f}\ \text{konstant}\ \Rightarrow\ M\approx\text{const.}$$

Beispiel: 400 V/50 Hz ⇒ $8\ \text{V/Hz}$ ⇒ bei 35 Hz: $U = 35\cdot 8 = 280\ \text{V}$.

| Bereich | Frequenz | Spannung | Moment | Leistung |
|---|---|---|---|---|
| **Konstantmomentbereich (Grunddrehzahlbereich)** | $0 \ldots f_N$ | $U\sim f$ | $\approx M_N$ | $P\sim n$ |
| **Feldschwächbereich** | $> f_N$ | $U = U_N$ (konstant) | $M\sim 1/n$ | $P\approx$ const. |
| Sehr hoher Feldschwächbereich | weit über $f_N$ | $U=U_N$ | Kippmoment $\sim 1/n^2$ | Last muss deutlich unter dem Kippmoment bleiben |

- Bei **sehr kleinen Frequenzen** fällt die Statorspannung am Wicklungswiderstand ab → Moment sinkt → **Boost** (Spannungsanhebung).
- **Eckfrequenz** = $f_N$ aus dem Typenschild (meist 50 Hz).
- Drehzahl bei gegebener Frequenz und Polpaarzahl: $n\approx\dfrac{60\,f}{p}(1-s)$; Beispiel 4-polig, 25 Hz: $n_s=750$, $n\approx 720$.

### 5.4 Lastkennlinien (Anwendung)

| Last | Momentverlauf | Beispiele | Kennlinienwahl im FU |
|---|---|---|---|
| **Konstantes Moment** | $M\approx$ const., $P\sim n$ | Förderband, Hubwerk/Kran/Aufzug, Kolbenpumpe, Extruder, Walze | **lineare U/f** (bei Hub: Vektorregelung, Haltebremse, ggf. Geber) |
| **Quadratisches Moment** | $M\sim n^2$, $P\sim n^3$ | Kreiselpumpe, Lüfter/Gebläse, Radialverdichter | **quadratische U/f** (reduzierte Spannung bei kleinen Drehzahlen → Energieeinsparung) |
| **Konstante Leistung** | $M\sim 1/n$ | Wickler, Spindel (Feldschwächung) | Vektorregelung |
| Haftreibung (hoher Anlauf) | hohes $M$ bei $n=0$ | Schneckenförderer, Brecher | Boost/Vektor |

Parameternummern (z. B. „Parameter 14 = Lastkennlinie“) sind **herstellerspezifisch** – in der Prüfung aus der beigefügten Parameterliste lesen.

**Affinitätsgesetze (Kreiselpumpe/Lüfter):**

$$\frac{Q_2}{Q_1}=\frac{n_2}{n_1}\qquad \frac{H_2}{H_1}=\left(\frac{n_2}{n_1}\right)^2\qquad \frac{P_2}{P_1}=\left(\frac{n_2}{n_1}\right)^3$$

Beispiel: Drehzahl auf 80 % → Förderstrom 80 %, Förderhöhe 64 %, **Leistung $0{,}8^3=51{,}2\ \%$** → Einsparung ≈ 49 %. Deshalb FU statt Drosselregelung/Bypass.

### 5.5 Rampen, Grenzwerte, Betriebsarten
- **Hochlaufzeit/Rücklaufzeit** (Rampe) einstellbar (z. B. 0 → 50 Hz in 5 s) – zu kurz → Überstrom; Rücklauf zu kurz → **Zwischenkreis-Überspannung** (generatorisch), dann Bremschopper/längere Zeit.
- Strombegrenzung, Min-/Max-Frequenz, Überhöhung, Ausblendfrequenzen (Resonanzen), Festfrequenzen, Tipp-/Schleichgang.
- Rechtslauf/Linkslauf: Vertauschen zweier Phasen im Leistungsteil oder Drehrichtungsbit.
- **Taktfrequenz** (Schaltfrequenz der IGBT, 2…16 kHz): höher → leiser (**Pfeifgeräusch** verschwindet bei ≈ 16 kHz), aber höhere Schaltverluste → Derating (Strom reduzieren), mehr EMV-Probleme.
- Motordaten- bzw. Autotuning-Funktion (Stillstands-/Drehmessung) verbessert Vektorregelung.
- **Motorschutz im FU:** elektronisches Motormodell/ $I^2t$-Überlastschutz – der FU schaltet bei dauernd erhöhtem Strom ($I_{aus}>I_N$) nach einer von Überlast und Frequenz abhängigen **Auslösezeit** ab (je größer Überlast, desto kürzer; bei niedriger Frequenz früher wegen schlechterer Eigenkühlung); zusätzlich PTC/Pt100.

### 5.6 Vierquadrantenbetrieb und Bremsen

| Quadrant | Drehrichtung | Moment | Betrieb |
|---|---|---|---|
| I | vorwärts (+) | + | motorisch |
| II | vorwärts (+) | − | **generatorisch** (Bremsen) |
| III | rückwärts (−) | − | motorisch |
| IV | rückwärts (−) | + | **generatorisch** |

- Generatorische Energie lädt den Zwischenkreis → entweder in **Bremswiderstand** verheizen (Chopper), **ins Netz rückspeisen** (Active Front End/Rückspeiseeinheit), an andere Antriebe über **gemeinsamen Zwischenkreis** abgeben.
- Weitere Bremsarten: **Gleichstrombremsung** (DC-Injection), Gegenstrombremsung, mechanische **Haltebremse** (Federdruck, stromlos geschlossen; Pflicht bei Hubwerken), Motorbremse.
- Vierquadrantenbetrieb bedeutet: Motor kann sowohl treiben als auch bremsen in beide Drehrichtungen.

### 5.7 Fremdlüfter
- Bei **niedrigen Drehzahlen** liefert der Eigenlüfter wenig Luft; bei hohem Moment (Förderband, Bandmotor für unterschiedliche Materialien) entsteht Überhitzung → **Fremdlüfter** sichert die Kühlung unabhängig von der Drehzahl (IC 416).
- Auch bei Motoren > ≈ 50 Hz (höhere Drehzahl, mehr Geräusch) oder bei Staub/Schmutz auf Lüfterhaube prüfen.

### 5.8 Anschluss, EMV, Schutz

| Thema | Wichtige Regeln |
|---|---|
| Motorleitung | **geschirmt**, Schirm beidseitig, großflächig (360°) an FU/Schrankerde und Motorklemmenkasten, möglichst kurz; Leitungslänge nach Herstellerangabe (Filter/Sinusfilter bei lang) |
| Trennung | Motor-/Leistungsleitungen getrennt von Steuer- und Signalleitungen führen (Mindestabstand/getrennte Kanäle) |
| Netzfilter / Netzdrossel | EMV-Grenzwerte (EN 61800-3: Umgebung 1/2, Kategorien C1–C4), Oberschwingungen |
| **Ableitstrom** | FU-Ableitströme > 3,5 mA → verstärkter/doppelter **Schutzleiter** (nach DIN EN 61800-5-1, i. d. R. ≥ 10 mm² Cu bzw. zweiter PE-Anschluss) |
| **RCD (FI)** | bei dreiphasigem FU allstromsensitiv **Typ B / B+** (Typ A „erblindet“ durch glatte DC-Fehlerströme) → Details [[07_Schutzeinrichtungen-Elektroschutz-Ex-IP]] A2.4 |
| Sicherung/Schalter | Leitungs-/Halbleiterschutz nach Herstellerangabe, Schütz vor FU nicht zum häufigen Schalten nutzen |
| Sicherheitsfunktion **STO** (Safe Torque Off, DIN EN 61800-5-2) | schaltet das Drehmoment sicher ab = Wirkung wie **Stoppkategorie 0**; über 2 Eingänge (zweikanalig), zertifiziert bis PL e/SIL 3; ersetzt nicht immer das Netzschütz bei Wartungsarbeiten (Netz trennen!) |
| Weitere sichere Funktionen | SS1 (Sicherer Stopp 1), SLS (sichere Drehzahlbegrenzung), SBC (Bremsenansteuerung), SOS |
| Kondensatorentladung | nach Abschalten **Entladezeit** (≈ 5 min) abwarten, Spannungsfreiheit im Zwischenkreis messen (5 Sicherheitsregeln) |
| Lagerströme | Wellenerdungsring / isolierte Lager bei großen Motoren, Sinusfilter |
| Motorisolation | Spannungsspitzen $du/dt$ → für FU geeignete Wicklung (Isolationssystem), $du/dt$-Filter |

### 5.9 Motorschutz
Motorschutzschalter, Thermorelais, **PTC (Motorvollschutz)**, Klixon, Pt100/KTY, FU-interner $I^2t$-Schutz und Motorschutz am FU: vollständig in [[07_Schutzeinrichtungen-Elektroschutz-Ex-IP]] Teil B5 (Auswahl, Einstellung = $I_N$, Typenschild-Beispiel). Kernaussage: Stromabhängige Auslöser schützen vor Überstrom, **nur** ein Kaltleiter in der Wicklung erfasst auch Übertemperatur bei ausgefallener Kühlung.

## 6 FU-Ansteuerung über Feldbus (PROFIdrive)

PROFIdrive-Standardtelegramm 1: Steuerwort **STW1** + Drehzahlsollwert **NSOLL_A** (16 Bit) → FU antwortet **ZSW1** + **NIST_A**.

| Bit STW1 | Bedeutung (1 = aktiv) |
|---|---|
| 0 | EIN/AUS1 (Hochlauf bzw. Rücklauf) |
| 1 | kein AUS2 (Austrudeln gesperrt) |
| 2 | kein AUS3 (Schnellhalt gesperrt) |
| 3 | Betrieb freigeben (Impulsfreigabe) |
| 4 | Hochlaufgeber freigeben |
| 5 | Hochlaufgeber fortsetzen |
| 6 | Sollwert freigeben |
| 7 | Fehler quittieren (positive Flanke) |
| 10 | Führung durch PLC |

- Typische Steuerworte: `047E` hex = bereit/AUS1 (Bit 0 = 0), `047F` hex = **EIN** (Bit 0 = 1), `04FE` → Quittieren (Bit 7). 
- **Sollwert:** `4000` hex ($=16384$) entspricht **100 %** der Bezugsdrehzahl: $n = \dfrac{\text{Wert}}{16384}\cdot n_{Bezug}$. 75 % = `3000` hex = 12288.
- Zustandswort **ZSW1** (PROFIdrive-Standard): Bit 0 einschaltbereit, 1 betriebsbereit, 2 Betrieb freigegeben, 3 **Störung**, 4 kein AUS2, 5 kein AUS3, 6 Einschaltsperre, 7 Warnung, 8 Soll-Ist-Abweichung im Toleranzbereich, 9 Führung gefordert, 10 **Sollwert erreicht**. Bitbelegung herstellerabhängig im Detail: im Zweifel Aufgabenblatt/Handbuch verwenden.
- Analoge Alternative: Sollwert 0…10 V oder 4…20 mA (Skalierung siehe [[04_Funktions-und-Systemanalyse]] Abschnitt 2). Bus-Grundlagen: [[06_Bussysteme-Feldbus-Industrial-Ethernet]].
- Umrechnung Frequenz ↔ Sollwert: $f_{soll} = \dfrac{\text{Sollwert}}{16384}\cdot f_{max}$.

## 7 Auswahl und Auslegung eines Antriebs (Systementwurf)

1. **Lastmoment/Leistung ermitteln:** $P = M\cdot\omega$; ggf. Beschleunigungsmoment $M_{beschl}=J\cdot\dfrac{\Delta\omega}{\Delta t}$, Getriebeübersetzung.
2. **Motor wählen:** $P_N\ge P_{Last}$ (Reserve ≈ 10–20 %), Polzahl nach Drehzahlbereich, Kühlart, Schutzart, Bauform, Isolation.
3. **FU wählen:** $I_{FU,N}\ge I_{Motor,N}$ (bei Überlastanforderung Reserve), Spannung, Taktfrequenz-Derating, Bremsmöglichkeit, Schnittstelle (Bus), Sicherheitsfunktionen, EMV-Klasse.
4. **Kennlinienprüfung:** Kennlinie Motormoment (bei f) ≥ Lastmoment über den ganzen Drehzahlbereich (Zeichnen von Last und Motorkennlinie, Schnittpunkt prüfen).
5. **Schutz/Leitung:** Sicherung, Leitungsquerschnitt (Strom, Spannungsfall), Schirmung, Schutzleiter/RCD.
6. **Inbetriebnahme:** Motordaten, Rampen, Drehrichtung, Bus-/IP-Einstellungen, Test mit Tipp-Betrieb, Dokumentation.

Typische Kennzahlen:
- Wirkungsgrad FU ≈ 96–98 %, Motor IE3 4 kW ≈ 87 % → $\eta_{ges}\approx 0{,}87\cdot0{,}97=0{,}84$.
- Energiekosten: $K = W\cdot\text{Preis}=P\cdot t\cdot p_{kWh}$; Einsparung durch FU vs. Drossel: $\Delta W=(P_1-P_2)\cdot t$.
- Amortisationszeit $t_A=\dfrac{\text{Investition}}{\text{jährl. Einsparung}}$.

## 8 Störungen am Antrieb (Fehlersuche)

| Symptom | mögliche Ursache | Maßnahme |
|---|---|---|
| FU-Fehler Überstrom beim Hochlauf | Rampe zu kurz, Motordaten falsch, Kurzschluss/Erdschluss, Last blockiert | Rampe verlängern, Motorparameter prüfen, Isolationsmessung Motor/Leitung |
| Überspannung beim Bremsen | Rücklauf zu kurz, kein Bremswiderstand | Rampe verlängern, Bremschopper/-widerstand |
| Motor brummt/dreht nicht | Phasenausfall, falsche Schaltung (Y/Δ), Bremse bleibt zu | Spannungen, Verdrahtung, Bremsenansteuerung |
| Pfeifgeräusch | Taktfrequenz zu niedrig | Taktfrequenz auf ≈ 16 kHz erhöhen (Derating beachten) |
| Motor zu heiß | Überlast, Kühlung (Eigenlüfter bei niedriger Drehzahl), Umgebung | Fremdlüfter, Last prüfen, PTC-Auswertung |
| Drehzahl schwankt/nicht erreicht | Schlupf, Sollwertskalierung, Strombegrenzung | Sollwert, Parameter, Vektorregelung |
| Falsche Drehrichtung | Phasenfolge | zwei Phasen tauschen / Parameter |
| FU nicht ansteuerbar per Bus | Steuerwort falsch (z. B. `047E` statt `047F`), Freigaben fehlen, Führung nicht PLC | Steuer-/Zustandswort beobachten |
| FI löst aus | Ableitströme | RCD Typ B, Netzfilter prüfen, Leitungslängen |

## 9 Ergänzungen: Fehlanschluss, Sanftstarter, Taktfrequenz, Halbleiterschütz

### 9.1 Motor falsch angeschlossen (Brummen, kein Anlauf, Motorschutz löst aus)

| Fall | Strangspannung | Wirkung |
|---|---|---|
| 400/690-V-Motor am 400-V-Netz in **Stern** (statt Dreieck) | 231 V statt 400 V | Moment ∝ $U^2$ → nur ≈ 33 %; Motor **brummt, läuft nicht an**, Strom zu groß, Schutz löst nach Sekunden aus |
| 230/400-V-Motor am 400-V-Netz in **Dreieck** (statt Stern) | 400 V statt 230 V | Überspannung an Wicklung, Sättigung, **sehr hoher Strom**, Schutz löst aus; Wicklungsschaden möglich |
| zwei Wicklungsenden vertauscht | Wicklung gegenläufig | starkes Brummen, hoher Strom, kein Drehfeld |

**Messtechnisch feststellen:** Spannung je Wicklung/Strang und **Strom je Phase** messen (Zangenamperemeter), Wicklungswiderstände im spannungsfreien Zustand messen, Brückenstellung am Klemmbrett kontrollieren.

**Stern-Dreieck-Anlauf geht nur, wenn die Netzspannung der Dreieck-Bemessungsspannung entspricht** (400-V-Netz → Motor **400/690 V Δ/Y**; ein 230/400-V-Motor darf **nicht** in Dreieck am 400-V-Netz laufen). Der Austauschmotor muss außerdem das Drehmoment $M=9549\cdot P/n$ aufbringen: z. B. 4 kW bei 1440 min⁻¹ → 26,5 Nm > erforderliche 16 Nm ✓.

### 9.2 Sanftstarter In-Line und In-Delta

| Merkmal | **In-Line** (Standard) | **In-Delta** (Wurzel-3-Schaltung) |
|---|---|---|
| Sanftstarter liegt | in der Zuleitung (Leiterstrom $I_N$) | **im Dreieck**, in den Motorsträngen |
| Strom durch Gerät | $I_N$ | $I_N/\sqrt3=0{,}58\,I_N$ → **kleineres, billigeres Gerät** |
| Leitungen Starter → Motor | **3** | **6** (wie Stern-Dreieck) |
| Vorteil | einfache Verdrahtung, Motor braucht nur 3 Leitungen | kleinere Baugröße/Leistungsklasse bei gleicher Motorleistung |

Darstellung der Aufgabe: *Vorteil In-Delta* = kleinerer Sanftstarter wegen $0{,}58\cdot I_N$; *Vorteil In-Line* = nur drei Leitungen zum Motor, geringerer Verdrahtungs- und Prüfaufwand.

### 9.3 FU: Auswirkung der Taktfrequenz (Schaltfrequenz)

| Erhöhung der Taktfrequenz | Wirkung |
|---|---|
| Motorstrom | **glatter** (weniger Welligkeit, geringere Zusatzverluste im Motor) |
| Verluste/Erwärmung im FU | **steigen** (mehr Schaltverluste) → Leistungsreduktion (Derating) |
| EMV-Störungen | **steigen** (höhere Flankenanzahl, mehr Abstrahlung/Ableitstrom) → Filter, geschirmte Leitung |
| Geräusch | Pfeifton **ab ≈ 16 kHz** praktisch nicht mehr hörbar (oberhalb der Hörschwelle) |
| Motorleitungslänge | längere Leitung + hohe Taktfrequenz → mehr Reflexionen/Spannungsspitzen |

### 9.4 Halbleiterschütz (Solid-State-Relay) und Nullspannungsschalter

**Vorteile gegenüber elektromechanischem Schütz:** verschleiß- und prellfrei, **geräuschlos**, sehr hohe Schalthäufigkeit, lange Lebensdauer, schnelle Ansteuerung durch 24-V-Steuersignal. **Nachteile:** Verlustwärme (≈ 1…1,5 V Durchlassspannung · Strom → Kühlkörper), Leckstrom im gesperrten Zustand (keine sichere Trennung), keine galvanische Trennung im Lastkreis (je nach Typ), Empfindlichkeit gegen Überstrom/Spannungsspitzen (Schutz: Sicherung super-flink, Varistor).

**Nullspannungsschalter** (Zero-Crossing): schaltet erst im **Nulldurchgang** der Wechselspannung ein → keine Stromspitze und weniger Funkstörung (EMV) bei ohmschen Lasten (Heizung). Bei stark induktiven Lasten (Motoren) ist Phasenanschnitt/Nullspannung nicht sinnvoll.
