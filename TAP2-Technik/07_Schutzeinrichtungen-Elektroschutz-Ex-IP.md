---
tags: [TAP2, Schutz, RCD, Isolationsüberwachung, Motorschutz, Leitungsschutz, IP-Schutzart, Ex-Schutz, FuSy, Systementwurf]
stand: 2026-11-30
---

# Schutzeinrichtungen und Schutzmaßnahmen (Elektroschutz, Überlast-/Kurzschlussschutz, IP, Ex)

Zurück zu [[00_Index-Systementwurf-FuSy]] · Prüfen/Messen: [[04_Funktions-und-Systemanalyse]] · Motor/FU: [[02_Frequenzumrichter-Antriebe]] · PROFIBUS PA im Ex-Bereich: [[06_Bussysteme-Feldbus-Industrial-Ethernet]] · Not-Halt/Stoppkategorien, Sicherheitsrelais: [[05_Systementwurf]] (6.5, 6.6) · Schütze, Gebrauchskategorien: [[10_Schuetzsteuerungen-Stromlaufplaene]] · Normenstand: [[11_Rechtsstand-Normen]]

## 0 Gewichtung nach Prüfungshäufigkeit

Auswertung W21/22 · W22/23 · W23/24 · S24 · S25 (Stichwortzählung, grob):

| Block | Treffer gesamt | Typische Aufgaben | Umfang in dieser Datei |
|---|---|---|---|
| **A1 RCD / Fehlerstrom** | 26 (W23/24: 10, S25: 9) | RCD-Typ wählen (A/B, FU), Prüfung, Schleifenimpedanz mit RCD messen | **groß** |
| **B Motorschutz** | 20 (W21: 7, S25: 9) | Stromeinstellung, PTC/Kaltleiter, Motorvollschutz, Motorschutzschalter-Aussagen | **groß** |
| **C IP-Schutzart** | 17 | Kennziffern lesen, Motor/Gerät passend wählen, Schutzart erhalten (z. B. Deckel/Kappe) | mittel |
| **B Leitungsschutz (LS/Sicherung)** | 17 | LS-Charakteristik, Auslösezeit aus Kennlinie, Schleifenimpedanz, Motoranlauf | **groß** |
| **A Schutzmaßnahmen allgemein** | 12 (Schutzklasse, PE, SELV/PELV) | Schutzklasse erkennen, Abschaltbedingung | mittel |
| **B Überlast/Kurzschluss allgemein** | 9 | Begriffe, Zuordnung | klein (in B integriert) |
| **D Ex-Schutz** | 7 | Eigensicherheit-Nachweis (Leitungslänge), Zündschutzart, Warnhinweis, blaue Ex-i-Leitung | **klein–mittel** |
| **A2 Isolationsüberwachung (Isowächter)** | 5 | IT-System, Isolationswächter vs. Isolationsmessung | klein |

**Verwechslungsgefahr – vier verschiedene „Schutz“-Begriffe:**

| Begriff | Bedeutung | Beispiel |
|---|---|---|
| **Schutzklasse** (I, II, III) | Schutz gegen elektrischen Schlag **am Betriebsmittel** | Handleuchte SK II |
| **Schutzart** (IP) | Schutz des **Gehäuses** gegen Fremdkörper/Wasser | IP54 |
| **Zündschutzart** (Ex d, e, i, p …) | Schutz gegen **Zündung explosionsfähiger Atmosphäre** | Ex ia |
| **Schutzmaßnahme** | Schutz gegen elektrischen Schlag **in der Anlage** | automatische Abschaltung |

---

# Teil A – Schutz gegen elektrischen Schlag

Normen: **DIN VDE 0100-410** (Schutz gegen elektrischen Schlag), **DIN VDE 0100-530** (RCD/Schutzeinrichtungen), **DIN VDE 0100-600** (Erstprüfung), **DIN VDE 0105-100** (Betrieb), **DGUV Vorschrift 3**, DIN EN 61140 (Schutzklassen).

## A1 Grundlagen

**Schutzkonzept:** (1) **Basisschutz** (gegen direktes Berühren aktiver Teile: Isolierung, Abdeckung/Gehäuse, Abstand) + (2) **Fehlerschutz** (gegen indirektes Berühren: Körper unter Fehlerspannung) + (3) **Zusatzschutz** (RCD ≤ 30 mA).

**Grenzwerte:** dauerhaft zulässige Berührungsspannung $U_L = 50\ \text{V AC}$ bzw. $120\ \text{V DC}$ (glatt). Stromwirkung: Wahrnehmbar ab ≈ 0,5 mA, Loslassgrenze ≈ 10 mA, Herzkammerflimmern möglich ab ≈ 30–50 mA (Grundlage für RCD 30 mA).

### A1.1 Schutzklassen

| Klasse | Schutzprinzip | Anschluss | Kennzeichen |
|---|---|---|---|
| **I** | Basisisolierung + **Schutzleiteranschluss** der Körper | PE erforderlich | Schutzleitersymbol |
| **II** | doppelte oder verstärkte **Schutzisolierung** | **kein** PE | Quadrat im Quadrat |
| **III** | **Schutzkleinspannung** (SELV/PELV, ≤ 50 V AC / 120 V DC) | Sicherheitstrafo/-netzteil | Raute mit „III“ |

### A1.2 Schutzmaßnahmen im Überblick

| Schutzmaßnahme | Kernpunkte |
|---|---|
| **Automatische Abschaltung der Stromversorgung** (häufigste) | Körper über PE verbunden + Abschaltung im Fehlerfall (LS, Sicherung, RCD) |
| **Schutzisolierung** | SK-II-Betriebsmittel, keine PE |
| **Schutzkleinspannung SELV/PELV** | ≤ 50 V AC/120 V DC; **SELV** ungeerdet, **PELV** mit geerdetem Bezugspotenzial (z. B. 24-V-Steuerung); sichere Trennung (Sicherheitstransformator, Netzteil nach EN 61558) |
| **Schutztrennung** | Trenntransformator 1:1, ungeerdeter Ausgang, ein Verbraucher |
| Weitere | nicht leitende Umgebung, erdfreier Potentialausgleich (Sonderfälle) |

### A1.3 Netzformen und Schutzeinrichtung

| Netz | Fehlerschleife | Abschaltung durch |
|---|---|---|
| **TN-S** (N und PE getrennt) | Außenleiter → Körper → **PE** → Sternpunkt | LS/Sicherung, optional RCD |
| TN-C | PEN kombiniert (≥ 10 mm² Cu) | LS/Sicherung; **RCD nicht** hinter PEN-Strecke |
| TN-C-S | erst PEN, dann getrennt | wie TN |
| **TT** | Körper separat geerdet (Erder $R_A$) | **RCD** (Überstromschutz meist unzureichend) |
| **IT** | Quelle isoliert | **Isolationsüberwachung**, bei 2. Fehler Abschaltung |

TT-Bedingung: $R_A\cdot I_{\Delta N}\le 50\ \text{V}$ → mit 30 mA: $R_A\le1667\ \Omega$; 100 mA: 500 Ω; 300 mA: 167 Ω.

