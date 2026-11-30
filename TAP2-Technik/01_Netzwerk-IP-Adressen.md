---
tags: [TAP2, Netzwerk, IP, Subnetting, Industrial-Ethernet, IT-Sicherheit, FuSy, Systementwurf]
stand: 2026-11-30
---

# Netzwerktechnik: IP-Adressen, Subnetting, Industrial Ethernet

Zurück zu [[00_Index-Systementwurf-FuSy]] · Feldbusse, PROFINET, IO-Link, AS-i: [[06_Bussysteme-Feldbus-Industrial-Ethernet]] · Diagnose-Anwendung: [[04_Funktions-und-Systemanalyse]]

## 1 Grundlagen

### 1.1 OSI-Modell (7 Schichten) mit Automatisierungsbezug

| Schicht | Name | Aufgabe | Beispiele/Geräte |
|---|---|---|---|
| 7 | Anwendung | Dienste für Programme | HTTP, OPC UA, S7-Kommunikation, Modbus |
| 6 | Darstellung | Datenformat, Verschlüsselung | TLS, Zeichencodierung |
| 5 | Sitzung | Verbindungsauf-/abbau | Sessions |
| 4 | Transport | Ende-zu-Ende, **Ports** | TCP (gesichert), UDP (schnell) |
| 3 | Vermittlung | Adressierung/Routing, **IP** | Router, Layer-3-Switch |
| 2 | Sicherung | **MAC**-Adressen, Rahmen | Switch, Bridge |
| 1 | Bitübertragung | Kabel, Pegel | Hub, Repeater, Leitung, Stecker |

Merkhilfe: Daten werden von oben nach unten gekapselt: Daten → Segment (4) → Paket (3) → Frame (2) → Bits (1).

### 1.2 Geräte

| Gerät | Schicht | Verhalten |
|---|---|---|
| Hub | 1 | sendet an alle Ports (veraltet, Kollisionen) |
| Switch | 2 | lernt MAC-Adressen, leitet gezielt weiter; trennt Kollisionsdomänen |
| Router | 3 | verbindet verschiedene Netze/Subnetze, trennt Broadcast-Domänen |
| Gateway | 3–7 | Übergang zwischen unterschiedlichen Netzen/Protokollen (z. B. PROFIBUS ↔ PROFINET) |
| Repeater | 1 | Signalverstärkung/-regeneration, verlängert Segment |
| Firewall | 3–7 | filtert nach Regeln |
| Managed Switch | 2 (3) | VLAN, Port-Spiegelung, Diagnose (SNMP), Ringredundanz (MRP) |

## 2 MAC-Adresse

- **48 Bit** (6 Byte), hexadezimal, z. B. `28-63-36-14-3B-18` oder `28:63:36:14:3B:18`.
- Erste 3 Byte = Herstellerkennung (OUI), letzte 3 Byte = Gerätenummer. Weltweit eindeutige, fest in der Netzwerkschnittstelle hinterlegte **Hardware-Adresse** (Schicht 2).
- Gilt nur im lokalen Netz; Router tauschen sie nicht über Netzgrenzen aus.
- **ARP** ordnet im LAN eine IP-Adresse der zugehörigen MAC-Adresse zu.

## 3 IPv4-Adresse

- **32 Bit**, vier Oktette (je 8 Bit, Wert 0…255), Punkt-Dezimal-Schreibweise `192.168.10.10`.
- Besteht aus **Netzanteil** und **Hostanteil**; die **Subnetzmaske** legt die Grenze fest (1en = Netz, 0en = Host).

Bit-Wertigkeit im Oktett:

| 2⁷ | 2⁶ | 2⁵ | 2⁴ | 2³ | 2² | 2¹ | 2⁰ |
|---|---|---|---|---|---|---|---|
| 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

Beispiele: $192 = 128+64 = 11000000_2$ · $168 = 128+32+8 = 10101000_2$ · $224 = 11100000_2$ · $255 = 11111111_2$.

### 3.1 Spezielle und private Adressbereiche

