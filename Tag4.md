# Notenliste – Zeugnisnoten berechnen (Modul 162)
  
## Aufgabe
 
Die Notenliste sollte mit Excel-Formeln ergänzt werden:
 
- Notendurchschnitt pro Lernende/r
- Zeugnisnote pro Lernende/r, gerundet auf 0.5
- höchste und tiefste Zeugnisnote
- durchschnittliche Zeugnisnote, gerundet auf 1/10
- Bestanden / Nicht bestanden als Boolean (bestanden ab Zeugnisnote 4.0)
- Diagramm der Zeugnisnoten von 1.0 bis 6.0 (Glockenkurve)
## Was ich gemacht habe
 
### 1. Berechnungen pro Lernende/r
 
| Spalte | Inhalt | Formel (Beispiel Zeile 5) |
|---|---|---|
| F | Notendurchschnitt | `=AVERAGE(B5:E5)` |
| G | Zeugnisnote (auf 0.5 gerundet) | `=ROUND(F5*2,0)/2` |
| H | Bestanden | `=G5>=4` |
 
Die Rundung auf 0.5 funktioniert so: Der Durchschnitt wird mal 2 genommen, auf eine ganze Zahl gerundet und wieder durch 2 geteilt. Aus 4.525 wird so 4.5, aus 4.8 wird 5.0.
 
`Bestanden` ist ein Vergleich und gibt deshalb direkt `WAHR` oder `FALSCH` (Boolean) zurück, ohne `WENN`-Funktion.
 
### 2. Kennzahlen
 
| Kennzahl | Formel |
|---|---|
| Höchste Zeugnisnote | `=MAX(G5:G24)` |
| Tiefste Zeugnisnote | `=MIN(G5:G24)` |
| Durchschnittliche Zeugnisnote (auf 1/10) | `=ROUND(AVERAGE(G5:G24),1)` |
| Standardabweichung | `=STDEV(G5:G24)` |
 
Die Standardabweichung brauche ich nur für die Glockenkurve.
 
### 3. Diagramm
 
1. Hilfstabelle mit den Zeugnisnoten 1.0 bis 6.0 in 0.5-Schritten erstellt.
2. Mit `=COUNTIF($G$5:$G$24; J12)` gezählt, wie oft jede Note vorkommt.
3. Säulendiagramm erstellt: X-Achse = Zeugnisnote, Y-Achse = Anzahl Lernende.
4. Glockenkurve mit `NORMDIST(Note; Mittelwert; Standardabweichung; FALSCH)` berechnet. Der Wert wird mit der Anzahl Lernende und der Schrittbreite 0.5 multipliziert, damit die Kurve zur Höhe der Säulen passt.
5. Die Kurve als Linie über das Säulendiagramm gelegt (Kombidiagramm).
6. Titel, Achsenbeschriftungen und Legende ergänzt.
## Probleme und wie ich sie gelöst habe
 
- **Quelldatei nicht direkt lesbar.** Die Notenliste liess sich nicht automatisch einlesen. Ich habe deshalb zuerst die Struktur (Name, mehrere Noten, Berechnungsspalten) nachgebaut und mit Platzhalterdaten getestet. _[Falls du die echten Daten eingefügt hast: hier ergänzen.]_
- **Rundung auf 0.5.** Die normale `ROUND`-Funktion rundet nur auf Dezimalstellen. Mit dem Trick «mal 2, runden, durch 2» geht es ohne Zusatzfunktion.
- **Boolean statt Text.** Zuerst dachte ich an `=WENN(G5>=4;"Bestanden";"Nicht bestanden")`. Verlangt war aber ein Boolean, deshalb reicht `=G5>=4`.
- **Glockenkurve passt nicht zu den Säulen.** Die Normalverteilung liefert Dichtewerte (sehr kleine Zahlen). Erst nach der Skalierung mit Anzahl Lernende × 0.5 hat die Kurve die gleiche Grössenordnung wie die Säulen.
- **Leere Kurve bei Standardabweichung 0.** Wenn alle dieselbe Zeugnisnote haben, ist die Standardabweichung 0 und `NORMDIST` liefert einen Fehler. Ich habe das mit `=WENN(Std>0; ...; 0)` abgefangen.
- **Feste Zellbereiche.** Die Formeln beziehen sich auf die Zeilen 5–24. Bei mehr oder weniger Lernenden müssen die Bereiche angepasst werden.
## Reflexion
 
**Was gut funktioniert hat:**
Wenn die Formeln einmal stimmen, kann man die Daten austauschen und alle Werte inklusive Diagramm aktualisieren sich von selbst. Das Prinzip «Daten, Berechnung und Auswertung trennen» hat mir die Arbeit erleichtert.
 
**Was ich gelernt habe:**
- Vergleichsoperatoren in Excel liefern direkt Boolean-Werte.
- Mit einfachen Rechenschritten (×2, runden, ÷2) lässt sich auf beliebige Schritte runden.
- Ein Kombidiagramm (Säulen + Linie) ist ein guter Weg, Häufigkeiten und eine Verteilungskurve gemeinsam darzustellen.
- Bei Diagrammen lohnt sich ein Blick auf Titel, Achsenbeschriftung und Legende, damit sie ohne Erklärung verständlich sind.
**Was ich beim nächsten Mal anders machen würde:**
- Die Zellbereiche als Tabelle oder benannten Bereich definieren, damit sie automatisch mitwachsen.
- Mehr Zeit für das Prüfen mit Stichproben einplanen (z. B. einen Durchschnitt von Hand nachrechnen).
**Fazit:**
Die Glockenkurve ist bei kleinen Klassen nur eine Annäherung. Die Säulen zeigen die tatsächliche Verteilung, die Kurve zeigt, wie sie aussehen würde, wenn die Noten perfekt normalverteilt wären.
 
## Dateien
 
- `Notenliste_bearbeitet.xlsx` – bearbeitete Notenliste mit Formeln und Diagramm
- `README.md` – diese Dokumentation