### A1.4 Abschaltbedingung im TN-Netz

$$Z_S\cdot I_a\le U_0\quad\Longleftrightarrow\quad Z_S\le\frac{U_0}{I_a}\qquad I_F=\frac{U_0}{Z_S}$$

$U_0=230\ \text{V}$ (Außenleiter–Erde). **Maximale Abschaltzeiten** (Endstromkreise ≤ 32 A, 230 V): **TN 0,4 s**, **TT 0,2 s**; Verteilerstromkreise und Stromkreise > 32 A: **TN 5 s**, **TT 1 s**.

$I_a$ = Strom, der die Abschaltung in der geforderten Zeit **sicher** bewirkt (aus Kennlinie bzw. Faustwert):

| Schutzeinrichtung | $I_a$ für 0,4 s (Faustwert) |
|---|---|
| LS **B** | $5\cdot I_n$ |
| LS **C** | $10\cdot I_n$ |
| LS **D** | $20\cdot I_n$ |
| Sicherung gG | aus Kennlinie ($I_a$ bei 0,4 s), z. B. 16 A ≈ 80 A |

**Beispiel 1 (eigene Zahlen):** Steckdosenkreis, LS B16, Fehlerstrom nötig $I_a=5\cdot16=80\ \text{A}$ → $Z_{S,max}=\dfrac{230}{80}=2{,}875\ \Omega$.
Gemessen $Z_S=3{,}5\ \Omega$ → $I_F=\dfrac{230}{3{,}5}=65{,}7\ \text{A}<80\ \text{A}$ → **Abschaltbedingung nicht erfüllt** (Auslösung nur im thermischen Bereich, Zeit > 0,4 s).
Abhilfe: Leitungsquerschnitt vergrößern/Leitung kürzen · kleineren LS wählen (B10: $I_a=50\ \text{A}$ → $Z_{S,max}=4{,}6\ \Omega$ ✓.) · **RCD 30 mA** ergänzen (löst bei $I_F=65{,}7\ \text{A}\gg30\ \text{mA}$ sicher aus) · Querschnitt des PE/Potentialausgleich prüfen.

**Beispiel 2 (Berührungsspannung):** Außenleiter 0,7 Ω, PE 0,5 Ω → $Z_S=1{,}2\ \Omega$ → $I_F=191{,}7\ \text{A}$ → Berührungsspannung am Körper $U_B=I_F\cdot R_{PE}=191{,}7\cdot0{,}5=95{,}8\ \text{V}$ > 50 V → **nur zulässig, wenn schnell abgeschaltet wird** (hier ≤ 0,4 s: B16 löst sicher aus).

```mermaid
flowchart LR
    Q["Quelle<br/>U0 = 230 V"] -->|"Außenleiter<br/>Z_L"| F["Fehlerstelle<br/>Körperschluss"]
    F -->|"Gehäuse / Körper<br/>U_B"| PE["Schutzleiter PE<br/>Z_PE"]
    PE -->|"zurück zum Sternpunkt"| Q
```

Ersatzschaltbild: Reihenschaltung $Z_L$ und $Z_{PE}$ an $U_0$; $Z_S=Z_L+Z_{PE}$ (inkl. Quelle). $U_B$ ist der Spannungsabfall an $Z_{PE}$ (zwischen Körper und Sternpunkt).

### A1.5 Schutzleiter und Potentialausgleich
- **PE:** grün-gelb, **keine** Schalter/Sicherungen im PE. Querschnitt: Außenleiter ≤ 16 mm² → PE = gleich; 16…35 mm² → 16 mm²; > 35 mm² → halber Querschnitt.
- **PEN:** ≥ 10 mm² Cu (16 mm² Al), nur fest verlegt, nicht auftrennen.
- **Hauptpotentialausgleich:** alle leitfähigen Systeme (Wasser-, Gasrohr, Metallkonstruktion, Schirmung) an Haupterdungsschiene; Querschnitt mindestens 6 mm² Cu. Zusätzlicher Potentialausgleich in Sonderbereichen.
- **Ableitstrom > 3,5 mA** (FU, EMV-Filter): verstärkter PE (≥ 10 mm² Cu bzw. zweiter PE-Anschluss) nach EN 61800-5-1.

## A2 RCD – Fehlerstrom-Schutzeinrichtung (häufigster Prüfungsstoff)

### A2.1 Funktionsprinzip
Ein **Summenstromwandler** umfasst alle aktiven Leiter (L1, L2, L3 + N). Im fehlerfreien Betrieb gilt $\sum I = 0$ → kein Fluss im Wandler. Fließt Strom über einen Fehler nach Erde/PE, entsteht der **Differenzstrom** $I_\Delta=\left|\sum I\right|$ → Sekundärspule → Auslöser schaltet ab. Der RCD schützt **nicht** vor Überlast/Kurzschluss (außer als **FI/LS-Kombination**).

### A2.2 Kenngrößen
- **Bemessungsdifferenzstrom $I_{\Delta N}$:** 10, **30**, 100, **300**, 500 mA.
- Auslösung zwischen **$0{,}5\,I_{\Delta N}$ und $1{,}0\,I_{\Delta N}$** (unter $0{,}5\,I_{\Delta N}$ darf er nicht auslösen).
- **Auslösezeit:** allgemein ≤ 300 ms bei $I_{\Delta N}$; **≤ 40 ms bei $5\,I_{\Delta N}$**. Selektiv **Typ S**: Nichtauslösezeit ≥ 40 ms (Auslösung 130…500 ms bei $I_{\Delta N}$) – nur als **Vorschaltgerät** für selektive Abstufung (z. B. 300 mA S vor 30 mA).
- **Bemessungsstrom** $I_n$ (z. B. 25/40/63 A) muss ≥ Betriebsstrom, Vorsicherung nach Herstellerangabe.
- Polzahl: 2-polig (L, N), **4-polig** (L1–L3, N).

### A2.3 Typen (Stromformen)

| Typ | erkennt | Einsatz | Symbol |
|---|---|---|---|
| **AC** | nur sinusförmigen Wechsel-Fehlerstrom | für Neuanlagen in Deutschland **nicht mehr zulässig**: DIN VDE 0100-530 verlangt mindestens **Typ A** | ~ |
| **A** | AC + **pulsierende** Gleichfehlerströme | Standard Steckdosenkreise, einphasige Elektronik | ~ + Halbwelle |
| **F** | wie A + Mischfrequenz-Fehlerströme (bis 1 kHz, 1-phasige FU) | einphasige drehzahlgeregelte Geräte, Waschmaschinen | – |
| **B** | **allstromsensitiv:** AC, pulsierend, **glatte Gleichfehlerströme**, bis ≈ 2 kHz | **dreiphasige FU**, Gleichrichter, PV, Ladetechnik | glatte Linie + Welle |
| **B+** | wie B bis ≈ 20 kHz (VDE 0664-400) | FU mit hoher Taktfrequenz, Brandschutz | – |