| Bereich | Bedeutung |
|---|---|
| 10.0.0.0/8 | privat (RFC 1918) |
| 172.16.0.0/12 (172.16.x.x … 172.31.x.x) | privat (RFC 1918) |
| 192.168.0.0/16 | privat (RFC 1918), typisch in Anlagen |
| 127.0.0.0/8 | Loopback (127.0.0.1 = „localhost“) |
| 169.254.0.0/16 | Link-Local (APIPA, kein DHCP erreichbar) |
| 224.0.0.0/4 | Multicast |
| 255.255.255.255 | Broadcast (lokales Netz) |
| 0.0.0.0 | „unbekannt/alle“, z. B. nicht konfigurierte Adresse |

Früher (klassenbasiert): Klasse A 1–126 (/8), B 128–191 (/16), C 192–223 (/24). Heute gilt **CIDR** (klassenlos).

## 4 Subnetzmaske und CIDR

Präfixlänge $n$ = Anzahl der 1-Bits der Maske, geschrieben `/n`.

| CIDR | Subnetzmaske | Blockgröße (letztes relevantes Oktett) | Adressen | nutzbare Hosts |
|---|---|---|---|---|
| /8 | 255.0.0.0 | – | 16 777 216 | 16 777 214 |
| /16 | 255.255.0.0 | – | 65 536 | 65 534 |
| /20 | 255.255.240.0 | 16 (3. Okt.) | 4 096 | 4 094 |
| /22 | 255.255.252.0 | 4 (3. Okt.) | 1 024 | 1 022 |
| /24 | 255.255.255.0 | 256 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 4 | 2 |

Maskenoktett-Werte: 128, 192, 224, 240, 248, 252, 254, 255 (entspricht 1, 2, 3, 4, 5, 6, 7, 8 führenden 1-Bits).

### 4.1 Formeln

$$\text{Adressen im Netz} = 2^{32-n}\qquad N_{\text{Hosts}} = 2^{32-n} - 2$$

$$\text{Netzadresse} = \text{IP} \wedge \text{Maske}\quad(\text{bitweises UND})$$

$$\text{Broadcast} = \text{Netzadresse} \vee \overline{\text{Maske}}\quad(\text{Hostbits alle } 1)$$

$$\text{Hostbereich} = [\text{Netzadresse}+1,\ \text{Broadcast}-1]$$

Blockgröße im „interessanten“ Oktett: $b = 256 - \text{Maskenwert}$. Netzadresse = größtes Vielfaches von $b$, das $\le$ Oktettwert der IP ist.

### 4.2 Rechenschema in 5 Schritten

```mermaid
flowchart TD
    A["IP und Maske gegeben"] --> B["Maske in CIDR /n umrechnen<br/>(1-Bits zählen)"]
    B --> C["interessantes Oktett finden<br/>(erstes Oktett mit Maske ≠ 255)"]
    C --> D["Blockgröße b = 256 − Maskenwert"]
    D --> E["Netzadresse = Vielfaches von b ≤ IP-Oktett<br/>Folgeoktette = 0"]
    E --> F["Broadcast = nächste Netzadresse − 1<br/>(Folgeoktette = 255)"]
    F --> G["Hosts = 2^(32−n) − 2 · Hostbereich = Netz+1 … BC−1"]
```

### 4.3 Durchgerechnete Beispiele (eigene Zahlen)

**Beispiel 1:** SPS `192.168.10.10/24`
- Maske 255.255.255.0 · Netz 192.168.10.0 · Broadcast 192.168.10.255 · Hostbereich .1 – .254 · Hosts $2^8-2 = 254$.

**Beispiel 2:** `10.20.30.77/27`
- Maske 255.255.255.224, $b = 256-224 = 32$; Vielfache von 32: 0, 32, 64, 96 → 64 ≤ 77 < 96.
- Netz 10.20.30.64 · Broadcast 10.20.30.95 · Hostbereich .65 – .94 · Hosts $2^5-2 = 30$.

**Beispiel 3 (Kommunikationsfrage):** SPS `192.168.0.49/24`, HMI `192.168.1.50/24`
- SPS-Netz 192.168.0.0 (Hostbereich .0.1–.0.254). HMI liegt in 192.168.1.0 → **anderes Netz**.
- Ohne Router/Gateway ist **keine** Kommunikation möglich. Lösung: HMI auf 192.168.0.x setzen (z. B. 192.168.0.50) mit Maske 255.255.255.0.

