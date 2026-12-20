# bmps-reverse-engineering

Reverse Engineering des **BMPS** (Battery Management Power System) der PocketQube-Plattform **QUBIK** von der Libre Space Foundation.

- Originalprojekt: [librespacefoundation/qubik/qubik-bmps][repo], Lizenz [CERN OHL v1.2][license]
- Untersuchter Stand: `master`, Commit [`3bcf2fef`][c-head] vom 10.06.2026
- Werkzeug: KiCad 10

> **So sind die Aussagen belegt**
>
> Jede Aussage hat einen Link auf die genaue Stelle: Datenblatt-Seite, Zeile im Schaltplan, Abschnitt in Doku oder Wiki.
> Was nicht direkt in einer Quelle steht, ist markiert:
>
> - **[Datei]** selbst aus `bmps.kicad_pcb` oder `bmps.kicad_sch` ausgelesen
> - **[Rechnung]** selbst nachgerechnet
> - **[Deutung]** eigene Erklärung, nirgends belegt
>
> Was nirgends steht, steht unter [Offene Fragen](#offene-fragen).
> Netznamen stehen in `Code-Schrift`, genau wie in KiCad. So kann man sie dort suchen.

## Überblick

Das Board hat drei Aufgaben:

1. Es verbindet die **zwei Akkus** mit dem Satelliten, über **zwei Kill-Switches**.
2. Der Regler **U1** macht aus der Akkuspannung **3,3 V** für den PQ9-Bus.
3. Der Fuel Gauge **U2** misst Spannung, Strom und Temperatur der Akkus und berechnet daraus den Ladezustand.

```mermaid
flowchart LR
    BAT["Akkus<br/>2x NP-BX1 an J2"]
    K1["Kill-Switch 1<br/>J1 Pin 3 und 4"]
    REG["Regler U1<br/>TPS621361"]
    BUS["PQ9-Bus<br/>V1 = 3,3 V"]
    RS["Rs1 und Rs2<br/>je 20 mΩ, parallel"]
    K2["Kill-Switch 2<br/>J1 Pin 1 und 2"]
    FG["Fuel Gauge U2<br/>MAX17261"]

    BAT -->|"Vbat+"| K1
    K1 -->|"EPS-PWR"| REG
    REG -->|"3v3"| BUS
    BAT ---|"Vbat-"| RS
    RS ---|"KILL-GND"| K2
    K2 ---|"GND"| BUS
    RS -.->|"Strom"| FG
    BAT -.->|"Spannung und Temperatur"| FG
```

So liest man das Bild:

- Oben läuft der Plus-Weg zum Bus, unten der Minus-Weg zurück.
- Gestrichelt ist, was der Fuel Gauge misst.
- Die Solarpanels fehlen im Bild. Sie hängen an `Vbat+` und `GND`, siehe [Warum der Aufbau so ist](#warum-der-aufbau-so-ist).

**Strompfad** **[Datei]**:

- **Hinweg:** Akkus → J2 → `Vbat+` → Kill-Switch 1 (J1 Pin 3/4) → `EPS-PWR` → U1 → `3v3` → PQ1 Pin 5 (V1).
- **Rückweg:** `GND` → Kill-Switch 2 (J1 Pin 2/1) → `KILL-GND` → Rs1/Rs2 → `Vbat-` → Akkus.

Die Kill-Switches selbst sitzen nicht auf dem Board. J1 führt ihre Kontakte nach außen:

- Die Notiz im Schaltplan nennt die Pins `Kill11`/`Kill12` und `Kill21`/`Kill22` ([Schaltplan Z. 2529][s2529]).
- Die Kabel-Doku nennt J1 Pin 1 `KILL-GND` ([Cabling][cab-j1]).
- Das Prinzip zeigt das [Kill-Switch-Bild der QUBIK-Doku][killsw].

## Vorgehen

Vorgeschlagener Ablauf (eigene Methode, keine Quelle):

1. **Quellen sammeln:** Schaltplan, Platine, Stückliste, Datenblätter, Doku, Issues und Commits. Die Stückliste bekommt man in KiCad über *Tools → Generate Bill of Materials*.
2. **In Blöcke teilen:** Strompfad, Regler, Messung, Stecker.
3. **Pro Chip vier Stellen im Datenblatt lesen:** Pin-Beschreibung, Beispielschaltung, Bauteilauswahl, Layout-Regeln. Fast jedes Bauteil um die zwei Chips steht dort mit genau diesem Wert.
4. **Pro Bauteil eine Zeile anlegen:** Referenz, Wert, Teilenummer, Aufgabe, warum dieser Wert, Quelle mit Seite.
5. **Was nirgends steht, als offene Frage notieren**, statt zu raten.
6. **Am echten Board prüfen:** Aufdruck, Lötbrücke, Widerstände nachmessen.

## Warum der Aufbau so ist

### Zwei Kill-Switches, im Plus- und im Minus-Weg

- Kill-Switch 1 trennt `Vbat+` von `EPS-PWR`. Kill-Switch 2 trennt `KILL-GND` von `GND` **[Datei]**, ([Z. 2529][s2529]).
- Die Solarpanels hängen an VBAT+ und GND ([Kill-Switch-Bild][killsw]).
- Im Schaltplan heißen J1 Pin 5/6 `TopPV-`/`TopPV+` ([Z. 2529][s2529]). **[Deutung]** Das ist das obere Solarpanel.
- **[Deutung]** Ist Kill-Switch 2 offen, fehlt der Rückweg von `GND` zum Akku-Minus. Dann können auch die Solarpanels die Akkus nicht laden.
- **[Deutung]** Allgemein üblich ist, dass ein Satellit bis zum Aussetzen stromlos sein muss. Im Repo steht dieser Grund nicht.

### Messwiderstand im Minus-Weg

- Rs1/Rs2 liegen zwischen `Vbat-` und `KILL-GND` **[Datei]**.
- Die Beispielschaltung im Datenblatt hat den Messwiderstand genauso auf der Minus-Seite ([MAX17261 S. 30][m30], [S. 1][m1]).
- Die Masse des MAX17261 (Pins GND, CSPL und EP) ist `Vbat-`, also der Akku-Minus. CSN hängt an `KILL-GND` **[Datei]**.
- Laut Datenblatt geht CSN als Kelvin-Anschluss an die Systemseite des Widerstands, GND und CSPL an die Zellseite ([S. 12][m12]).

### Fuel Gauge direkt am Akku

- BATT von U2 hängt an `Vbat+`, seine Masse an `Vbat-`. Er sitzt also vor beiden Kill-Switches **[Datei]**.
- So gewollt laut [Issue #30][i30] und [Commit cdf8217b „Connect MAX17261 to BAT+“][c-cdf8].
- In v1.3 war die Versorgung noch über eine 3-Wege-Lötbrücke wählbar ([Commit 1c4902a6][c-1c49]).
- **[Deutung]** So bleibt der Fuel Gauge auch bei offenen Kill-Switches versorgt und behält seinen Zustand.

### Regler läuft immer

- EN von U1 hängt direkt an `EPS-PWR` **[Datei]**. U1 läuft also, sobald Kill-Switch 1 geschlossen ist.

### Zwei Akkus, parallel auf dem Board

- J2 Pin 1 und 2 (`Vbat1+`, `Vbat2+`) liegen beide auf `Vbat+`. Pin 3 und 4 (`Vbat1-`, `Vbat2-`) liegen beide auf `Vbat-` **[Datei]**, ([Z. 2486][s2486]).
- Die Akkus sind 2× NP-BX1 ([Issue #11][i11]).

## Regler-Block: U1 und Umgebung

| Teil | Wert, Teilenummer | Aufgabe | Warum genau so | Quelle |
|---|---|---|---|---|
| U1 | TPS621361 (`TPS621361RGXR`) | macht aus `EPS-PWR` 3,3 V (`3v3`) | Eingang 3–17 V, 4 A, 18 µA Ruhestrom, 100-%-Modus. Bei dieser Variante ist die Ausgangsentladung abgeschaltet. Abschaltung bei 2,6 V, Einschalten bei 2,9 V. Vorgabe im Schaltplan: Vin 3,0–4,3 V, Vout 3,3 V, Iout 1,0 A. **[Deutung]** Vin darf bis 3,0 V sinken, also unter 3,3 V. Dafür braucht es den 100-%-Modus: V1 liegt dann knapp unter der Akkuspannung. | [TI S. 1][t1], [S. 5][t5], [Z. 2507][s2507] |
| L1 | 2,2 µH (`XEL4030-222MEC`) | Speicherspule zwischen SW und `3v3` | TI empfiehlt 2,2 µH und listet genau diese Coilcraft-Spule. | [TI S. 13][t13], [S. 14][t14] |
| C3 | 10 µF (`GCM31CC71E106KA03K`) | Eingangskondensator an `EPS-PWR` | TI empfiehlt 10 µF, so nah wie möglich an VIN. | [TI S. 14][t14], [S. 3][t3] |
| C2 | 47 µF (`GRM31CR60J476ME19L`) | Ausgangskondensator an `3v3` | TI empfiehlt 47 µF. VOS kommt direkt an den Ausgangskondensator. | [TI S. 14][t14], [S. 3][t3] |
| R2, R3 | 374k / 100k | Spannungsteiler `3v3` → FB → `GND` | Die Referenz an FB ist 0,7 V. **[Rechnung]** 0,7 V × (1 + 374/100) = 3,32 V. | [TI S. 6][t6] |
| C1 | 2,2 nF (`GRM155R71E222KA01D`) | Sanftanlauf am Pin SS/TR | Eine Stromquelle mit 2,5 µA lädt C1. Die Anlaufzeit folgt aus Gleichung 12. Warum genau 2,2 nF, steht nirgends. | [TI S. 15][t15] |
| R1 | `100k (DNP)` | Pull-up für PG (Power Good) an `3v3` | Nicht bestückt. Laut TI darf ein unbenutzter PG offen bleiben oder an GND. | [TI S. 9][t9] |
| JP2 | `MODE`, 3-Pad-Lötbrücke | wählt den Betriebsmodus | Pad 1 = `GND`, Pad 2 = MODE, Pad 3 = `EPS-PWR` **[Datei]**. Standard ist 1–2, also MODE an GND = PFM/PWM. Brücke 2–3 = MODE high = immer PWM. MODE darf laut TI nicht offen bleiben. | [TI S. 3][t3], [Z. 2497][s2497], [Commit ad262c12][c-ad26] |
| VSEL, FB2 | beide an `GND` | zweite Ausgangsspannung | VSEL high würde FB2 auf GND schalten. **[Deutung]** Hier liegen beide an GND, die Funktion wird nicht genutzt. | [TI S. 3][t3] |

## Mess-Block: U2 und Umgebung

| Teil | Wert, Teilenummer | Aufgabe | Warum genau so | Quelle |
|---|---|---|---|---|
| U2 | `MAX17261METD+` (TDFN-14) | Fuel Gauge: misst Spannung, Strom und Temperatur und berechnet den Ladezustand | 5,1 µA Betriebsstrom, Algorithmus ModelGauge m5 EZ, Messwiderstand 1–1000 mΩ. Startspannung 3 V. | [MAX S. 1][m1], [S. 7][m7] |
| Rs1, Rs2 | je `20m 0.5%` (`PE0603FRF070R02L`) | Messwiderstände zwischen `Vbat-` und `KILL-GND` | **[Rechnung]** Parallel ergeben sie 10 mΩ. Mit 10 mΩ misst der Chip in Schritten von 156,25 µA bis ±5,12 A. Zwei statt einem als Redundanz. | [MAX S. 23][m23], [S. 16][m16], [Issue #11][i11], [Z. 5088][s5088] |
| R23, R24 | `300k 0.1%` / `200k 0.1%` | Spannungsteiler `Vbat+` → `/CELLX` → `Vbat-` | An CELLX sollen 40 % der Zellspannung liegen. Die Formel R2/R1 = 5/2 × (N−1) + 3/2 ergibt für N = 1 Zelle 1,5, also 300k zu 200k. 0,1-%-Widerstände machen die Spannungsmessung genau. Messbereich von CELLX: 0,92–2 V. **[Rechnung]** 4,2 V × 0,4 = 1,68 V. | [MAX S. 30][m30], [S. 7][m7] |
| C21 | 100 nF | Abblockkondensator an BATT | Das Datenblatt verlangt 0,1 µF an BATT. | [MAX S. 12][m12] |
| C22 | 470 nF | Abblockkondensator am internen 1,8-V-Regler (REG) | Das Datenblatt verlangt 0,47 µF an REG. | [MAX S. 12][m12] |
| TH (Pin 1) | an `Tbat`, also J2 Pin 6 | Temperatur des Akkus | Der Thermistor gehört zwischen TH und GND. Über das Bit R100 wählt man 10 kΩ oder 100 kΩ. Die Firmware setzt R100 = 1, also 100 kΩ. | [MAX S. 12][m12], [S. 7][m7], [S. 17][m17], [Firmware Z. 217][fw-amsat], [Treiber Z. 65][d65] |
| Config `0xA210` | Firmware | schaltet die Thermistor-Messung ein | Der Treiber schreibt 0xA210 ins Config-Register. **[Rechnung]** Gesetzt sind die Bits TSel (Thermistor statt Chiptemperatur), TS, Ten (Temperaturkanal an) und ETHRM. Laut Datenblatt muss ETHRM 1 sein, wenn TSel 1 ist. | [Treiber Z. 79][d79], [MAX S. 17][m17], [S. 18][m18] |
| ALRT (Pin 12) | an `Vbat-` | Alarmausgang, nicht genutzt | Laut Datenblatt kommt ein unbenutzter ALRT an GND. Im Schaltplan steht dort `Not_used`. | [MAX S. 12][m12], [Z. 2518][s2518] |
| SW (Pin 3) | offen | könnte den Teiler R23/R24 abschalten | Ohne den optionalen FET fließen laut Datenblatt typisch 8 µA durch den Teiler. **[Rechnung]** 4,2 V / 500 kΩ = 8,4 µA. | [MAX S. 12][m12], [S. 30][m30] |

**Welcher Akku gemessen wird**

- Der Thermistor sitzt im Kontakt A(T) oder B(T) eines der zwei Akkus ([Cabling][cab-t]).
- Gemessen wird also nur ein Akku, am besten der kältere ([Cabling][cab-cold]).

## Stecker und Kontakte

### J1: Kill-Switches und oberes Solarpanel (Unterseite)

| Pin | Netz **[Datei]** | Notiz im Schaltplan | Bedeutung |
|---|---|---|---|
| 1 | `KILL-GND` | `Kill21` | Kill-Switch 2 |
| 2 | `GND` | `Kill22` | Kill-Switch 2 |
| 3 | `Vbat+` | `Kill11` | Kill-Switch 1 |
| 4 | `EPS-PWR` | `Kill12` | Kill-Switch 1 |
| 5 | `GND` | `TopPV-` | oberes Solarpanel, Minus **[Deutung]** |
| 6 | `Vbat+` | `TopPV+` | oberes Solarpanel, Plus **[Deutung]** |

Quellen: [Z. 2529][s2529], [Cabling, Pin 1][cab-j1]

### J2: Akkus (Unterseite)

| Pin | Netz **[Datei]** | Notiz im Schaltplan | Bedeutung |
|---|---|---|---|
| 1 | `Vbat+` | `Vbat1+` | Akku 1, Plus |
| 2 | `Vbat+` | `Vbat2+` | Akku 2, Plus |
| 3 | `Vbat-` | `Vbat1-` | Akku 1, Minus |
| 4 | `Vbat-` | `Vbat2-` | Akku 2, Minus |
| 5 | `Vbat-` | `Cbat1` | COMMON laut Kabel-Doku. **[Deutung]** Rückleitung des Thermistors |
| 6 | `Tbat` | `Tbat` | Thermistor, geht an TH von U2 |

Quellen: [Z. 2486][s2486], [Cabling, Pin 5][cab-j2p5]

### PQ1: PQ9-Bus (Oberseite, rechte Kante)

| Pin | Name im Symbol | Netz **[Datei]** |
|---|---|---|
| 1 | 1-Wire/TRX/SCL/TX/IO | `SCL` |
| 2 | D+/SDA/RX/IO | `SDA` |
| 3 | D-/SWCAN | nicht belegt |
| 4 | GND | `GND` |
| 5 | V1 | `3v3` |
| 6–8 | V2–V4 | nicht belegt |
| 9 | GND | `GND` |

Quellen: [Z. 1794][s1794], [Z. 1812][s1812], [Z. 1867][s1867]. Zum Bus: [PQ9ish][pq9ish]

### Weitere Teile

| Teil | Wert, Teilenummer | Aufgabe | Quelle |
|---|---|---|---|
| R21, R22 | 10k (`AC0603DR-0710KL`) | I²C-Pull-ups: `SDA` bzw. `SCL` an `3v3` **[Datei]** | Notiz im Schaltplan: Den Wert wählt man passend zum angeschlossenen Gerät ([Z. 2540][s2540]). **[Deutung]** Haben andere Boards am Bus auch Pull-ups, liegen sie parallel. |
| J1, J2 | Hirose `DF11-6DP-2DSA(01)` | Kabelstecker, beide auf der Unterseite **[Datei]** | Warum unten: siehe offene Fragen |
| PG1–PG4 | Mill-Max `829-22-002-20-001101` | Federkontakte (Pogo-Pins), je einer pro Kante. Pin 1 = `Vbat+`, Pin 2 = `GND` **[Datei]** | Im Wiki gibt es eine Prüfung, ob die Pogo-Pins auf die Pads der Seitenpanels treffen ([Wiki][w-bmps]). Die Solarpanels hängen an VBAT+ und GND ([Kill-Switch-Bild][killsw]). |

## Pads, Vias und Kupferflächen

Alles in diesem Abschnitt ist **[Datei]**, also selbst aus `bmps.kicad_pcb` ausgelesen. Ausnahmen haben eine Quelle.

### Pad-Arten

- **SMD-Pads** sind Kupfer nur auf einer Seite: alle Chips, Widerstände, Kondensatoren, L1 und JP2.
- **Durchkontaktierte Pads (THT)** haben ein Loch: J1, J2, PQ1, PG1–PG4 und die Befestigungslöcher. **[Deutung]** Stecker und Federkontakte müssen Kraft aushalten, durchgesteckte Pins halten besser.
- **Das eckige Pad ist Pin 1** bei J1, J2, PQ1 und PG1–PG4. Die anderen Pins sind rund oder oval.
- **PG1–PG4** haben zusätzlich zwei Löcher ohne Kupfer (Ø 1,45 mm). **[Deutung]** Darin sitzen die Haltestifte des Federkontakts.
- **Befestigungslöcher REF1–REF4** in den Ecken: 2,5 mm Bohrung, 5 mm Kupferring, an kein Netz angeschlossen.

### Lotpaste unter den Chips

- **U1:** Die großen Pads VIN, SW und GND haben keine eigene Paste. Stattdessen gibt es 9 einzelne Pastenfelder.
- **U2:** Das große Pad 15 (EP, `Vbat-`) hat Paste auf der ganzen Fläche **und** zusätzlich 4 einzelne Pastenfelder darauf. Unter U2 gibt es keine Vias.
- Laut Datenblatt kommt das EP direkt an den GND-Pin ([MAX S. 28][m28]).
- **[Deutung]** Paste in Felder zu teilen ist üblich, damit nicht zu viel Lot unter dem Chip landet. Bei U2 ergeben volle Paste und Felder zusammen aber wieder die ganze Fläche. Siehe [offene Fragen](#offene-fragen).

### JP2

- Der Footprint heißt `SolderJumper-3_P1.3mm_Open_…`: drei Pads, ab Werk **offen** und ohne Lotpaste.
- **[Deutung]** Beim Bestücken wird JP2 also nicht automatisch gebrückt. Pads 1–2 muss man von Hand verbinden. Sonst ist MODE offen, und das verbietet TI ([TI S. 3][t3]).

### Vias

Es gibt 84 Vias: 64 an `GND`, 14 an `Vbat-`, 2 an `Vbat+`, 2 an `/CELLX` und 2 an FB.

- **36 GND-Vias am Rand**, höchstens 2 mm von der Kante. Sie verbinden die Masseflächen oben und unten. Der Commit dazu heißt „Add stitching vias“ ([Tag v1.0][tag10]).
- **14 `Vbat-`-Vias in zwei Gruppen neben Rs1/Rs2:** 8 bei x ≈ 12,2–13,4 mm und 6 bei x ≈ 16,4–17,7 mm, jeweils y ≈ 18,4–21,8 mm.
  - Sie sind größer als die anderen: 0,8 mm statt 0,6 mm außen, die Bohrung ist mit 0,4 mm gleich.
  - **[Deutung]** Sie verbinden die `Vbat-`-Flächen oben und unten für den vollen Akkustrom.
- **3 kleine GND-Vias (0,5 mm)** direkt am GND-Pad von U1, bei x = 21,5 mm und y ≈ 28,9–30,0 mm. **[Deutung]** Sie sorgen für einen kurzen Masseweg und leiten Wärme zur Unterseite.
- **2 Vias im FB-Netz:** Die FB-Leitung wechselt die Lage. **[Deutung]** So bleibt sie weg vom Schaltknoten SW. TI verlangt, FB kurz und fern von SW zu führen ([TI S. 34][t34]).

### Kupferflächen

- **Oberseite:** `GND` (2 Flächen), `Vbat-` (4), SW-Knoten, `3v3`, `EPS-PWR`.
- **Unterseite:** `Vbat-`, `GND`.
- TI verlangt kurze, breite Wege für hohe Ströme und eine kleine Fläche am SW-Knoten ([TI S. 34][t34]).

### Kelvin-Leitungen zu Rs1/Rs2

- Laut Datenblatt gehen die CSN- und die GND-Leitung als Kelvin-Anschluss an den Messwiderstand. Sie sollen nicht mit anderen Strömen geteilt werden und keine Vias haben ([MAX S. 28][m28]).
- **Selbst prüfen:** In KiCad das Netz `KILL-GND` hervorheben. Dann schauen, ob die Leitung von U2 Pin 7 (CSN) getrennt bis an die Pads von Rs1/Rs2 läuft.

## Wo was ist

### Im Schaltplan

Raster am Blattrand: Zeilen A–D, Spalten 1–6 **[Datei]**.

| Feld | Teile |
|---|---|
| A2 | U1, C1, C3, JP2 |
| A3 | L1, R1, R2, R3 |
| A4 | C2 |
| A5 | PQ1, R21, R22 |
| B3 | R23, R24 |
| B4 | U2, C21, C22 |
| B5 | PG1, PG2, PG3 |
| C3 | Rs1, Rs2 |
| C5 | PG4, J1, J2 |

### Auf der Platine

So sind die Koordinaten zu lesen **[Datei]**:

- Die Platine ist 42 × 42 mm groß.
- Die Koordinaten sind in mm ab der oberen linken Ecke, mit Blick von oben wie in KiCad.
- Die Position ist der Bezugspunkt des Footprints: meist die Bauteilmitte, bei Steckerleisten Pin 1.

| Block | Teil (x; y) |
|---|---|
| Messung | U2 (15,7; 15,9) · R23 (16,0; 12,5) · R24 (13,0; 12,5) · C21 (11,7; 15,5) · C22 (19,5; 16,7) · Rs1 (15,7; 18,4) · Rs2 (15,7; 19,9) |
| I²C | R22 (21,1; 15,0) · R21 (22,7; 15,0) |
| Regler | U1 (20,8; 29,4) · L1 (21,5; 33,1) · C1 (17,8; 29,1) · C2 (24,3; 27,5) · C3 (17,7; 26,1) · R1 (22,1; 26,9) · R2 (24,8; 31,3) · R3 (24,8; 33,2) · JP2 (14,8; 28,9) |
| Stecker | PQ1 (40,0; 13,0) an der rechten Kante, Pin 1 oben · J2 (2,5; 14,0) und J1 (2,5; 29,0) an der linken Kante, **auf der Unterseite** |
| Federkontakte | PG1 (32,2; 6,6) oben · PG2 (35,4; 32,2) rechts · PG3 (9,8; 35,4) unten · PG4 (6,6; 9,8) links |
| Befestigung | REF1–REF4 in den Ecken, z. B. REF1 (39,0; 39,0) |

J1 und J2 sitzen auf der Unterseite. Dreht man das Board um, liegen sie also am rechten Rand.

## Board-Version erkennen

- **v1.0–v1.3** haben den Regler TPS62086 im VSON-7-Gehäuse.
- **Ab v1.4** sitzt dort der TPS621361 im RGX-Gehäuse mit 11 Pins ([Commit 4afbe20f vom 20.09.2022][c-4afb]).
- Der TPS621361 trägt den Aufdruck `621361` ([TI S. 3][t3]).
- Alle Versionen: [Tags][tags].

## Wie das Board getestet wird (laut Wiki)

**Vortest** ([Wiki][w-pre]):

1. RBF-Kabel an J1 stecken.
2. Netzteil anschließen: Minus an J1 Pin 5, Plus an Pin 6.
3. 4,2 V einstellen, Strombegrenzung 100 mA.
4. Prüfen: An V1 müssen 3,3 V anliegen.

**Volltest** ([Wiki][w-full]):

- **Aufbau:**
  - Akkupack an J2.
  - Ein Nucleo mit dem [max17261-tester][tester] am PQ9-Bus.
  - Eine elektronische Last an GND und V1.
- **Ablauf:** 500 mA für etwa 30 s ziehen.
- **Bestanden, wenn:**
  - Der Wirkungsgrad liegt über 93 %. Das ist die Lastleistung geteilt durch die Leistung, die der MAX17261 misst.
  - V1 ist etwa 3,29 V.
  - Das Board wird höchstens 40 °C warm.
- Auch der Tester setzt R100 = 1 ([main.c Z. 118][tester118]).

## Selbst am Board prüfen

- **JP2 gebrückt?** Pads 1 und 2 müssen verbunden sein.
- **Aufdruck auf U1:** `621361` heißt Version ab v1.4.
- **Thermistor:**
  - Akkupack abstecken.
  - Am Stecker den Widerstand zwischen Pin 6 (Tbat) und Pin 5 (COMMON) messen.
  - **[Deutung]** Etwa 100 kΩ bei Raumtemperatur passt zur Firmware-Einstellung.
- **Kelvin-Leitungen:** siehe Abschnitt „Kelvin-Leitungen zu Rs1/Rs2“.

## Offene Fragen

Diese Punkte stehen in keiner gefundenen Quelle:

1. Warum wurde 2022 vom TPS62086 auf den TPS621361 gewechselt? Der [Commit][c-4afb] nennt keinen Grund.
2. Warum ein Fuel Gauge für mehrere Zellen (MAX17261), obwohl nur eine Zelle in Reihe hängt (zwei Akkus parallel)?
3. Warum ist C1 genau 2,2 nF? Welche Anlaufzeit ist gewollt?
4. Warum sitzen J1 und J2 auf der Unterseite?
5. Welcher Thermistor steckt genau im NP-BX1, und hat er wirklich 100 kΩ?
6. Ist die volle Lotpaste auf dem EP von U2 (plus 4 Felder) Absicht?
7. Warum sind die `Vbat-`-Vias größer (0,8 mm)?
8. Wie ist das RBF-Kabel genau aufgebaut?

## Quellen

**Datenblätter**

- Texas Instruments TPS62136 / TPS621361: [PDF][ti]
- Analog Devices (Maxim) MAX17261: [PDF][max]

**Projekt**

- [Repo][repo], Commit [`3bcf2fef`][c-head]: [Schaltplan][sch], [Platine][pcb]
- [Issue #11][i11] · [Issue #30][i30]
- Commits [4afbe20f][c-4afb] · [cdf8217b][c-cdf8] · [1c4902a6][c-1c49] · [ad262c12][c-ad26]
- [Tags][tags]
- Wiki: [Test-procedures][w-bmps]
- QUBIK-Doku: [Battery Management Power System][killsw] · [Cabling][cab]

**Firmware**

- AMSAT-DL erminaz-comms-sw: [qubik.c Z. 217][fw-amsat]
- LSF qubik-comms-sw, Tag `erminaz`: [qubik.c Z. 259][fw-lsf]
- LSF max17261-driver: [max17261.c Z. 65][d65] · [Z. 79][d79]
- max17261-tester: [main.c Z. 118][tester118]

[repo]: https://gitlab.com/librespacefoundation/qubik/qubik-bmps
[license]: https://gitlab.com/librespacefoundation/qubik/qubik-bmps/-/blob/3bcf2fefdb70433342e38dc75c579986f695b963/LICENSE
[c-head]: https://gitlab.com/librespacefoundation/qubik/qubik-bmps/-/commit/3bcf2fefdb70433342e38dc75c579986f695b963
[sch]: https://gitlab.com/librespacefoundation/qubik/qubik-bmps/-/blob/3bcf2fefdb70433342e38dc75c579986f695b963/bmps.kicad_sch
[pcb]: https://gitlab.com/librespacefoundation/qubik/qubik-bmps/-/blob/3bcf2fefdb70433342e38dc75c579986f695b963/bmps.kicad_pcb
[s1794]: https://gitlab.com/librespacefoundation/qubik/qubik-bmps/-/blob/3bcf2fefdb70433342e38dc75c579986f695b963/bmps.kicad_sch#L1794
[s1812]: https://gitlab.com/librespacefoundation/qubik/qubik-bmps/-/blob/3bcf2fefdb70433342e38dc75c579986f695b963/bmps.kicad_sch#L1812
[s1867]: https://gitlab.com/librespacefoundation/qubik/qubik-bmps/-/blob/3bcf2fefdb70433342e38dc75c579986f695b963/bmps.kicad_sch#L1867
[s2486]: https://gitlab.com/librespacefoundation/qubik/qubik-bmps/-/blob/3bcf2fefdb70433342e38dc75c579986f695b963/bmps.kicad_sch#L2486
[s2497]: https://gitlab.com/librespacefoundation/qubik/qubik-bmps/-/blob/3bcf2fefdb70433342e38dc75c579986f695b963/bmps.kicad_sch#L2497
[s2507]: https://gitlab.com/librespacefoundation/qubik/qubik-bmps/-/blob/3bcf2fefdb70433342e38dc75c579986f695b963/bmps.kicad_sch#L2507
[s2518]: https://gitlab.com/librespacefoundation/qubik/qubik-bmps/-/blob/3bcf2fefdb70433342e38dc75c579986f695b963/bmps.kicad_sch#L2518
[s2529]: https://gitlab.com/librespacefoundation/qubik/qubik-bmps/-/blob/3bcf2fefdb70433342e38dc75c579986f695b963/bmps.kicad_sch#L2529
[s2540]: https://gitlab.com/librespacefoundation/qubik/qubik-bmps/-/blob/3bcf2fefdb70433342e38dc75c579986f695b963/bmps.kicad_sch#L2540
[s5088]: https://gitlab.com/librespacefoundation/qubik/qubik-bmps/-/blob/3bcf2fefdb70433342e38dc75c579986f695b963/bmps.kicad_sch#L5088
[ti]: https://www.ti.com/lit/ds/symlink/tps62136.pdf
[t1]: https://www.ti.com/lit/ds/symlink/tps62136.pdf#page=1
[t3]: https://www.ti.com/lit/ds/symlink/tps62136.pdf#page=3
[t5]: https://www.ti.com/lit/ds/symlink/tps62136.pdf#page=5
[t6]: https://www.ti.com/lit/ds/symlink/tps62136.pdf#page=6
[t9]: https://www.ti.com/lit/ds/symlink/tps62136.pdf#page=9
[t13]: https://www.ti.com/lit/ds/symlink/tps62136.pdf#page=13
[t14]: https://www.ti.com/lit/ds/symlink/tps62136.pdf#page=14
[t15]: https://www.ti.com/lit/ds/symlink/tps62136.pdf#page=15
[t34]: https://www.ti.com/lit/ds/symlink/tps62136.pdf#page=34
[max]: https://www.analog.com/media/en/technical-documentation/data-sheets/max17261.pdf
[m1]: https://www.analog.com/media/en/technical-documentation/data-sheets/max17261.pdf#page=1
[m7]: https://www.analog.com/media/en/technical-documentation/data-sheets/max17261.pdf#page=7
[m12]: https://www.analog.com/media/en/technical-documentation/data-sheets/max17261.pdf#page=12
[m16]: https://www.analog.com/media/en/technical-documentation/data-sheets/max17261.pdf#page=16
[m17]: https://www.analog.com/media/en/technical-documentation/data-sheets/max17261.pdf#page=17
[m18]: https://www.analog.com/media/en/technical-documentation/data-sheets/max17261.pdf#page=18
[m23]: https://www.analog.com/media/en/technical-documentation/data-sheets/max17261.pdf#page=23
[m28]: https://www.analog.com/media/en/technical-documentation/data-sheets/max17261.pdf#page=28
[m30]: https://www.analog.com/media/en/technical-documentation/data-sheets/max17261.pdf#page=30
[i11]: https://gitlab.com/librespacefoundation/qubik/qubik-bmps/-/issues/11#battery-power-management-system-bpms
[i30]: https://gitlab.com/librespacefoundation/qubik/qubik-bmps/-/issues/30
[c-4afb]: https://gitlab.com/librespacefoundation/qubik/qubik-bmps/-/commit/4afbe20f4c0b9113e13345a9cc555760739aeea8
[c-cdf8]: https://gitlab.com/librespacefoundation/qubik/qubik-bmps/-/commit/cdf8217b29e99313029ac50ef633dcb9c7546174
[c-1c49]: https://gitlab.com/librespacefoundation/qubik/qubik-bmps/-/commit/1c4902a6cc479ed6e1045adf2506dca7fdaf8cdc
[c-ad26]: https://gitlab.com/librespacefoundation/qubik/qubik-bmps/-/commit/ad262c120c1e3913a211855d4a141e1930239cef
[tag10]: https://gitlab.com/librespacefoundation/qubik/qubik-bmps/-/tags/v1.0
[tags]: https://gitlab.com/librespacefoundation/qubik/qubik-bmps/-/tags
[w-bmps]: https://gitlab.com/librespacefoundation/qubik/qubik-bmps/-/wikis/Test-procedures#bm-ps
[w-pre]: https://gitlab.com/librespacefoundation/qubik/qubik-bmps/-/wikis/Test-procedures#preliminary-test
[w-full]: https://gitlab.com/librespacefoundation/qubik/qubik-bmps/-/wikis/Test-procedures#full-test
[killsw]: https://librespacefoundation.gitlab.io/qubik/qubik-docs/battery-management-power-system.html#id1
[cab]: https://librespacefoundation.gitlab.io/qubik/qubik-docs/cabling.html
[cab-j1]: https://librespacefoundation.gitlab.io/qubik/qubik-docs/cabling.html#:~:text=Pin%201%3A%20KILL%2DGND
[cab-j2p5]: https://librespacefoundation.gitlab.io/qubik/qubik-docs/cabling.html#:~:text=Pin%205%3A%20COMMON
[cab-t]: https://librespacefoundation.gitlab.io/qubik/qubik-docs/cabling.html#:~:text=A%28T%29%20or%20B%28T%29
[cab-cold]: https://librespacefoundation.gitlab.io/qubik/qubik-docs/cabling.html#:~:text=It%20is%20preferable%20to%20measure%20the%20colder%20battery
[pq9ish]: https://gitlab.com/librespacefoundation/pq9ish
[fw-amsat]: https://gitlab.com/amsat-dl/erminaz/erminaz-comms-sw/-/blob/cbfb98480712f408fa77758f08e4cb9c332adf9f/Core/Src/qubik.c#L217
[fw-lsf]: https://gitlab.com/librespacefoundation/qubik/qubik-comms-sw/-/blob/erminaz/Core/Src/qubik.c#L259
[d65]: https://gitlab.com/librespacefoundation/qubik/max17261-driver/-/blob/4eadd18e0fd428a152835939b9639fb474435f8d/src/max17261.c#L65
[d79]: https://gitlab.com/librespacefoundation/qubik/max17261-driver/-/blob/4eadd18e0fd428a152835939b9639fb474435f8d/src/max17261.c#L79
[tester]: https://gitlab.com/drid/max17261-tester
[tester118]: https://gitlab.com/drid/max17261-tester/-/blob/02c0eb5a163bf203e0fdf0118d350181bb9384e8/Core/Src/main.c#L118