Rangfolge: **B ⊃ F ⊃ A ⊃ AC**. Ein RCD Typ B kann einen defekten Typ A ersetzen (gleiche $I_{\Delta N}$, $I_n$, Polzahl); **umgekehrt nicht**, wenn glatte DC-Fehlerströme auftreten können.

### A2.4 RCD hinter dem Frequenzumrichter
- **Gefahr:** Der 3-phasige FU (B6-Gleichrichter) kann **glatte Gleichfehlerströme** erzeugen. Ein Typ-A-RCD wird dadurch **vormagnetisiert („erblindet“)** und löst im Fehlerfall **nicht mehr aus** → bei dreiphasigem FU **allstromsensitiven Typ B/B+** einsetzen (Prüfungsfall: „Für den Einsatz am Frequenzumrichter wird die allstromsensitive RCD benötigt“).
- **Fehlauslösungen** durch **Ableitströme** (EMV-Filter, Kapazität der geschirmten Motorleitung, Einschaltstoß): $I_{\Delta N}$ größer wählen (300 mA), kurze Motorleitung, Netzfilter beachten, **ein RCD je FU**.
- Arbeiten am FU erst nach **Netztrennung** und Ablauf der **Entladezeit** des Zwischenkreises (laut Typenschild/Handbuch, meist 5 min), Spannungsfreiheit messen (5 Sicherheitsregeln).

### A2.5 Einsatz als Zusatzschutz (DIN VDE 0100-410)
**RCD ≤ 30 mA** vorgeschrieben für: Steckdosen-Endstromkreise **bis 32 A** (auch für Laien zugänglich), Endstromkreise **im Außenbereich** (bis 32 A), Beleuchtungsstromkreise in Wohnungen, Badezimmer/Feuchträume, Baustellen. Für Motorstromkreise, Hauptverteilungen: 100/300 mA zum **Brandschutz** (≥ 300 mA).

### A2.6 Installation und Fehlerquellen
- **Neutralleiter** hinter dem RCD **nicht** mit anderen Stromkreisen brücken → Fehlauslösung. Keine N-PE-Verbindung hinter dem RCD.
- RCD **vor** der Schaltgerätekette so platzieren, dass alle aktiven Leiter durchlaufen.
- **Ableitstromsummierung** vieler Verbraucher (Netzfilter!) → Aufteilung auf mehrere RCDs.
- **Prüftaste** betätigen: nichtstationär arbeitstäglich, stationär ≈ alle 6 Monate (DGUV-Richtwerte).

### A2.7 Prüfen des RCD (DIN VDE 0100-600, Prüfung der Wirksamkeit)
Reihenfolge **Besichtigen → Erproben (Prüftaste) → Messen**:

| Messung | Anforderung |
|---|---|
| **Auslösestrom** (Rampe) | Auslösung zwischen $0{,}5\,I_{\Delta N}$ und $I_{\Delta N}$ |
| **Auslösezeit** bei $I_{\Delta N}$ und $5\,I_{\Delta N}$ | ≤ 300 ms bzw. ≤ 40 ms (Typ S: Herstellerwerte) |
| **Berührungsspannung** $U_B$ | ≤ 50 V bei $I_{\Delta N}$ |
| Funktionsprüfung | Prüftaste, Anlage spannungslos |

**Schleifenimpedanz in RCD-geschützten Kreisen messen:** Das Messgerät treibt einen Prüfstrom über PE; dieser wird vom RCD als Fehlerstrom erkannt und **löst ihn ungewollt aus**. Abhilfe: Messfunktion **„RCD-sicher“** (Messstrom ≪ 15 mA, z. B. 10 mA mit Gleichanteil), RCD kurzzeitig überbrücken (nur durch Elektrofachkraft, unter Aufsicht, Rückbau!), oder Messen vor dem RCD (Verteilerseite).

### A2.8 Typische Prüfungsaussagen (richtig/falsch)

| Aussage | Bewertung |
|---|---|
| RCD erkennt Differenzstrom aus der Summe der Leiterströme | richtig |
| RCD ersetzt den Überlastschutz | falsch |
| Typ A genügt hinter jedem FU | **falsch**, bei dreiphasigem FU Typ B |
| Typ B kann Typ A ersetzen | richtig |
| 30-mA-RCD ist Zusatzschutz | richtig |
| Messung der Schleifenimpedanz kann RCD auslösen | richtig |

## A3 Isolationsüberwachung (Isolationswächter, IT-System)

**IT-System:** Quelle (Trafo/Generator) **isoliert gegen Erde** oder hochohmig geerdet; Körper über PE geerdet (Schutzerdung).

| Fehlerfall | Folge | Schutz |
|---|---|---|
| **1. Fehler** (Körper-/Erdschluss) | nur kleiner kapazitiver Strom, **keine gefährliche Berührungsspannung**, Betrieb kann weiterlaufen | **Isolationsüberwachungseinrichtung (IMD, „Isowächter“)** meldet (optisch/akustisch), Fehlersuche und Beheben |
| **2. Fehler** (an anderem Außenleiter) | Kurzschluss über PE | Überstromschutz oder RCD schaltet ab (Abschaltbedingung wie TN) |

- **Isolationswächter** (EN 61557-8): misst **dauernd im Betrieb** den Isolationswiderstand zwischen aktiven Leitern und Erde über überlagerte Messspannung (Gleichspannung bzw. Impulse). Ansprechwert einstellbar (herstellerabhängig, z. B. 50…500 kΩ). Unterschreitung → Meldung.
- Abgrenzung: **Isolationsmessgerät** (Prüfgerät, 500 V DC, **nur spannungsfrei** bei Erstprüfung/Wiederholungsprüfung, Mindestwert 1 MΩ) ≠ **Isolationswächter** (Dauerüberwachung, Betriebsmittel).
- Isolationsfehlersuchgeräte (EN 61557-9) lokalisieren den fehlerhaften Abgang.
- **Einsatz** bei hohen Verfügbarkeitsanforderungen oder erhöhter Gefahr: Operationssäle (medizinisch genutzte Räume Gruppe 2), Prozesstechnik, Bergbau, Brandmelde-/Sicherheitsstromversorgung, Bühnen/Studios, Produktion mit Verfügbarkeit.
- Vorteil: Anlage fällt bei erstem Fehler **nicht aus**. Nachteil: Aufwand, geschulte Elektrofachkraft, zweiten Fehler vermeiden.

---

# Teil B – Überlast- und Kurzschlussschutz (Leitungsschutz, Motorschutz)

## B1 Begriffe und Schutzziele

| Begriff | Bedeutung |
|---|---|
| **Überlast** | Strom $>$ Bemessungswert, aber im **gesunden** Stromkreis; erwärmt Leitung/Gerät allmählich |
| **Kurzschluss** | Strom sehr hoch (Impedanz ≈ 0, Fehler zwischen aktiven Leitern); thermisch/dynamisch gefährlich, **sofortige** Abschaltung |
| **Überstrom** | Oberbegriff (Überlast + Kurzschluss) |
| **Leitungsschutz** | schützt die **Leitung** (Querschnitt) |
| **Geräte-/Motorschutz** | schützt **Verbraucher** (Wicklung, Halbleiter) |
| **Selektivität** | nur die **fehlerstellennächste** Schutzeinrichtung löst aus |