**Beispiel 4 (Maske ermitteln):** Netz soll 60 Teilnehmer fassen.
- $2^n - 2 \ge 60$ → $n_{\text{Host}} = 6$ Bit (62 Hosts) → Präfix $32-6 = 26$ → 255.255.255.192.

**Beispiel 5 (Teilnetz ablesen):** `192.168.0.1/27`
- Maske 255.255.255.224 · Netz 192.168.0.0 · BC 192.168.0.31 · Hosts 30.

**Beispiel 6:** `192.168.0.1` mit Maske 255.255.0.0 (/16)
- Netz 192.168.0.0 · Broadcast 192.168.255.255 · Hostbereich 192.168.0.1 – 192.168.255.254 · $2^{16}-2 = 65\,534$ Hosts.

**Beispiel 7 (in Binär):** Netzadresse aus Binärdarstellung

| | Oktett 1 | Oktett 2 | Oktett 3 | Oktett 4 |
|---|---|---|---|---|
| IP 172.16.5.130 | 10101100 | 00010000 | 00000101 | 10000010 |
| Maske /25 | 11111111 | 11111111 | 11111111 | 10000000 |
| Netz (UND) | 10101100 | 00010000 | 00000101 | 10000000 |
| Dezimal | 172 | 16 | 5 | 128 |

→ Netz 172.16.5.128/25, Broadcast 172.16.5.255, Hostbereich .129 – .254 (126 Hosts).

### 4.4 Häufige Fehler
- Netz- und Broadcastadresse als Hostadresse vergeben (nicht zulässig).
- Hostanzahl ohne „−2“ angeben.
- Gleiche Adresse doppelt vergeben (IP-Konflikt, beide Geräte fallen aus).
- Gateway liegt nicht im eigenen Subnetz.
- Maske nicht gleich eingestellt – Geräte „sehen“ sich teilweise nicht.

## 5 Weitere Parameter eines Netzwerkteilnehmers

| Parameter | Bedeutung |
|---|---|
| IP-Adresse | Gerät im Netz (Schicht 3) |
| Subnetzmaske | Netz-/Hostanteil |
| Standard-Gateway | Router-Adresse für Ziele außerhalb des Subnetzes |
| DNS | Namensauflösung (z. B. hostname → IP), Port 53 |
| DHCP | automatische Adressvergabe (UDP 67/68); in Anlagen meist **feste IP** |
| MAC | Hardware-Adresse, Schicht 2 |
| PROFINET-Gerätename | eindeutiger Name (NameOfStation), per DCP zugewiesen; IP wird vom Controller beim Hochlauf gesetzt |

### Subnetting zur Segmentierung
- Netz teilen, um Broadcasts zu reduzieren, Bereiche (Produktion/Büro) zu trennen, Zugriffe per Firewall zu regeln.
- Beispiel: 192.168.0.0/24 in vier /26-Netze: .0 · .64 · .128 · .192 (je 62 Hosts).
- **VLAN** (IEEE 802.1Q): logische Trennung auf demselben Switch; Kommunikation zwischen VLANs nur über Router/Layer-3.

## 6 Wichtige Protokolle und Ports

| Dienst/Protokoll | Transport | Port |
|---|---|---|
| FTP | TCP | 21 |
| SSH | TCP | 22 |
| Telnet (unsicher) | TCP | 23 |
| DNS | UDP/TCP | 53 |
| DHCP | UDP | 67/68 |
| HTTP / HTTPS | TCP | 80 / 443 |
| NTP | UDP | 123 |
| SNMP | UDP | 161/162 |
| S7-Kommunikation (ISO-on-TCP) | TCP | 102 |
| Modbus TCP | TCP | 502 |
| EtherNet/IP | TCP/UDP | 44818 / 2222 |
| OPC UA | TCP | 4840 |
| MQTT / MQTT TLS | TCP | 1883 / 8883 |
| PROFINET RT | direkt über Ethernet (EtherType 0x8892), kein IP nötig für Echtzeit | – |

**TCP vs. UDP:** TCP verbindungsorientiert, Bestätigung, Wiederholung → zuverlässig; UDP verbindungslos, schnell, ohne Garantie → zeitkritische/zyklische Daten.

