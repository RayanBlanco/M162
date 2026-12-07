# Aufgaben: Kardinalität

| Nr. | Beziehung | Kardinalität | Erklärung |
|---|---|---|---|
| 1 | Mutter : Kind | 1:n | Eine Mutter kann mehrere Kinder haben, ein Kind hat eine biologische Mutter. |
| 2 | CH-Frau : CH-Mann | 1:1 | Bei einer bestehenden Ehe hat eine Frau höchstens einen Ehemann und umgekehrt. |
| 3 | Dozent : Lernender | m:m | Ein Dozent unterrichtet mehrere Lernende, ein Lernender hat mehrere Dozenten. |
| 4 | CH-Bundesrat : CH-Partei | mc:c | Mehrere Bundesräte können derselben Partei angehören. |
| 5 | Arzt : Fachgebiet | m:m | Ein Arzt kann mehrere Fachgebiete haben, ein Fachgebiet mehrere Ärzte. |
| 6 | Person : Personalnummer | 1:1 | Ein Mitarbeiter hat eine eindeutige Personalnummer. |
| 7 | Fussballpartie : Schiedsrichter | 1:mc | Eine Partie hat einen Hauptschiedsrichter, dieser kann mehrere Partien leiten. |
| 8 | Person : Telefonnummer | 1:mc | Eine Person kann mehrere Telefonnummern besitzen. |
| 9 | Fahrer : Fahrzeug | m:mc | Ein Fahrer kann mehrere Fahrzeuge fahren und ein Fahrzeug mehrere Fahrer haben. |
| 10 | CH-Bürger : CH-Pass | 1:c | Ein Schweizer Bürger kann mehrere Pässe besitzen, jeder Pass gehört einer Person. |

## Hinweise zu den Annahmen

- **2:** Betrachtet man alle Ehen im Laufe des Lebens, gilt m:n.
- **6:** Es werden nur Mitarbeiter mit einer Personalnummer betrachtet.
- **7:** Werden auch Schiedsrichterassistenten berücksichtigt, gilt m:n.
- **8:** Können mehrere Personen dieselbe Telefonnummer nutzen, gilt m:n.
- **9:** Bei fest zugewiesenen Firmenfahrzeugen kann auch 1:1 gelten.
- **10:** Betrachtet man nur Personen mit genau einem gültigen Pass, gilt 1:1.

## Merkhilfe

- **1:1** = Eins zu eins
- **1:n** = Eins zu viele
- **m:n** = Viele zu viele