## B2 Leitungsschutz – Auslegungsbedingungen

$$I_B\le I_n\le I_Z\qquad I_2\le1{,}45\cdot I_Z\qquad\text{(Überlast)}$$

$I_B$ Betriebsstrom, $I_n$ Nennstrom der Schutzeinrichtung, $I_Z$ Strombelastbarkeit der Leitung (Verlegeart, Häufung, Temperatur), $I_2$ großer Prüfstrom ($1{,}45\,I_n$ bei LS) – Bedingung ist **erfüllt, wenn $I_n\le I_Z$**.

**Kurzschlussschutz:**
- **Schaltvermögen** $I_{cn}\ge I_{k,max}$ am Einbauort (Haus: 6 kA; Verteilung: 10 kA).
- **Abschaltbedingung** $Z_S\cdot I_a\le U_0$ (Teil A1.4); kleinster Kurzschlussstrom $I_{k,min}\ge I_a$.
- **Wärmebelastung:** $I^2\cdot t\le k^2\cdot S^2$ ($k=115$ Cu/PVC, $143$ Cu/VPE; $S$ in mm², $t$ Abschaltzeit).
- Spannungsfall ≤ 3…4 % (Formel in [[04_Funktions-und-Systemanalyse]]).

## B3 Leitungsschutzschalter (LS-Schalter, MCB)

**Auslöser:** **thermisch** (Bimetall → Überlast, zeitverzögert) + **magnetisch** (Spule → Kurzschluss, sofort, < 0,1 s).

| Charakteristik | Magnetischer Ansprechbereich | Einsatz |
|---|---|---|
| **B** | $3\ldots5\cdot I_n$ | Steckdosen, Leitungsschutz, **lange Leitungen/kleiner $I_k$** (gute Abschaltbedingung) |
| **C** | $5\ldots10\cdot I_n$ | allgemeine Verbraucher, induktive Last, Beleuchtung, Motoren kleiner Leistung |
| **D** | $10\ldots20\cdot I_n$ | hohe Einschaltströme (Trafos, Motoren mit schwerem Anlauf) |
| K | $8\ldots14\cdot I_n$ | Motoren, Trafos |
| Z | $2\ldots3\cdot I_n$ | Halbleiter/Elektronik |

Konventionelle Werte (Überlastbereich): **nicht auslösen** bis $1{,}13\,I_n$ (Prüfzeit 1 h), **sicher auslösen** bei $1{,}45\,I_n$ (innerhalb 1 h). Dazwischen verläuft die Auslösekennlinie (Band **frühestens … spätestens**).

**Auslösezeit aus der Kennlinie lesen (Prüfungsmethode):**
1. Verhältnis $I/I_n$ bilden (z. B. 30 A an B20: $30/20=1{,}5$).
2. Senkrechte bei diesem Wert ins Zeit-Strom-Diagramm legen.
3. Schnittpunkt mit der **unteren** Kurve = **frühestens**, mit der **oberen** Kurve = **spätestens** Auslösezeit.
4. Für **sofortiges** Abschalten: Strom oberhalb des magnetischen Bereichs (B: ≥ $5\,I_n$, C: ≥ $10\,I_n$, D: ≥ $20\,I_n$), z. B. B20 → mindestens 100 A.

**Motoranlauf am LS:** Anlaufstrom $I_A=4\ldots8\,I_N$ (kurzzeitig). Ist $I_A$ größer als der magnetische Ansprechwert, löst der LS **sofort** aus. Beispiel: Motor mit $I_N=11{,}5\ \text{A}$, $I_A=7\,I_N=80{,}5\ \text{A}$: LS **B16** (48…80 A) löst beim Anlauf aus; LS C16 (80…160 A) grenzwertig; **D16** (160…320 A) oder **Motorschutzschalter** verwenden. Deshalb ist ein LS B20 für Motorzuleitungen mit hohem Anlaufstrom **nicht ratsam** (aber: der Kurzschlussschutz/Abschaltbedingung kann für B günstiger sein → Abwägung).

## B4 Schmelzsicherungen

| Betriebsklasse | Bedeutung | Anwendung |
|---|---|---|
| **gG** | Ganzbereichsschutz, Allgebrauch | **Leitungs**- und allgemeiner Geräteschutz (Überlast + Kurzschluss) |
| **aM** | Teilbereichsschutz (Motor) | **nur Kurzschluss**, braucht zusätzlich Überlastrelais; hohe Anlaufströme |
| **gR/aR** | superflink | Halbleiter-/Umrichterschutz |
| gPV | Photovoltaik | – |

Bauformen: **NH**, Neozed (D01…D03), Diazed (D2…D3), Zylindersicherungen (10×38). **Passeinsatz-Farben** (Neozed/Diazed): 2 A rosa · 4 A braun · 6 A grün · **10 A rot · 16 A grau · 20 A blau · 25 A gelb** · 35 A schwarz · 50 A weiß · 63 A kupfer. **Selektivität** von Schmelzsicherungen: Nennstromverhältnis ≥ 1 : 1,6 (nach Herstellerangabe).

## B5 Motorschutz

### B5.1 Anforderungen und Schutzfunktionen
Ein Motor darf **kurzzeitig** den Anlaufstrom führen, **nicht dauernd** Überlast. Zu schützen: **Überlast**, **Phasenausfall** (zwei Phasen tragen $\approx1{,}73\times$ Strom), **blockierter Läufer**, **Kurzschluss**, **Übertemperatur** (Umgebung, Kühlung, FU-Betrieb bei niedriger Drehzahl, Schalthäufigkeit).

```mermaid
flowchart TD
    A["Motor schützen"] --> B{"Wicklungstemperatur<br/>direkt erfassbar?"}
    B -- ja --> C["PTC-Kaltleiter + Auslösegerät<br/>= Motorvollschutz"]
    B -- nein --> D["Stromabhängig:<br/>Motorschutzschalter / Thermorelais"]
    C --> E["zusätzlich Kurzschlussschutz<br/>(Sicherung / MSS / LS)"]
    D --> E
```

### B5.2 Motorschutzschalter (MSS, Motorschutz-Leistungsschalter)
- Kombination aus **thermischem Überlastauslöser** (einstellbarer Strombereich, **phasenausfallempfindlich**, Differentialauslösung) und **magnetischem Kurzschlussauslöser** (fest, ca. $12\ldots14\cdot I_e$).
- **Einstellung:** Überlaststrom = **Bemessungsstrom des Motors $I_N$ aus dem Typenschild** bei der **gewählten Schaltung** (Stern bei 400 V: 8,1 A usw.), innerhalb des Einstellbereichs (z. B. 6,3…10 A).
- **Auslöseklassen** (IEC 60947-4-1), Auslösezeit bei **$7{,}2\cdot I_e$** (kalter Zustand):