## 7 Industrial Ethernet

### 7.1 Ethernet-Standards und Verkabelung

| Standard | Geschwindigkeit | Medium | max. Segmentlänge |
|---|---|---|---|
| 10BASE-T | 10 Mbit/s | Cat3+ | 100 m |
| 100BASE-TX (Fast Ethernet) | 100 Mbit/s | Cat5e, 2 Adernpaare | 100 m |
| 1000BASE-T (Gigabit) | 1 Gbit/s | Cat5e/6, 4 Adernpaare | 100 m |
| 100BASE-FX / 1000BASE-SX/LX | 100 M / 1 G | Lichtwellenleiter (LWL) | km-Bereich |

- Steckverbinder: RJ45 (IP20, Schaltschrank), **M12 D-codiert** (4-polig, IP67, Feld), Push-Pull-RJ45 (IP65/67).
- Farben PROFINET-Kabel (2 Paare): Gelb/Orange/Weiß/Blau; Typ A fest, B flexibel, C Schleppkette.
- Auto-MDI/MDI-X: moderne Ports erkennen Patch/Crossover automatisch.
- LWL: unempfindlich gegen EMV, galvanisch getrennt, große Entfernung, Potentialtrennung zwischen Gebäuden.
- Gesamtdämpfung/Längenbegrenzung beachten; Schirm einseitig/beidseitig nach Herstellerangabe auflegen.

### 7.2 Topologien

```mermaid
flowchart LR
    subgraph Stern
      S1[Switch] --- P1[SPS]
      S1 --- P2[HMI]
      S1 --- P3[Antrieb]
      S1 --- P4[I/O]
    end
    subgraph Linie
      L1[SPS] --- L2[Gerät 1] --- L3[Gerät 2] --- L4[Gerät 3]
    end
    subgraph Ring
      R1[Switch A] --- R2[Switch B] --- R3[Switch C] --- R1
    end
```

| Topologie | Vorteil | Nachteil |
|---|---|---|
| Stern | Ausfall eines Geräts betrifft nur dieses; einfache Diagnose | zentraler Switch = Single Point of Failure, viel Leitung |
| Linie (Daisy Chain) | wenig Verkabelung, in Maschinen üblich | Ausfall eines Geräts/Kabels trennt alle dahinter |
| Ring | **Redundanz**, Umschaltung (MRP typ. < 200 ms) | Managed Switches/Medienredundanz nötig |
| Baum | strukturiert, skalierbar | Aufwand |

### 7.3 PROFINET und weitere Ethernet-basierte Systeme
PROFINET (RT/IRT, Gerätename, DCP, LLDP), EtherCAT, EtherNet/IP, Modbus TCP und POWERLINK stehen vollständig in [[06_Bussysteme-Feldbus-Industrial-Ethernet]] (Abschnitte 5 und 8). Hier nur die netzwerkseitigen Punkte: PROFINET-Geräte brauchen **Gerätename + IP-Adresse + Subnetzmaske** im selben Subnetz wie der Controller; Namensvergabe („taufen“) per DCP; Topologieerkennung per LLDP.

### 7.4 IT-nahe Protokolle (Brücke OT ↔ IT)

| System | Merkmal |
|---|---|
| OPC UA | herstellerneutral, plattformunabhängig, Security integriert (Zertifikate, Verschlüsselung), Brücke OT ↔ IT |
| MQTT | Publish/Subscribe über einen Broker, leichtgewichtig, IIoT/Cloud |
| Modbus TCP | einfach, offen, Register-Zugriff über TCP-Port 502, **keine** eingebaute Security |

## 8 Feldbusse (klassisch)
Alle Feldbusse (PROFIBUS DP/PA, AS-i, IO-Link, CAN/CANopen, Modbus RTU, KNX) mit Kenndaten, Längen/Baudraten, Terminierung, Steckern, Fehlerbildern und Prüfungsfragen: **[[06_Bussysteme-Feldbus-Industrial-Ethernet]]**. Die dortige Kenndatentabelle (Abschnitt 1.2) ist die einzige Stelle, an der diese Werte gepflegt werden.

## 9 IPv6 (Basiswissen)

