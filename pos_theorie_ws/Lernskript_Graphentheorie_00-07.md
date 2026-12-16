# Lernskript Graphentheorie (POS Theorie, WS) – Kapitel 00 bis 07

Zusammenfassung der Foliensätze `00_GRAPHEN_Organisatorisches` bis `07_GRAPHEN_Matrizen`.
Inhalte, die auf den Folien mit (*) markiert sind (blaue Titelzeile), gehören **nicht** zum Kernstoff und sind hier entsprechend gekennzeichnet.

---

## Inhalt

0. [Organisatorisches](#0-organisatorisches)
1. [Einleitung und Grundlagen](#1-einleitung-und-grundlagen)
2. [Spezielle Graphen und Teilgraphen](#2-spezielle-graphen-und-teilgraphen)
3. [Planare Graphen](#3-planare-graphen)
4. [Kantenfolgen, Eulersche und Hamiltonsche Graphen](#4-kantenfolgen-eulersche-und-hamiltonsche-graphen)
5. [Eigenschaften: Distanz, Exzentrizität, Durchmesser, Radius, Zentrum](#5-eigenschaften-distanz-exzentrizität-durchmesser-radius-zentrum)
6. [Zusammenhang: Komponenten, Artikulationen, Blöcke, Brücken](#6-zusammenhang-komponenten-artikulationen-blöcke-brücken)
7. [Matrizen: Adjazenz-, Potenz-, Distanz- und Wegmatrix](#7-matrizen)
8. [Formelsammlung (Spickzettel)](#8-formelsammlung-spickzettel)
9. [Selbsttest](#9-selbsttest)

---

## 0. Organisatorisches

| Punkt | Inhalt |
|---|---|
| Leistungsüberprüfung | 2 SLÜs pro Semester, je 40 Punkte |
| Semesternote | (Punkte SLÜ 1 + Punkte SLÜ 2) / 2 |
| Notenschlüssel | [0, 20] Nicht Genügend · (20, 25] Genügend · (25, 30] Befriedigend · (30, 35] Gut · (35, 40] Sehr Gut |
| SLÜ-Modus | **Open Book**: alle schriftlichen Unterlagen erlaubt, **keine** elektronischen Hilfsmittel |
| Zusatzblätter | nur A4 mit sauberen Kanten (Scanner); Bleistift erlaubt, **keine rote Farbe** |
| Mitarbeit | entscheidet bei knappen Grenzfällen zwischen zwei Noten |
| Versäumte SLÜ | nur mit Nachweis (z. B. Krankmeldung) nachholbar, sofort per Mail melden |
| Negativ | Kolloquium möglich (Sammeltermine September, November, Jänner) |

- Nicht beide SLÜs müssen positiv sein (z. B. 40 + 1 = 41 → 20,5 Punkte → positiv).
- Für die POS-Modulnote müssen **beide** Teile (Programmieren und Theorie) positiv sein.
- Online-Tool zum Üben: `graphen.theoretische-informatik.at`
- Im Sommersemester folgt eine Programmieraufgabe zu den Inhalten des Wintersemesters.

> Tipp für die SLÜ: Da sie open book ist, lohnt sich dieses Skript plus die vollständig durchgerechneten Beispiele aus Kapitel 7 als Ausdruck.

---

## 1. Einleitung und Grundlagen

### 1.1 Geschichte und Anwendungen

- **1736, Leonhard Euler – Königsberger Brückenproblem:** Gibt es einen Rundweg, der jede der 7 Brücken über den Pregel genau einmal benutzt? Euler modellierte das Problem erstmals als Graph und zeigte: **nein**, weil alle Knoten ungeraden Grad haben (für einen Eulerschen Weg dürfen höchstens 2 Knoten ungeraden Grad haben).
- Anwendungen: Navigationssysteme (kürzeste Wege), Frequenzplanung im Mobilfunk (Graphfärbung: benachbarte Sender ≠ gleiche Farbe, minimale Farbanzahl gesucht), **Travelling Salesman Problem (TSP)**, Vehicle Routing Problem (meist Heuristiken), endliche Automaten, Compilerbau, Netzwerkdesign, Logistik, Bioinformatik, …

### 1.2 Mengenlehre (Wiederholung)

Eine **Menge** ist eine Zusammenfassung wohlunterschiedener Objekte: jedes Element kommt höchstens einmal vor, es gibt **keine Reihenfolge**. Leere Menge: `∅` bzw. `{}`.

Beispiel: `A = {1,2,3,4,5}`, `B = {4,5,6,7,8}`, `D = {6,7,8}`, `E = {7,8}`

| Begriff | Notation | Beispiel |
|---|---|---|
| Element von | `x ∈ A` | `3 ∈ A`, `7 ∈ E` |
| Schnittmenge | `A ∩ B` | `{4,5}` |
| Vereinigung | `A ∪ B` | `{1,…,8}` |
| Differenz | `A \ B` | `A\B = {1,2,3}`, `B\A = {6,7,8}` |
| echte Teilmenge | `⊂` | `E ⊂ (B\A)` |
| (unechte) Teilmenge | `⊆` | `D ⊆ (B\A)` (hier sogar gleich, daher **nicht** echt) |
| Kardinalität (Mächtigkeit) | `\|F\|` | `F = {2,4,6,8,11}` → `\|F\| = 5`; `\|{}\| = 0` |
| Potenzmenge (*) | `P(X)` oder `2^X` | `P({1,2,3})` hat `2³ = 8` Elemente |
| Kartesisches Produkt (*) | `A × B = {(a,b) \| a∈A, b∈B}` | `{a,b,c} × {1,2,3}` hat 9 Paare |
| Symmetrische Differenz (*) | `A Δ B = (A∪B) \ (A∩B)` | `{1,2,3,6,7,8}` |

Summenschreibweise: `Σ_{x∈A} x = 1+2+3+4+5 = 15`.

### 1.3 Grundbegriffe

**Ungerichteter Graph** `G = (V, E)`:
- `V` … endliche **Knotenmenge** (engl. *vertices*)
- `E` … endliche **Kantenmenge** (engl. *edges*); ungerichtete Kante zwischen i und j: `[i, j]` oder `{i, j}` (Reihenfolge egal)

**Gerichteter Graph:** nur gerichtete Kanten `(i, j)` von i nach j (auch *Bogen*, *Pfeil*, engl. *arc*).
**Gemischter Graph:** gerichtete und ungerichtete Kanten.

| Begriff | Definition |
|---|---|
| **adjazente Knoten** | i und j sind durch eine Kante `[i,j]` verbunden |
| **adjazente Kanten** | `[i,j]` und `[j,k]` haben einen gemeinsamen Knoten j |
| **Inzidenz** | ein Knoten ist inzident mit einer Kante, wenn er Endpunkt dieser Kante ist |
| **Knotengrad** `d(v)` | Anzahl der Kanten, die mit v verbunden sind |
| **Endpunkt** | Knoten mit `d(v) = 1` |
| **isolierter Knoten** | Knoten mit `d(v) = 0` |
| **Mehrfachkante (Multikante)** | mindestens zwei Kanten zwischen denselben zwei Knoten |
| **Schlinge** | Kante, die einen Knoten mit sich selbst verbindet, z. B. `[1,1]` |
| **schlichter (einfacher) Graph** | keine Schlingen, keine Mehrfachkanten |

> Sofern nichts anderes angegeben ist, betrachten wir immer **schlichte** Graphen.
> Ein Graph ist ausschließlich durch `V` und `E` bestimmt – **wie** er gezeichnet ist, spielt keine Rolle.

---

## 2. Spezielle Graphen und Teilgraphen

### 2.1 Reguläre Graphen und Handshaking-Lemma

**k-regulärer Graph:** alle Knoten haben denselben Grad k: `∀v ∈ V: d(v) = k`.

**Handshaking-Lemma:** Jede Kante trägt 2 zur Gradsumme bei:

```
Σ d(v) = 2 · |E|
v∈V
```

**Folgerung:** Jeder ungerichtete Graph hat eine **gerade Anzahl von Knoten mit ungeradem Grad**.

Typische Anwendung: *Gibt es einen 3-regulären Graphen mit 5 Knoten?* → Gradsumme `5 · 3 = 15` ⇒ `|E| = 7,5` ⇒ **unmöglich**.

**Konstruktive Erweiterung eines 4-regulären Graphen (um 1 Knoten):**
1. Zwei nicht adjazente Kanten `[a,b]` und `[c,d]` löschen.
2. Neuen Knoten x hinzufügen.
3. x mit a, b, c, d verbinden → alle Grade bleiben 4.

**Erweiterung eines 3-regulären Graphen (um 2 Knoten):**
1. Zwei nicht adjazente Kanten `[a,b]`, `[c,d]` löschen.
2. Zwei neue Knoten x, y einfügen und `[x,y]` verbinden.
3. x mit a und b verbinden, y mit c und d.

### 2.2 Vollständiger Graph `Kn`

`Kn` ist regulär vom Grad `n − 1`: jeder Knoten ist mit jedem anderen verbunden.

```
|E(Kn)| = n · (n − 1) / 2
```

Beispiel: `K5` hat 10 Kanten, `K8` hat 28 Kanten.

### 2.3 Komplementärgraph

Sei K die Menge aller 2-elementigen Teilmengen von V. Dann ist `G' = (V, K \ E)` der **komplementäre Graph**: G' hat genau dort eine Kante, wo G **keine** hat.
Merke: `|E(G)| + |E(G')| = n(n−1)/2`.

### 2.4 Bipartiter Graph

G ist **bipartit**, wenn sich V in zwei disjunkte Mengen `V1`, `V2` zerlegen lässt, sodass **jede Kante einen Knoten aus V1 und einen aus V2** verbindet (keine Kanten innerhalb einer Seite).
Vollständiger bipartiter Graph `Km,n`: jeder Knoten links mit jedem rechts verbunden, z. B. `K3,3` mit 9 Kanten.

### 2.5 Teilgraphen

| Begriff | Bedingung |
|---|---|
| **Teilgraph** `G' = (V', E')` von G | `V' ⊆ V`, `E' ⊆ E` (Endpunkte jeder Kante in E' liegen in V') |
| **Obergraph** | G ist Obergraph von G', wenn G' Teilgraph von G ist |
| **Unterteilungsgraph** | Kante `[u,v]` wird durch neuen Knoten w ersetzt: `[u,w]`, `[w,v]` |
| **spannender Teilgraph** | `V' = V`, `E' ⊆ E` → **alle Knoten**, beliebige Teilmenge der Kanten (evtl. keine) |
| **gesättigter (aufgespannter) Teilgraph** | `V' ⊆ V` und E' enthält **alle** Kanten aus E, deren beide Endpunkte in V' liegen |

> Merkhilfe: *spannend* = alle Knoten behalten; *gesättigt* = alle passenden Kanten behalten.

### 2.6 Übungsaufgaben aus Kapitel 2 (Hinweise)

- **2.1 / 2.2** Graph mit vorgegebenen Gradfolgen konstruieren: zuerst mit dem Handshaking-Lemma prüfen (Gradsumme gerade?), dann Knoten mit hohem Grad zuerst verbinden, Nicht-Adjazenz-Bedingungen beachten.
- **2.3** Spannender Teilgraph mit `|E'| = 6`: alle 8 Knoten, 6 beliebige Kanten. Gesättigter Teilgraph mit 5 Knoten: 5 Knoten wählen und **alle** Kanten zwischen ihnen übernehmen.
- **2.4 Springergraph:** Knoten = 64 Felder, Kante = möglicher Springerzug. Anzahl Kanten: **168** (Gradsumme 336 / 2).
- **2.5 Märkte:** Märkte = Knoten, Straßen = Kanten; Angaben schrittweise einbauen.

---

## 3. Planare Graphen

**Planar (plättbar):** G kann in der Ebene **ohne sich kreuzende Kanten** gezeichnet werden.

**Eulerscher Polyedersatz** (für zusammenhängende, planare Graphen):

```
|V| − |E| + |F| = 2        (F = Flächen, die äußere Fläche zählt mit!)
```

Beispiele: Dreieck: `3 − 3 + 2 = 2`; 4 Knoten, 5 Kanten: `4 − 5 + 3 = 2`.

**Satz von Kuratowski:** Ein Graph ist **genau dann planar**, wenn er keinen Teilgraphen enthält, der ein Unterteilungsgraph des **K5** oder des **K3,3** ist.

**Beweisidee (*), indirekt:**
- `K5`: `|V| = 5`, `|E| = 10` ⇒ `|F| = 7`. Jede Fläche hat ≥ 3 Randkanten, jede Kante begrenzt 2 Flächen ⇒ `|E| ≥ ⌈3·|F| / 2⌉ = 11`. Widerspruch zu 10.
- `K3,3`: `|V| = 6`, `|E| = 9` ⇒ `|F| = 5`. Bipartit ⇒ keine Dreiecke, jede Fläche hat ≥ 4 Randkanten ⇒ `|E| ≥ 4·5/2 = 10`. Widerspruch zu 9.

---

## 4. Kantenfolgen, Eulersche und Hamiltonsche Graphen

### 4.1 Begriffe – von allgemein zu speziell

| Begriff | Kanten wiederholen? | Knoten wiederholen? | Bemerkung |
|---|---|---|---|
| **Kantenfolge** | ja | ja | aufeinanderfolgende Kanten adjazent; offen (`v1 ≠ vn`) oder geschlossen (`v1 = vn`) |
| **Kantenzug** | **nein** (paarweise verschieden) | ja | offen oder geschlossen |
| **Weg / Pfad** `P(s,t)` | nein | **nein** | offener Kantenzug mit paarweise verschiedenen Knoten |
| **Zyklus** | nein | ja | geschlossener Kantenzug |
| **Kreis** | nein | nein (außer Start = Ende) | |

- **Weglänge** `|P(s,t)|` = Anzahl der Kanten.
- **Kürzester Weg:** Weg mit minimaler Länge (kann mehrere geben).
- Achtung: Die Begriffe sind in der Literatur nicht einheitlich – für die SLÜ gelten die Definitionen der Folien.

Beispiel: `[1,2],[2,4],[4,3],[3,4],[4,2]` ist eine Kantenfolge (Kanten wiederholt), aber kein Kantenzug. `[1,2],[2,3]` ist keine Kantenfolge, wenn die Kante `[2,3]` nicht existiert.

### 4.2 Eulersche Graphen

- **Eulersche Linie:** Kantenzug, der **jede Kante genau einmal** enthält (Knoten dürfen mehrfach vorkommen).
- **Euler-Zyklus:** geschlossene Eulersche Linie.
- **Eulerscher Graph:** besitzt einen Euler-Zyklus.

**Satz von Euler-Hierholzer** – für zusammenhängendes G sind äquivalent:
1. G ist Eulersch.
2. **Jeder Knoten hat geraden Grad.**
3. E ist die Vereinigung von paarweise (kanten-)disjunkten Zyklen.

**Offene Eulersche Linie** existiert genau dann, wenn **genau zwei** Knoten ungeraden Grad haben (diese sind Start und Ende).

**Algorithmus von Hierholzer:**
1. Suche einen Zyklus Z.
2. Ist Z ein Euler-Zyklus → fertig.
3. Wähle einen Knoten v ∈ Z, der (ohne die Kanten von Z) noch Grad > 0 hat, und suche dort einen neuen Zyklus Z'.
4. Füge Z' beim ersten Schnittpunkt vollständig in Z ein, danach den Rest von Z. Weiter mit Schritt 2.

Beispiel der Folien:
```
Z  = (1,2,4,5,3,1)            Z' = (4,6,8,7,3,4)
Z  = (1,2,4,6,8,7,3,4,5,3,1)  Z' = (5,8,9,7,5)
Z  = (1,2,4,6,8,7,3,4,5,8,9,7,5,3,1)   → Euler-Zyklus
```

### 4.3 Hamiltonsche Graphen

- **Hamiltonsche Linie:** Weg, der **jeden Knoten genau einmal** enthält.
- **Hamilton-Kreis:** Kreis, der jeden Knoten genau einmal enthält.
- **Hamiltonscher Graph:** enthält einen Hamilton-Kreis.
- Es gibt **keine einfache Charakterisierung** (im Gegensatz zu Euler). Das Problem ist **NP-vollständig**.

| | Euler | Hamilton |
|---|---|---|
| jedes Element genau einmal | **Kante** | **Knoten** |
| Kriterium | alle Grade gerade (leicht prüfbar) | kein einfaches Kriterium (schwer) |

### 4.4 Komplexität (*)

- **P:** in polynomieller Zeit `O(n^k)` lösbar (effizient).
- **NP / NP-vollständig:** schwierigste Probleme in NP, bekannte Algorithmen exponentiell (`O(k^n)`); alle NP-vollständigen Probleme lassen sich aufeinander abbilden.
- `P ≠ NP` ist unbewiesen (größtes offenes Problem der theoretischen Informatik).

### 4.5 Gewichtete Graphen, TSP, Chinese Postman

- **Kantengewichteter Graph:** Gewichtsfunktion `w: E → ℝ`.
- **TSP (*):** im vollständigen gewichteten Graphen den kürzesten Hamilton-Kreis finden. `Kn` hat `(n−1)!` Hamilton-Kreise. Das Optimierungsproblem ist NP-schwierig.
- **Chinese Postman Problem** (Mei Ko Kwan): kürzeste geschlossene Kantenfolge, die **jede Kante mindestens einmal** enthält (Müllabfuhr, Schneeräumung, Post). Lösung siehe Kapitel 5.

### 4.6 Übungsaufgaben aus Kapitel 4 (Hinweise)

- **4.1 Bauer, Wolf, Ziege, Kohl:** Knoten = Zustände (wer ist auf welchem Ufer, inkl. Bauer), nur **erlaubte** Zustände (nichts wird gefressen; 10 von 16). Kante = eine Bootsfahrt. Gesucht: kürzester Weg vom Start- zum Zielzustand (7 Überfahrten).
- **4.2 Höhle:** Knoten = Zustand (wer ist draußen, wo ist die Lampe), Kante = eine Überquerung, Gewicht = Zeit der langsameren Person. Kürzester Weg im gewichteten Graphen; optimal sind **17 ZE** (A+B hin, A zurück, C+D hin, B zurück, A+B hin: 2+1+10+2+2).
- **4.3:** Grade prüfen; bei ungeraden Knoten eine Kante zwischen zwei ungeraden Knoten hinzufügen/entfernen, dann Hierholzer.
- **4.4:** Hamilton-Kreis durch Probieren; Knoten mit Grad 2 erzwingen beide ihrer Kanten.

---

## 5. Eigenschaften: Distanz, Exzentrizität, Durchmesser, Radius, Zentrum

### 5.1 Distanz

- **Ungewichtet:** `d(u,v) = min |P(u,v)|` (Länge des kürzesten Weges).
- **Gewichtet:** `d(u,v) = min Σ w(e)` über die Kanten des Weges.
- Kein Weg vorhanden: `d(u,v) = ∞`.
- `d(u,v) = 0 ⇔ u = v`; im ungerichteten Graphen `d(u,v) = d(v,u)`.

### 5.2 Exzentrizität

`ex(v)` = Distanz von v zum **am weitesten entfernten** Knoten:

```
ex(v) = max d(v, u)
        u∈V
```

In nicht zusammenhängenden Graphen gilt `ex(v) = ∞` für alle Knoten.

### 5.3 Durchmesser, Radius, Zentrum

| Größe | Definition | nicht zusammenhängend |
|---|---|---|
| **Durchmesser** `dm(G)` | **Maximum** aller Exzentrizitäten | `∞` |
| **Radius** `rad(G)` | **Minimum** aller Exzentrizitäten | `∞` |
| **Zentrum** `Z(G)` | `{v ∈ V : ex(v) = rad(G)}` | – |

**Ungleichung** (ungerichtet, zusammenhängend):

```
rad(G) ≤ dm(G) ≤ 2 · rad(G)
```

Beispiele der Folien: `dm(G1) = 3, rad(G1) = 2, Z(G1) = {1,4}`; bei G2 haben alle Knoten Exzentrizität 3 ⇒ `Z(G2) = V`.
Anwendung: Standort einer Feuerwache = Knoten im Zentrum (der am weitesten entfernte Ort ist möglichst nah).

**Vorgehen bei Aufgaben wie 5.11:**
1. Von jedem Knoten aus Distanzen bestimmen (z. B. per Breitensuche „Ring für Ring“ oder mit der Distanzmatrix aus Kapitel 7).
2. `ex(v)` = größter Wert der Zeile.
3. `dm` = Maximum, `rad` = Minimum, `Z` = alle Knoten mit `ex(v) = rad`.

### 5.4 Chinese Postman – Lösungsverfahren

**Matching (Paarung):** Kantenmenge `M ⊆ E`, sodass kein Knoten zu mehr als einer Kante aus M inzident ist. **Vollständig**, wenn alle Knoten gepaart sind. Gewicht `w(M) = Σ w(e)`.

Algorithmus:
1. Alle Knoten mit **ungeradem Grad** wählen.
2. Aus diesen einen **vollständigen Graphen** bilden; Kantengewicht = **Distanz** im Originalgraphen.
3. **Kostenminimales Matching** bilden.
4. Kanten entlang der kürzesten Wege der gepaarten Knoten im Originalgraphen **verdoppeln**.
5. Der Graph ist nun Eulersch → Euler-Zyklus = optimale Tour.

---

## 6. Zusammenhang: Komponenten, Artikulationen, Blöcke, Brücken

| Begriff | Definition |
|---|---|
| **zusammenhängend** | für alle `u, v ∈ V` existiert ein Weg: `u ⇝ v` |
| **Zusammenhangskomponente** `K(v)` | maximale Knotenmenge, die mit v durch Wege verbunden ist: `K(v) = {u ∈ V \| v ⇝ u}` |
| **Komponente** | der von einer Zusammenhangskomponente aufgespannte **gesättigte** Teilgraph (Knoten **und** Kanten) |
| `c(G)` | Anzahl der Komponenten |
| **Artikulation** | Knoten v mit `c(G − {v}) > c(G)` |
| **Brücke** | Kante e mit `c(G − {e}) > c(G)` |
| **Block** | maximaler zusammenhängender Teilgraph **ohne Artikulation** |

Schreibweise einer Komponente (Beispiel G3 der Folien):
```
K2 = ({6, 8}, {[6, 8]})      K3 = ({7}, ∅)      c(G3) = 3
```

**Wichtige Eigenschaften:**
- Artikulationen haben **nie** Grad 0 oder 1; sie sind Schnittstellen zwischen ≥ 2 Blöcken.
- Jede Kante und jeder Kreis liegt in **genau einem** Block.
- Zwei Blöcke haben **höchstens einen** gemeinsamen Knoten – und der ist eine Artikulation.
- Kleinster Block: ein isolierter Knoten.
- Ein zusammenhängender Graph ohne Artikulation ist selbst ein Block.
- **Eine Brücke ist selbst ein Block** (2 Knoten, 1 Kante).
- Artikulationen und Brücken sind „Schwachstellen“ im Netz.

**Vorgehen bei Aufgaben (6.01, 6.02, 6.11):**
1. **Komponenten:** zusammenhängende Teile einkreisen.
2. **Brücken:** jede Kante, die auf **keinem Kreis** liegt.
3. **Artikulationen:** Knoten, dessen Entfernen einen Teil abtrennt (typisch: Endknoten einer Brücke mit Grad ≥ 2, Knoten zwischen zwei Kreisen).
4. **Blöcke:** an den Artikulationen „aufschneiden“; jede Brücke, jeder kreisverbundene Teil und jeder isolierte Knoten ist ein Block. Als Knotenmengen anschreiben.

---

## 7. Matrizen

### 7.1 Matrixmultiplikation

Ist A eine `n × m`-Matrix und B eine `m × p`-Matrix, so ist `C = A · B` eine `n × p`-Matrix mit

```
c_ij = Σ_{k=1}^{m} a_ik · b_kj
```

**„Zeile mal Spalte“:** Eintrag `c_ij` = Zeile i von A elementweise mal Spalte j von B, dann aufsummieren.
Voraussetzung: **Spaltenanzahl von A = Zeilenanzahl von B**.

Beispiel der Folien (C = A²):
```
    | 0 1 1 1 0 |       | 3 1 1 1 2 |
    | 1 0 0 1 1 |       | 1 3 2 1 0 |
A = | 1 0 0 0 1 |  A² = | 0 2 1 1 0 |
    | 1 1 1 0 0 |       | 2 1 1 2 2 |
    | 0 1 0 0 0 |       | 1 0 0 1 1 |

c_23 = 1·1 + 0·0 + 0·0 + 1·1 + 1·0 = 2
```

> Praxistipp: B rechts oben neben C anschreiben, A links daneben – dann liegen Zeile i und Spalte j direkt beim Eintrag `c_ij`.

### 7.2 Adjazenzmatrix

Knoten werden von 1 bis n nummeriert; Zeile = **von** Knoten, Spalte = **zu** Knoten.

```
         ⎧ 1, wenn [i, j] ∈ E
a_ij =   ⎨
         ⎩ 0, sonst
```

Beispiel: `G = ({1,2,3}, {[1,2],[1,3],[2,3]})`
```
       1 2 3
   1 | 0 1 1 |
   2 | 1 0 1 |
   3 | 1 1 0 |
```

**Eigenschaften:**
- Immer **quadratisch** (`n × n`).
- Ungerichtet ⇒ **symmetrisch** (`a_ij = a_ji`); daher reicht die obere Dreiecksmatrix.
- Einträge in der **Hauptdiagonale = Schlingen** (bei schlichten Graphen alles 0).
- **Zeilen- bzw. Spaltensumme = Knotengrad.** Eine Schlinge (1 in der Diagonale) zählt doppelt; oft wird für Schlingen direkt 2 eingetragen.
- Gerichtete Graphen: nicht symmetrisch.

### 7.3 Potenzmatrix

`A^k = A · A · … · A` (k-mal). Immer möglich, da Adjazenzmatrizen quadratisch sind. Berechnung schrittweise: `A^k = A^(k−1) · A`.

> **Kernaussage:** Der Eintrag `a_ij^(k)` von `A^k(G)` ist die **Anzahl der Kantenfolgen der Länge k** von Knoten i nach Knoten j.

Warum? Bei `A^(k−1) · A` wird jede Kantenfolge der Länge k−1 von i zu einem Zwischenknoten m mit einer Kante von m nach j kombiniert – über alle möglichen vorletzten Knoten m summiert.

**Nützliche Beobachtungen:**
- `A^k` ist im ungerichteten Fall ebenfalls **symmetrisch**.
- **Diagonale von `A²` = Knotengrade** (Kantenfolge i → Nachbar → i).
- Distanz-Idee: Haben i und j die Distanz k, dann ist `a_ij` in `A^1 … A^(k−1)` gleich 0 und in `A^k` **erstmals ≠ 0**.

**Folienbeispiel** (Kanten `[1,2],[1,3],[1,4],[2,4],[3,4],[2,5]`):
```
    | 0 1 1 1 0 |        | 3 1 1 2 1 |        | 4 6 5 5 1 |
    | 1 0 0 1 1 |        | 1 3 2 1 0 |        | 6 2 2 6 3 |
A = | 1 0 0 1 0 |   A² = | 1 2 2 1 0 |   A³ = | 5 2 2 5 2 |
    | 1 1 1 0 0 |        | 2 1 1 3 1 |        | 5 6 5 4 1 |
    | 0 1 0 0 0 |        | 1 0 0 1 1 |        | 1 3 2 1 0 |
```
- `a_45 = 0`, aber `a²_45 = 1` (Kantenfolge 4 → 2 → 5).
- `a²_35 = 0` (keine Kantenfolge der Länge 2 von 3 nach 5).
- `a³_35 = a²_31·a_15 + a²_32·a_25 + a²_33·a_35 + a²_34·a_45 + a²_35·a_55 = 0 + 2·1 + 0 + 0 + 0 = 2`.

### 7.4 Distanzmatrix

`D(G)` mit `d_ij` = Distanz zwischen i und j.

**Algorithmus:**
1. **Initialisierung `D^(1)`:** Einsen aus A übernehmen, Nullen außerhalb der Diagonale → `∞`, Hauptdiagonale → `0`.
2. `k = 2`
3. Für alle Einträge mit `a_ij^(k) ≠ 0` **und** `d_ij = ∞`: setze `d_ij = k`.
4. `k = k + 1`
5. Zurück zu 3, **außer** wenn
   - kein `∞` mehr außerhalb der Diagonale steht, **oder**
   - `k = n`, **oder**
   - `D^(k−2) = D^(k−1)` (keine Änderung mehr → restliche `∞` bleiben, Graph nicht zusammenhängend).

> Merke: Ein bereits gesetzter Wert wird **nie** überschrieben – nur `∞`-Felder werden gefüllt. Die Größe des Eintrags in `A^k` ist egal, nur `≠ 0` zählt.

**Folienbeispiel (Fortsetzung):**
```
          | 0 1 1 1 ∞ |           | 0 1 1 1 2 |           | 0 1 1 1 2 |
          | 1 0 ∞ 1 1 |           | 1 0 2 1 1 |           | 1 0 2 1 1 |
D^(1) =   | 1 ∞ 0 1 ∞ |   D^(2) = | 1 2 0 1 ∞ |   D^(3) = | 1 2 0 1 3 |
          | 1 1 1 0 ∞ |           | 1 1 1 0 2 |           | 1 1 1 0 2 |
          | ∞ 1 ∞ ∞ 0 |           | 2 1 ∞ 2 0 |           | 2 1 3 2 0 |
```

**Anwendungen der Distanzmatrix:**
- `ex(i)` = **Zeilenmaximum** von Zeile i
- `dm(G)` = Maximum aller Exzentrizitäten
- `rad(G)` = Minimum aller Exzentrizitäten
- `Z(G)` = Knoten mit `ex = rad`

Im Beispiel: `ex = (2, 2, 3, 2, 3)` ⇒ `dm = 3`, `rad = 2`, `Z = {1, 2, 4}`.

### 7.5 Wegmatrix (Erreichbarkeitsmatrix)

```
         ⎧ 1, wenn i ⇝ j (j von i aus erreichbar)
w_ij =   ⎨
         ⎩ 0, sonst
```

**Algorithmus:**
1. **Initialisierung:** `W^(1) = A + 𝟙` (Einheitsmatrix: Diagonale auf 1 setzen).
2. `k = 2`
3. Für alle Einträge mit `a_ij^(k) ≠ 0`: setze `w_ij = 1`.
4. `k = k + 1`
5. Zurück zu 3, **außer** wenn alle `w_ij ≠ 0`, oder `k = n`, oder `W^(k−2) = W^(k−1)`.

**Folienbeispiel** (Kanten `[1,3],[1,4],[2,5]`):
```
          | 1 0 1 1 0 |        | 2 0 0 0 0 |        | 1 0 1 1 0 |
          | 0 1 0 0 1 |        | 0 1 0 0 0 |        | 0 1 0 0 1 |
W^(1) =   | 1 0 1 0 0 |   A² = | 0 0 1 1 0 |   W  = | 1 0 1 1 0 |
          | 1 0 0 1 0 |        | 0 0 1 1 0 |        | 1 0 1 1 0 |
          | 0 1 0 0 1 |        | 0 0 0 0 1 |        | 0 1 0 0 1 |
```
Komponenten: `K1 = ({1,3,4}, {[1,3],[1,4]})`, `K2 = ({2,5}, {[2,5]})`.

**Anwendungen der Wegmatrix:**
- **Anzahl unterschiedlicher Zeilen = Anzahl der Komponenten** `c(G)`; gleiche Zeilen = gleiche Komponente.
- **Artikulationen:** Knoten entfernen, W neu berechnen – steigt die Komponentenanzahl, ist er eine Artikulation.
- **Brücken:** Kante entfernen, W neu berechnen – steigt die Komponentenanzahl, ist sie eine Brücke.
- Zusammenhängend ⇔ W besteht nur aus Einsen.

### 7.6 Übungsaufgaben aus Kapitel 7 – vollständig gelöst

#### Beispiel 7.1.1 – Graph G1

Kanten: `[A,B], [A,C], [A,D], [B,D], [B,E], [C,E]`

```
       A B C D E              A B C D E
   A | 0 1 1 1 0 |        A | 3 1 0 1 2 |
   B | 1 0 0 1 1 |        B | 1 3 2 1 0 |
A =C | 1 0 0 0 1 |   A² = C | 0 2 2 1 0 |
   D | 1 1 0 0 0 |        D | 1 1 1 2 1 |
   E | 0 1 1 0 0 |        E | 2 0 0 1 2 |
```

**1) Distanzmatrix**
```
          A B C D E                 A B C D E
      A | 0 1 1 1 ∞ |           A | 0 1 1 1 2 |
      B | 1 0 ∞ 1 1 |           B | 1 0 2 1 1 |
D^(1)=C | 1 ∞ 0 ∞ 1 |   D^(2) = C | 1 2 0 2 1 |
      D | 1 1 ∞ 0 ∞ |           D | 1 1 2 0 2 |
      E | ∞ 1 1 ∞ 0 |           E | 2 1 1 2 0 |
```
Nach k = 2 ist kein `∞` mehr vorhanden → **fertig**, `D(G1) = D^(2)`.
Zusatz: alle `ex(v) = 2` ⇒ `dm = rad = 2`, `Z(G1) = {A,B,C,D,E}`.

**2) Wegmatrix**
`W^(1) = A + 𝟙`; mit `A²` werden alle restlichen Nullen zu 1 (jede 0 in A außerhalb der Diagonale ist in A² ≠ 0):
```
      | 1 1 1 1 1 |
      | 1 1 1 1 1 |
W  =  | 1 1 1 1 1 |     ⇒ G1 ist zusammenhängend, c(G1) = 1
      | 1 1 1 1 1 |
      | 1 1 1 1 1 |
```

#### Beispiel 7.1.3 – Graph G2

Kanten: `[A,B], [A,C], [B,C], [C,D], [C,E], [D,E], [E,F], [E,G], [F,G]`

```
       A B C D E F G                A B C D E F G
   A | 0 1 1 0 0 0 0 |          A | 2 1 1 1 1 0 0 |
   B | 1 0 1 0 0 0 0 |          B | 1 2 1 1 1 0 0 |
   C | 1 1 0 1 1 0 0 |          C | 1 1 4 1 1 1 1 |
A =D | 0 0 1 0 1 0 0 |     A² = D | 1 1 1 2 1 1 1 |
   E | 0 0 1 1 0 1 1 |          E | 1 1 1 1 4 1 1 |
   F | 0 0 0 0 1 0 1 |          F | 0 0 1 1 1 2 1 |
   G | 0 0 0 0 1 1 0 |          G | 0 0 1 1 1 1 2 |

       A B C D E F G
   A | 2 3 5 2 2 1 1 |
   B | 3 2 5 2 2 1 1 |
   C | 5 5 4 5 7 2 2 |
A³=D | 2 2 5 2 5 2 2 |
   E | 2 2 7 5 4 5 5 |
   F | 1 1 2 2 5 2 3 |
   G | 1 1 2 2 5 3 2 |
```

```
          A B C D E F G                 A B C D E F G                 A B C D E F G
      A | 0 1 1 ∞ ∞ ∞ ∞ |           A | 0 1 1 2 2 ∞ ∞ |           A | 0 1 1 2 2 3 3 |
      B | 1 0 1 ∞ ∞ ∞ ∞ |           B | 1 0 1 2 2 ∞ ∞ |           B | 1 0 1 2 2 3 3 |
      C | 1 1 0 1 1 ∞ ∞ |           C | 1 1 0 1 1 2 2 |           C | 1 1 0 1 1 2 2 |
D^(1)=D | ∞ ∞ 1 0 1 ∞ ∞ |   D^(2) = D | 2 2 1 0 1 2 2 |   D^(3) = D | 2 2 1 0 1 2 2 |
      E | ∞ ∞ 1 1 0 1 1 |           E | 2 2 1 1 0 1 1 |           E | 2 2 1 1 0 1 1 |
      F | ∞ ∞ ∞ ∞ 1 0 1 |           F | ∞ ∞ 2 2 1 0 1 |           F | 3 3 2 2 1 0 1 |
      G | ∞ ∞ ∞ ∞ 1 1 0 |           G | ∞ ∞ 2 2 1 1 0 |           G | 3 3 2 2 1 1 0 |
```
Nach k = 3 kein `∞` mehr → `D(G2) = D^(3)`.
Zusatz: `ex = (A 3, B 3, C 2, D 2, E 2, F 3, G 3)` ⇒ `dm = 3`, `rad = 2`, `Z(G2) = {C, D, E}`.

#### Beispiel 7.2.1 – Graph G3: Kantenfolgen der Länge 5 von D nach B

Kanten: `[A,B], [A,D], [A,F], [B,C], [B,D], [B,F], [C,D], [C,E], [D,E], [D,G], [E,G], [F,G]`

**Idee „möglichst wenige Schritte“:** Nicht `A⁵` komplett berechnen, sondern nur den benötigten Eintrag:

```
a⁵_DB = Σ_m a³_Dm · a²_mB      (A⁵ = A³ · A²)
```
Man braucht also nur **Zeile D von A³** und **Spalte B von A²**.

```
       A B C D E F G
   A | 0 1 0 1 0 1 0 |
   B | 1 0 1 1 0 1 0 |
   C | 0 1 0 1 1 0 0 |
A =D | 1 1 1 0 1 0 1 |
   E | 0 0 1 1 0 0 1 |
   F | 1 1 0 0 0 0 1 |
   G | 0 0 0 1 1 1 0 |
```

Schritt 1 – Zeile D von A² (= Zeile D von A mal A):
```
A²[D,·] = (1, 2, 2, 5, 2, 3, 1)        (Diagonale 5 = d(D) ✓)
```
Schritt 2 – Spalte B von A² (wegen Symmetrie = Zeile B von A²):
```
A²[·,B] = (2, 4, 1, 2, 2, 1, 2)ᵀ        (a²_BB = 4 = d(B) ✓)
```
Schritt 3 – Zeile D von A³ = `A²[D,·] · A`:
```
A³[D,·] = (10, 11, 9, 8, 8, 4, 10)
```
Schritt 4 – Skalarprodukt:
```
a⁵_DB = 10·2 + 11·4 + 9·1 + 8·2 + 8·2 + 4·1 + 10·2
      = 20 + 44 + 9 + 16 + 16 + 4 + 20
      = 129
```
**Ergebnis: Es gibt 129 Kantenfolgen der Länge 5 von D nach B.**

(Alternative mit gleicher Arbeit: `a⁵_DB = A²[D,·] · A · A²[·,B]`.)

---

## 8. Formelsammlung (Spickzettel)

| Thema | Formel / Regel |
|---|---|
| Handshaking-Lemma | `Σ d(v) = 2·\|E\|` → Anzahl ungerader Knoten ist gerade |
| Kanten von `Kn` | `n(n−1)/2` |
| Hamilton-Kreise in `Kn` | `(n−1)!` (*) |
| Euler (Polyeder) | `\|V\| − \|E\| + \|F\| = 2` (zusammenhängend, planar, äußere Fläche zählt) |
| Kuratowski | planar ⇔ kein Unterteilungsgraph von `K5` oder `K3,3` |
| Euler-Zyklus | zusammenhängend und **alle Grade gerade** |
| offene Euler-Linie | genau **zwei** Knoten mit ungeradem Grad |
| Exzentrizität | `ex(v) = max_u d(v,u)` = Zeilenmaximum der Distanzmatrix |
| Durchmesser / Radius | `dm = max ex(v)`, `rad = min ex(v)` |
| Zentrum | `Z(G) = {v : ex(v) = rad(G)}` |
| Ungleichung | `rad ≤ dm ≤ 2·rad` |
| Artikulation / Brücke | `c(G − v) > c(G)` bzw. `c(G − e) > c(G)` |
| Matrixprodukt | `c_ij = Σ_k a_ik · b_kj` |
| Adjazenzmatrix | Zeilensumme = Grad; ungerichtet ⇒ symmetrisch; Diagonale = Schlingen |
| Potenzmatrix | `a_ij^(k)` = Anzahl Kantenfolgen der Länge k von i nach j; Diagonale von `A²` = Grade |
| Distanzmatrix | Start: 1 aus A, sonst ∞, Diagonale 0; erstes `a^(k)_ij ≠ 0` ⇒ `d_ij = k` |
| Wegmatrix | Start: `A + 𝟙`; jedes `a^(k)_ij ≠ 0` ⇒ `w_ij = 1`; #verschiedene Zeilen = `c(G)` |
| Abbruch (D, W) | alles gefüllt, `k = n` oder keine Änderung mehr |

---

## 9. Selbsttest

1. Warum kann es keinen Graphen mit Gradfolge (3, 3, 2, 1) geben?
2. Wie viele Kanten hat der `K10`?
3. Was ist der Unterschied zwischen einem spannenden und einem gesättigten Teilgraphen?
4. Ein zusammenhängender planarer Graph hat 8 Knoten und 12 Kanten. Wie viele Flächen hat er?
5. Kantenfolge, Kantenzug, Weg: Was darf sich jeweils wiederholen?
6. Ein zusammenhängender Graph hat Grade (2, 4, 3, 3, 2). Hat er einen Euler-Zyklus? Eine offene Euler-Linie?
7. Wie liest man `ex(v)`, `dm(G)` und `rad(G)` aus der Distanzmatrix ab?
8. In `A³` steht an Position (2, 5) der Wert 4. Was bedeutet das?
9. Warum wird in der Distanzmatrix ein bereits gesetzter Wert in späteren Schritten nicht mehr überschrieben?
10. Die Wegmatrix eines Graphen hat drei verschiedene Zeilentypen. Was folgt daraus?

<details>
<summary>Lösungen</summary>

1. Gradsumme 9 ist ungerade → widerspricht dem Handshaking-Lemma.
2. `10 · 9 / 2 = 45`.
3. Spannend: alle Knoten, beliebige Kanten. Gesättigt: beliebige Knotenauswahl, aber alle Kanten zwischen diesen Knoten.
4. `|F| = 2 − |V| + |E| = 2 − 8 + 12 = 6`.
5. Kantenfolge: Kanten und Knoten; Kantenzug: nur Knoten; Weg: nichts.
6. Zwei ungerade Knoten (3, 3) ⇒ kein Euler-Zyklus, aber eine offene Euler-Linie (Start und Ende bei den Knoten mit Grad 3).
7. `ex(v)` = Maximum der Zeile v; `dm` = größtes, `rad` = kleinstes Zeilenmaximum.
8. Es gibt 4 Kantenfolgen der Länge 3 von Knoten 2 nach Knoten 5.
9. Der erste Schritt k, in dem `a_ij^(k) ≠ 0` wird, liefert die **kürzeste** Länge; spätere Kantenfolgen sind länger.
10. Der Graph hat drei Komponenten.

</details>