| Class | Auslösezeit bei $7{,}2\,I_e$ | Verwendung |
|---|---|---|
| **10A** | 2…10 s | Standard, schneller Schutz |
| **10** | 4…10 s | Normalanlauf |
| **20** | 6…20 s | schwerer Anlauf (Lüfter, Zentrifuge) |
| **30** | 9…30 s | sehr schwerer Anlauf |

Bei $1{,}05\,I_e$ **keine** Auslösung innerhalb 2 h; bei $1{,}2\,I_e$ **Auslösung** innerhalb 2 h; bei $1{,}5\,I_e$ je nach Klasse ≤ 2…12 min (Class 10: ≤ 4 min).
- **Aussagen für die Prüfung:** MSS enthalten einen **Kurzschlussauslöser** (keine Vorsicherung nötig, solange $I_{k}\le$ Schaltvermögen; sonst Vorsicherung nach Datenblatt) · MSS **schalten** Motoren (Handbetrieb) · **Koordination Typ 1** (Schaden am Starter zulässig, kein Personenschaden) / **Typ 2** (keine Beschädigung, leichtes Verschweißen zulässig).

### B5.3 Motorschutzrelais / Thermorelais (hinter Schütz)
- Bimetall oder elektronisch, Überlastschutz; **Kurzschlussschutz** separat (Sicherung/LS).
- **Einstellung = $I_N$ (Typenschild)** bei direkter Einspeisung.
- **Stern-Dreieck-Anlauf:**
  - Relais **in der Netzzuleitung** (vor den Schützen): Einstellung $I_N$ (Leiterstrom).
  - Relais **im Strang** (im Dreieckzweig nach dem Schütz): Einstellung $I_{ein}=\dfrac{I_N}{\sqrt3}=0{,}58\cdot I_N$ (Strangstrom).
- Hilfskontakte **95–96** (Öffner → Steuerstromkreis, Abschalten), **97–98** (Schließer → Meldung).
- Auslösung **löscht** Schütz → Neustart nur nach **Rückstellung**.

**Beispiel (eigene Zahlen):** Motor 4 kW, 400 V Y, $I_N=8{,}1\ \text{A}$ (Typenschild aus [[02_Frequenzumrichter-Antriebe]]): MSS-Bereich 6,3…10 A auf **8,1 A**; Schütz AC-3 ≥ 9 A; Class 10; Kurzschlussauslöser ≈ 130 A; Leitung 1,5 mm² (Strombelastbarkeit je nach Verlegeart ≈ 16…18 A); Vorsicherung nur nach Datenblatt.

### B5.4 Temperaturfühler: Kaltleiter (PTC), Motorvollschutz
- **PTC-Kaltleiter** im Wickelkopf (meist **3 in Reihe**, je Wicklungsstrang): Widerstand **steigt ab Nennansprechtemperatur (NAT) sprunghaft** (z. B. 130/150 °C: von etwa 100 Ω auf > 4 kΩ) → Auslösegerät (Thermistorrelais) schaltet ab; **Ansprechwert aus der Kennlinie ablesen** (Prüfungsaufgabe).
- **Vorteil:** misst die **Wicklungstemperatur direkt** → schützt auch bei blockierter Kühlung, zu hoher Umgebungstemperatur, häufigem Schalten, Überlast **und** FU-Betrieb bei niedriger Drehzahl. Stromabhängige Einrichtungen sehen nur den **Strom**.
- Kombination **Stromüberwachung (Überlast/Kurzschluss) + PTC = Motorvollschutz**.
- Weitere Fühler: **Bimetall-Temperaturwächter („Klixon“)** (Öffner), **Pt100/KTY** (kontinuierliche Messung).
- **Sicherheitsstellung/Drahtbruch:** PTC-Kreis im Ruhestrom (Fühlerbruch = Auslösung).

### B5.5 Motorschutz am Frequenzumrichter
- Interner **elektronischer $I^2t$-Schutz** (thermisches Modell, Auslösezeit abhängig von Überlast und Frequenz; bei niedrigen Frequenzen früher) – **kein** Ersatz für PTC bei Kühlungsausfall.
- **PTC/Pt100-Eingang** des FU nutzen; Bimetall-Relais hinter dem FU **nicht empfohlen** (Oberschwingungen/PWM-Strom).
- Sanftstarter haben eingebauten Motorschutz.
- **Ex-Motoren** (Ex e): Auslösung innerhalb der **$t_E$-Zeit** → siehe Teil D.

### B5.6 Überlastschutz im Steuerstromkreis
- **24-V-DC-Versorgung:** Sicherung/Elektronische Strombegrenzung (Netzteil), **Selektivität** zu abgehenden Kreisen; Sicherungsautomaten Charakteristik **B/C** mit Mindestkurzschlussstrom (Netzteil kann oft nur 1,5…3 · I_n liefern) → **elektronische Sicherung/Selektivitätsmodule**.
- **Transformator:** primär- und sekundärseitiger Überlast-/Kurzschlussschutz.

## B6 Überspannungsschutz (Kurzüberblick)
**SPD** (Überspannungsschutzeinrichtungen) Typ **1** (Blitzstrom, Haupteinspeisung), Typ **2** (Verteilung), Typ **3** (Endgerät); Koordination mit Vorsicherung; Schutz von SPS/24-V/Signalen (Blitzschutzzonen). Kam in den letzten fünf Prüfungen **nicht** vor.

## B7 Prüfungsfragen Teil B – Kurzantworten

| Frage | Kernaussage |
|---|---|
| Auf welchen Wert Motorschutzrelais einstellen (Δ am 400-V-Netz)? | Strangstrom ($I_N/\sqrt3\approx0{,}58\,I_N$), wenn Relais im Strang; sonst $I_N$ |
| Was ist ein Motorvollschutz? | Strom- **und** Temperaturüberwachung (PTC) in Kombination |
| Vorteil Kaltleiter ggü. Bimetall? | direkte Wicklungstemperatur, schützt auch bei Kühlungsausfall/FU-Betrieb |
| Fachbegriff der Schutzeinrichtung mit Kaltleiter? | Temperaturabhängige Motorschutzeinrichtung (Kaltleiterschutz, **Motorvollschutz**) |
| Löst LS B20 beim Motoranlauf aus? | ja, wenn $I_A>5\,I_n$ (100 A); besser C/D oder MSS |
| Welcher Strom lässt LS B16 sofort auslösen? | ≥ $5\cdot16=80\ \text{A}$ |
| Wofür gG, wofür aM? | gG: Leitung/Überlast+Kurzschluss; aM: nur Kurzschluss, mit Überlastrelais |
| Auslöseklasse 10A/10/20/30? | Auslösezeit bei $7{,}2\,I_e$: 2…10 / 4…10 / 6…20 / 9…30 s |
| Wozu dient die Kennlinie? | Auslösezeit aus $I/I_n$ ablesen (frühestens/spätestens) |