- 128 Bit, 8 Blöcke à 16 Bit hexadezimal: `2001:0db8:0000:0000:0000:ff00:0042:8329` → kürzbar `2001:db8::ff00:42:8329` (führende Nullen weglassen, **eine** Folge 0-Blöcke durch `::`).
- Präfix/64 üblich (Netz 64 Bit + Interface-ID 64 Bit). Link-Local `fe80::/10`. Kein Broadcast, stattdessen Multicast.
- Adressraum $2^{128} \approx 3{,}4\cdot10^{38}$. In Anlagen bisher meist IPv4.

## 10 IT-/OT-Sicherheit in Automatisierungsnetzen (Datenschutz/Informationssicherheit)

- **Schutzziele:** Vertraulichkeit, Integrität, Verfügbarkeit (in der OT hat **Verfügbarkeit** meist Priorität).
- Maßnahmen: Netzsegmentierung (Zellen/Zonen und Übergänge = *Conduits* nach **IEC 62443**), Firewall/DMZ zwischen Büro-IT und Produktion, sichere Passwörter, deaktivieren nicht benötigter Dienste/Ports, Updates/Patchmanagement, Zugriffsrechte nach Rollen (Need-to-know), Fernwartung nur über VPN/Jumphost, Backup/Wiederherstellung, Protokollierung.
- Unsichere Protokolle (Telnet, HTTP, Klartext-Modbus) möglichst nicht in nicht vertrauenswürdigen Netzen.
- Personenbezogene Daten: DSGVO/BDSG (Zweckbindung, Datenminimierung).

## 11 Netzwerk-Diagnose (FuSy: „netzwerkspezifische Diagnosen auswerten“)

| Symptom | mögliche Ursache | Prüfung |
|---|---|---|
| Gerät nicht erreichbar | falsche IP/Maske, anderes Subnetz, Kabel/Port defekt, Gerätename fehlt | `ping`, Link-LED, IP-Konfiguration prüfen |
| Sporadische Aussetzer | Kabelbruch/Stecker, EMV, Duplex-/Speed-Mismatch, Schleife (Loop) | Statistik am Switch (CRC-/Kollisionszähler), Kabel tauschen/prüfen |
| Gerät „blinkt“ im Netz | falscher Gerätename (PROFINET) | Topologie/Namensvergabe, DCP-Suche |
| Netz langsam | Broadcast-Sturm, zu viele Teilnehmer in einer Broadcast-Domäne | Segmentierung, Port-Spiegelung + Wireshark |
| IP-Konflikt | Adresse doppelt | `arp -a`, Adressplan |
| Feldbus: Teilnehmer fällt aus | Abschlusswiderstand, Leitungslänge, Adresse doppelt | Busanalyse, Diagnose-LEDs, Messen der Abschlusswiderstände |

Werkzeuge: `ping`, `tracert`, `ipconfig`/`ip a`, `arp -a`, Wireshark, Netzwerk-Scanner, Kabeltester (Wire-Map, Länge, Dämpfung), Diagnosepuffer der SPS, Switch-Webinterface.

Ablauf bei Kommunikationsproblem: **Physik (Link-LED/Kabel) → Schicht 2 (MAC, Port, VLAN) → Schicht 3 (IP, Maske, Gateway) → Schicht 4/7 (Port, Dienst, Gerätename/Projektierung)**.

## 12 Mini-Aufgaben zum Selbsttest (Lösung am Ende)

1. `192.168.15.6/24`: Netz-, Broadcastadresse, Hostanzahl?
2. `172.16.40.200/20`: Netzadresse? (Hinweis: 3. Oktett Blockgröße 16)
3. Welche Maske in Binär gehört zu /27?
4. Welches Paar kann kommunizieren (Maske 255.255.255.0)? a) 192.168.1.17 / 192.168.2.18 · b) 10.0.5.9 / 10.0.5.200
5. Wie viele Hosts passen in ein /29?

Lösungen: 1) 192.168.15.0 / 192.168.15.255 / 254 · 2) 172.16.32.0 (Vielfache von 16: 32 ≤ 40 < 48) · 3) 11111111.11111111.11111111.11100000 · 4) nur b) · 5) $2^3-2=6$