---

# Teil C – IP-Schutzart (DIN EN 60529, VDE 0470-1)

## C1 Aufbau des Codes

`IP` + **1. Kennziffer** (Fremdkörper/Berührung, 0…6) + **2. Kennziffer** (Wasser, 0…9) + optional **Zusatzbuchstabe** (A–D Berührungsschutz) + **ergänzender Buchstabe** (H, M, S, W). **„X“** = nicht angegeben/nicht geprüft (z. B. IPX4).

| 1. Kennziffer | Schutz gegen feste Körper                                        | Berührungsschutz |
| ------------- | ---------------------------------------------------------------- | ---------------- |
| 0             | kein Schutz                                                      | –                |
| 1             | ≥ 50 mm                                                          | Handrücken       |
| 2             | ≥ 12,5 mm                                                        | Finger           |
| 3             | ≥ 2,5 mm                                                         | Werkzeug/Draht   |
| 4             | ≥ 1 mm                                                           | Draht            |
| **5**         | **staubgeschützt** (Staub kann eindringen, aber nicht schädlich) | Draht            |
| **6**         | **staubdicht** (kein Staub eindringt)                            | Draht            |

| 2. Kennziffer | Schutz gegen Wasser |
|---|---|
| 0 | kein Schutz |
| 1 | senkrechtes Tropfwasser |
| 2 | Tropfwasser, Gehäuse bis 15° geneigt |
| 3 | **Sprühwasser** bis 60° |
| **4** | **Spritzwasser** allseitig |
| **5** | **Strahlwasser** (Düse 6,3 mm, 12,5 l/min) |
| **6** | **starkes Strahlwasser** (12,5 mm, 100 l/min) |
| **7** | **zeitweiliges Untertauchen** (1 m, 30 min) |
| **8** | **dauerndes Untertauchen** (nach Herstellervereinbarung) |
| 9 | Hochdruck-/Dampfstrahl (80 °C, 80…100 bar), z. B. IP69K |

Beispiele: **IP20** (Finger, kein Wasser: Schaltschrankklemmen) · **IP44** (≥ 1 mm, Spritzwasser) · **IP45** (≥ 1 mm, **Strahlwasser**) · **IP54** (staubgeschützt, Spritzwasser: Schaltschrank-Standard) · **IP55** (Motoren, Meldeleuchten) · **IP65** (staubdicht, Strahlwasser) · **IP67** (staubdicht, zeitweiliges Untertauchen: M12-Sensoren, Feldgeräte) · **IP69K** (Lebensmittel, Reinigung).

## C2 Geräte nach Einsatzort wählen (Auswahlaufgabe)

| Umgebung | Mindestanforderung |
|---|---|
| Schaltschrank in sauberem Raum | IP20 (Klemmen), Schrank IP54 |
| Werkstatt/Produktion, Staub | IP5x–6x |
| Spritzwasser (Bearbeitung, Außen) | IPx4 |
| **Reinigung mit Strahlwasser** | IPx5/x6 |
| Außen, Regen, Wind | IPx4 oder höher |
| Tauchen/Überflutung | IPx7/x8 |
| Hochdruckreinigung/Dampf (Lebensmittel) | IPx9K |

Auswahlbeispiel „Motoren“: gleiche Leistung, aber Motor 1 **S1, IP51**, Motor 2 **S1, IP45**, Motor 3 **S3, IP42**, Motor 5 **S1, IP42**. Bei **Dauerbetrieb** (S1) und Reinigung mit **Strahlwasser** ist **Motor 2 (IP45)** geeignet; **S3** = Aussetzbetrieb (nicht für Dauerlast).

## C3 Schutzart erhalten (häufige Frage)
- **Deckel/Kappe/Frontring montieren**, Dichtungen intakt (z. B. Meldeleuchte nur **mit aufgesetzter Kappe** IP54).
- **Kabelverschraubung** passend zum Leitungsdurchmesser, richtig anziehen; nicht benutzte Öffnungen mit **Blindstopfen** verschließen.
- **Steckverbinder** (M12/M8) verschrauben, Blindkappen auf freie Buchsen.
- Richtige **Einbaulage**/Kondenswasserableitung, Dichtflächen sauber.
- **Schaltschrank mit Filterlüfter** hat niedrigere IP (z. B. IP54 → ggf. IP44) – für Staub/Wasser **Klimagerät** (geschlossen) wählen. Lüfterbedarf grob: $\dot V\approx\dfrac{3{,}1\cdot P_V}{\Delta\vartheta}$ in m³/h ($P_V$ in W, $\Delta\vartheta$ in K).
- Zusätzlich: **IK-Code** (Schlagfestigkeit, IK00…IK10, EN 62262) – nicht mit IP verwechseln.
- IP **≠** Schutzklasse **≠** Zündschutzart.

---

# Teil D – Ex-Schutz (Explosionsschutz)

Gewicht: gering (ca. 7 Treffer in 5 Prüfungen), aber **klar wiederkehrende Aufgabentypen**: Eigensicherheit-Nachweis (maximale Leitungslänge), Zündschutzart benennen, Zonen/Kategorie zuordnen, Kennzeichnung von Ex-i-Leitungen, Warnhinweise lesen, **PROFIBUS PA im Ex-Bereich**.

## D1 Rechtsrahmen und Grundlagen

| Regelwerk | Inhalt |
|---|---|
| **Richtlinie 2014/34/EU (ATEX-Produktrichtlinie)** | Anforderungen an **Geräte/Schutzsysteme** (Hersteller, CE + Ex-Kennzeichnung) |
| **Richtlinie 1999/92/EG (ATEX-Betriebsrichtlinie)** | Schutz der Beschäftigten – Betreiberpflichten (Zoneneinteilung, Explosionsschutzdokument) |
| **BetrSichV**, **GefStoffV** | Umsetzung in Deutschland (Gefährdungsbeurteilung, Explosionsschutzdokument, Prüfung vor Inbetriebnahme/wiederkehrend, befähigte Person) |
| **TRBS 1201 / 2152**, **TRGS 720ff** | Technische Regeln (Prüfungen, Atmosphäre, Zoneneinteilung) |
| **DIN EN IEC 60079-Reihe (VDE 0170/0171)** | Normen: -0 Allgemeines, -10-1/-2 Zoneneinteilung, **-14 Errichten**, **-17 Prüfen/Instandhalten** |
| **DIN EN 1127-1** | Grundlagen Explosionsschutz |

**Explosion entsteht bei:** brennbarer Stoff (Gas/Dampf/Nebel/Staub) in **explosionsfähiger Konzentration** (zwischen UEG und OEG) + Sauerstoff + wirksame **Zündquelle**.

**Dreistufiges Konzept:** **1. Primär:** explosionsfähige Atmosphäre vermeiden/begrenzen (Lüftung, Inertisierung) · **2. Sekundär:** Zündquellen vermeiden (**elektrischer Ex-Schutz**) · **3. Tertiär:** konstruktive Begrenzung der Auswirkung (druckfeste Bauweise, Druckentlastung).

## D2 Zonen und Kategorien

| Zone Gas/Dampf | Zone Staub | Auftreten der explosionsfähigen Atmosphäre | Gerätekategorie |
|---|---|---|---|
| **0** | **20** | ständig, langzeitig oder häufig (> 1000 h/a) | **1G / 1D** |
| **1** | **21** | gelegentlich (10…1000 h/a) | **2G / 2D** (oder 1) |
| **2** | **22** | selten und kurzzeitig (< 10 h/a) | **3G / 3D** (oder 1, 2) |

Die **Zoneneinteilung** nimmt der **Betreiber** vor (Gefährdungsbeurteilung, im Explosionsschutzdokument). Gruppe **I** = Bergbau, Gruppe **II** = übrige Bereiche.

## D3 Kennzeichnung eines Ex-Geräts

Beispiel: **CE 0158 ⟨Ex⟩ II 2G Ex eb IIC T3 Gb**

| Teil | Bedeutung |
|---|---|
| ⟨Ex⟩ | Explosionsschutz-Symbol |
| II | Gerätegruppe (II = nicht Bergbau) |
| 2G | Kategorie 2, **G** = Gas (D = Staub) |
| Ex eb | **Zündschutzart** (hier: erhöhte Sicherheit „e“) |
| IIC | **Explosionsgruppe** (IIA Propan, IIB Ethylen, **IIC** Wasserstoff/Acetylen = am gefährlichsten) |
| T3 | **Temperaturklasse** (max. Oberflächentemperatur) |
| Gb | **EPL** (Equipment Protection Level) für Zone 1 |

**Temperaturklassen:** T1 450 °C · T2 300 °C · **T3 200 °C** · **T4 135 °C** · T5 100 °C · T6 85 °C. Die maximale Oberflächentemperatur **muss unter der Zündtemperatur** des Gases liegen; höhere Zahl = sicherer. **EPL:** Ga/Gb/Gc (Zone 0/1/2), Da/Db/Dc (Zone 20/21/22).
Staub-Beispiel: **Ex tb IIIC T135°C Db**. Zugehöriges Betriebsmittel (nicht im Ex-Bereich installiert): Kennzeichnung in **eckigen Klammern**, z. B. **[Ex ia] IIC**.

## D4 Zündschutzarten (elektrische Betriebsmittel)

| Kurzzeichen | Zündschutzart | Prinzip | Typische Anwendung/Zone |
|---|---|---|---|
| **d** | **druckfeste Kapselung** | Explosion bleibt im Gehäuse, Flammen werden über Spalt gekühlt | Motoren, Schaltgeräte, Zone 1 |
| **e** | **erhöhte Sicherheit** | im Normalbetrieb **keine** Funken/heißen Flächen, besonders sichere Klemmen/Isolation | Klemmenkästen, Leuchten, Motoren, Zone 1 |
| **i** | **Eigensicherheit** | Strom-/Spannungs-/Energie **begrenzt** unter Zündenergie (ia, ib, ic) | **Sensorik/Messtechnik, PROFIBUS PA**, Zone 0/1/2 |
| **p** | Überdruckkapselung | Gehäuse mit Schutzgas unter Überdruck (Spülen) | große Schaltschränke, Zone 1/2 |
| **m** | Vergusskapselung | Teile in Verguss eingebettet | Elektronik, Zone 1 |
| **o** | Ölkapselung | Betriebsmittel in Öl | Schalter, Trafos |
| **q** | Sandkapselung | Füllung mit Quarzsand | Kondensatoren |
| **n / ec** | nicht funkend / **„ec“** (früher nA) | Zone 2: im Normalbetrieb zündfrei | Zone 2 |
| **t** | **Staub-Ex** durch Gehäuse | Staubdichte Gehäuse + Temperaturbegrenzung | Zone 21/22 |

**Eigensicherheit „ia/ib/ic“:** ia (zwei Fehler, Zone 0), ib (ein Fehler, Zone 1), ic (Normalbetrieb, Zone 2).

## D5 Eigensicherheit – Aufbau und Nachweis

```mermaid
flowchart LR
    subgraph NEX["Nicht Ex-Bereich"]
      Z["Zugehöriges Betriebsmittel<br/>(Speisetrenner / Trennverstärker /<br/>Zenerbarriere) [Ex ia]"]
    end
    subgraph EX["Ex-Bereich (Zone 0/1/2)"]
      F["Eigensicheres Feldgerät<br/>(Sensor / Messumformer)"]
    end
    Z -->|"eigensichere Leitung<br/>(hellblau)"| F
```

- **Eigensicheres Betriebsmittel** im Ex-Bereich + **zugehöriges Betriebsmittel** außerhalb (begrenzt Energie) + **eigensichere Leitung**.
- **Leitungen eigensicherer Stromkreise** werden **hellblau** gekennzeichnet (Mantel/Ader oder Kennzeichnung); Klemmen hellblau; **Abstand/Trennung** zu nicht eigensicheren Leitungen (≥ 50 mm bzw. Trennsteg), getrennte Kanäle.
- Typisches Beispiel: **PROFIBUS PA** (31,25 kbit/s, **blaues** Kabel, FISCO-Modell) und 4…20-mA-Messumformer über Speisetrenner.

**Nachweis der Eigensicherheit (Verschaltung):**

Zugehöriges Betriebsmittel (Ausgang, **Höchstwerte**): $U_o,\ I_o,\ P_o,\ C_o,\ L_o$ · Feldgerät (Eingang): $U_i,\ I_i,\ P_i,\ C_i,\ L_i$ · Leitung: $C'_K,\ L'_K$ je Meter.

$$U_o\le U_i\qquad I_o\le I_i\qquad P_o\le P_i$$

$$C_o\ge C_i+C'_K\cdot l\qquad L_o\ge L_i+L'_K\cdot l$$

$$l_{max}=\min\left(\frac{C_o-C_i}{C'_K},\ \frac{L_o-L_i}{L'_K}\right)$$

**Beispiel (eigene Werte):** $U_o=28\ \text{V}\le U_i=30\ \text{V}$ ✓ · $I_o=93\ \text{mA}\le I_i=100\ \text{mA}$ ✓ · $P_o=0{,}65\ \text{W}\le P_i=0{,}75\ \text{W}$ ✓.
$C_o=83\ \text{nF}$, $C_i=5\ \text{nF}$, $C'_K=120\ \text{pF/m}$ → $l_C=\dfrac{78\ \text{nF}}{0{,}12\ \text{nF/m}}=650\ \text{m}$ · $L_o=5\ \text{mH}$, $L_i=0{,}2\ \text{mH}$, $L'_K=0{,}8\ \mu\text{H/m}$ → $l_L=\dfrac{4{,}8\ \text{mH}}{0{,}0008\ \text{mH/m}}=6000\ \text{m}$ → **$l_{max}=650\ \text{m}$** (der kleinere Wert gilt).

## D6 Ex im Betrieb: Motoren, Errichten, Prüfen
- **Motoren in Ex-Zonen:** Zündschutzart **Ex eb** (Zone 1, Klemmkasten + Wicklung) oder **Ex db** (druckfest); **Temperaturklasse** und **max. Oberflächentemperatur** beachten; **Ex-e-Motoren:** Schutzeinrichtung muss bei **blockiertem Läufer innerhalb der $t_E$-Zeit** auslösen ($t_E$ und $I_A/I_N$ auf dem Typenschild; Auslösung bei $I_A$ innerhalb $t_E$).
- **FU-Betrieb im Ex-Bereich:** nur für FU-Betrieb **bescheinigte Motoren** mit **PTC-Überwachung** (zugelassenes Auslösegerät).
- **Errichten (VDE 0165-1 / IEC 60079-14):** Ex-zugelassene Kabelverschraubungen, Leitungseinführungen, Dichtstopfen, Potentialausgleich/Erdung, Verbot von Funken (z. B. Taschenlampen), Zugentlastung, nicht benötigte Öffnungen mit Ex-Stopfen.
- **Warnhinweis „Explosionsgefahr“:** Stromkreise nicht unter Spannung trennen/verbinden, solange nicht sicher ist, dass **keine explosionsfähige Atmosphäre** vorliegt; Austausch von Komponenten kann die Eignung für Zone/Klasse aufheben.
- **Prüfungen (BetrSichV Anhang 2 Abschnitt 3, TRBS 1201 Teil 1):** **vor erster Inbetriebnahme** (Nr. 4) und **wiederkehrend** (Nr. 5): die **gesamte Ex-Anlage mindestens alle 6 Jahre** (Nr. 5.1, inkl. Explosionsschutzdokument); **Geräte, Schutzsysteme und Sicherheits-/Kontroll-/Regelvorrichtungen** im Sinne der ATEX-Produktrichtlinie 2014/34/EU samt Verbindungseinrichtungen **mindestens alle 3 Jahre** (Nr. 5.2); **Lüftungsanlagen, Gaswarneinrichtungen und Inertisierung jährlich** (Nr. 5.3); stattdessen darf ein wirksames **Instandhaltungskonzept** (Nr. 5.4) die Prüfungen nach 5.2/5.3 ersetzen. Prüfer: **zur Prüfung befähigte Person mit Ex-Zusatzqualifikation** (Anhang 2 Abschnitt 3 Nr. 3), bei erlaubnisbedürftigen Anlagen ggf. zugelassene Überwachungsstelle (ZÜS). Sicht- und Nahprüfungen nach IEC 60079-17. Fristen und TRBS-Stand vor der Prüfung gegen die aktuelle Fassung prüfen ([[11_Rechtsstand-Normen]]).
- **Explosionsschutzdokument** (§ 6 GefStoffV): Gefährdungsbeurteilung, Zonen, Maßnahmen, Prüfungen.
- Blitz-/Potentialausgleich, antistatische Maßnahmen (Erdung, Ableitwiderstand).

## D7 Prüfungsfragen Teil D – Kurzantworten

| Frage | Kernaussage |
|---|---|
| Was bedeutet „Ex ia“? | Zündschutzart Eigensicherheit, Kategorie ia, Zone 0 geeignet |
| Wofür steht T4? | maximale Oberflächentemperatur 135 °C |
| Zone 1 – welche Kategorie mindestens? | Kategorie 2G |
| Wie kennzeichnet man eigensichere Leitungen? | **hellblau**/blau |
| Bis zu welcher Länge Eigensicherheit? | $l_{max}=\min\left(\dfrac{C_o-C_i}{C'_K},\dfrac{L_o-L_i}{L'_K}\right)$ |
| PROFIBUS PA im Ex-Bereich? | ja (eigensicher, 31,25 kbit/s), DP nicht |
| „Schutzart für explosionsgeschützte Betriebsmittel“? | **Zündschutzart** (nicht IP) |
| Warum PTC im Ex-Motor? | direkte Wicklungstemperaturüberwachung, $t_E$-Anforderung |

## D8 Ergänzungen aus weiteren Prüfungen

- **Gerätekategorie 3G/3D** ist **nur für Zone 2 (Gas) bzw. Zone 22 (Staub)** zugelassen. **Nicht zulässig:** Zonen 0, 1, 20 und 21. Kategorie 2 deckt Zone 1/21 und 2/22 ab; Kategorie 1 alle Zonen.
- **Explosionsgruppen IIA/IIB/IIC** nach Zündenergie des Gases: IIA (z. B. Propan) hat die **höchste** Mindestzündenergie, IIC (Wasserstoff, Acetylen) die **niedrigste**. Darum sind die zulässigen **äußeren Induktivität $L_o$ und Kapazität $C_o$** bei IIA **größer** als bei IIC (bei IIC darf nur sehr wenig Energie gespeichert werden). Werte steigen von IIC → IIB → IIA.
- **Ex-i-Analogausgang:** Zulässige Spannung am Ausgang = Quellspannung des Speisetrenners/Transmitters; die benötigte Spannung bei maximaler Bürde nach Abschnitt 2.3.
- **Druckfeste Kapselung (Ex d):** Gehäuse hält dem **inneren** Explosionsdruck stand und überträgt die Explosion nicht nach außen (Zündspalt kühlt die Flammen). Kein Eingriff in Gehäuse und Spalte.
- **Aufdruck am Gehäuse:** Ex-Zeichen, Gerätegruppe (II), Kategorie (2G/3D), Zündschutzart, Explosionsgruppe, Temperaturklasse bzw. Oberflächentemperatur (Staub), EPL, CE mit Kennnummer der benannten Stelle. Siehe D3.
- **Maßnahme gegen explosionsfähige Atmosphäre im Vorratstank:** Inertisierung (Stickstoff), Lüftung, Konzentration unter UEG halten, Zündquellen vermeiden.

---

# Schnellübersicht: Welche Schutzeinrichtung schützt wovor?

| Gefahr | Einrichtung |
|---|---|
| Elektrischer Schlag (Fehlerschutz) | PE + LS/Sicherung/**RCD**, PELV/SELV, SK II |
| Zusatzschutz Personen | **RCD ≤ 30 mA** |
| Erster Fehler in IT-Netz | **Isolationswächter** |
| Kurzschluss | LS (magnetisch), Sicherung gG/aM, MSS-Kurzschlussauslöser |
| Leitungsüberlast | LS (thermisch), gG |
| Motorüberlast | Thermorelais, MSS, FU-$I^2t$ |
| Motor-Übertemperatur | **PTC/Klixon/Pt100** (Motorvollschutz) |
| Eindringen von Wasser/Staub | **IP-Schutzart**, Dichtungen, Kappen |
| Explosionsfähige Atmosphäre | **Zonen, Zündschutzarten (d, e, i, p …)**, Ex-Kennzeichnung |
| Überspannung | SPD Typ 1/2/3 |
| Maschinengefahr | Sicherheitsrelais, Not-Halt → [[05_Systementwurf]] (Abschnitt 6) |
