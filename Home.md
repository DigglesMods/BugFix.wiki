# BugFix
Fixes bugs of the original game "Diggles - The Myth of Fenris" (German: Wiggles), without changing the gameplay on purpose.
The complete list of changes per version is in the [changelog](https://github.com/DigglesMods/BugFix/blob/master/CHANGELOG.md).

*[Deutsche Version weiter unten](#deutsch)*

## English

### Gnomes
* "forever pregnancy": an event was declared twice, the other one was missing (v1.0)
* babies were older than 0 years at birth in long games (v1.0)
* wrong calculation of transport experience (v1.0)
* gnomes still had food in their inventory when spare time ended (v1.5)
* relatives were not recognized when gnomes search a partner, the mother was not considered (v1.6)

### Spare time and mood
* bowling alley got stuck when the current bowler had left, the first bowler position could become unusable, guests can cheer or boo again (v1.5)
* gnomes could not use the disco and left immediately after arriving (v1.5)
* gnomes stayed invisible sometimes after visiting the brothel (v1.5)
* error when 4 guests are in the bar (v1.4, enhanced in v1.5)
* wrong goal for the mood of spare-time activities (v1.6)
* mood loss due to bad sleep quality was calculated twice (v1.6)
* stale reservation/disappointment values when a gnome checks in directly at a spare-time place (v1.6)

### Work and buildings
* syntax error in the guard house work (v1.0)
* pannier was not emptied correctly when dropped (v1.0)
* grubs of farms were not detected as usable items, e.g. for cooking (v1.3)
* sawmill had problems with hamsters as ingredient (v1.4)
* energy coverage is shown when the gym or hospital is selected (v1.5)
* hospital got stuck when a patient died during treatment (v1.6)
* gnomes failed to lay down a produced item when the floor is cluttered with items (v1.6)
* sick gnomes kept waiting at a hospital that was switched off, packed or removed, or whose healing was disabled;
  after removing the hospital they got stuck forever. Such savegames are repaired on load (v1.6)
* a waiting gnome leaving the hospital aborted the treatment of the current patient (v1.6)
* gnomes dying of old age went to the hospital and occupied it (v1.6)
* boxes in a warehouse could block placing buildings in the floor above (v1.6, replaced by a better fix in v1.6.1).
  Boxes that are already affected: build them up and pack them again once. New boxes of buildings can't be built over
  anymore, like packed ones (v1.6.1)

### Animations
* several hospital animations (sickbed, patient, doctor) (v1.6)
* some work-time idle animations (brothel bed, packed boxes, nearby production sites) (v1.6)
* wrong animation state when a gnome leaves the gym (v1.6)

### Fenris
* Fenris was not found in his lair in the lava world (v1.5)
* new console command `fix_fenris`: puts Fenris back on his throne if he was already removed before this mod was installed.
  It does nothing unless it is entered in the console (v1.6)

### Texts
* syntax and spelling errors, German typos (v1.0, v1.4)
* missing text "transport" when a gnome carries material to a production site (v1.6)
* missing techtree texts for gold, iron, crystal and bar service (German and English) (v1.6)
* German activity text of fighting gnomes (v1.6)

### Others
* syntax error in the AI of computer opponents (v1.0)
* gnome statistics (F3): typo and a function that was declared twice (v1.0)
* wrong weapon/shield combinations (v1.2)
* books did not fly when dropped with F9 (v1.2)

## Deutsch
Behebt Bugs des Originalspiels, ohne das Gameplay absichtlich zu verändern.

### Übersicht
* **Wiggles:** Dauerschwangerschaft, Babys bei der Geburt älter als 0 Jahre, falsch berechnete Transport-Erfahrung,
  Essen im Inventar nach der Freizeit, Verwandte werden bei der Partnersuche nicht erkannt (Mutter fehlte)
* **Freizeit und Stimmung:** hängende Kegelbahn, unbenutzbare Disco, unsichtbare Wiggles nach dem Bordell,
  Fehler bei 4 Gästen in der Bar, falsches Ziel bei Freizeitaktivitäten, doppelter Stimmungsverlust durch schlechte Schlafqualität,
  veraltete Reservierungs- und Enttäuschungswerte beim direkten Einchecken
* **Arbeit und Gebäude:** Syntaxfehler im Wachhaus, Kiepe wird nicht richtig geleert, Raupenfarmen, Sägewerk mit Hamstern,
  Energieabdeckung von Fitnessstudio und Krankenhaus, hängendes Krankenhaus nach dem Tod eines Patienten,
  Patienten hängen an einem abgeschalteten, eingepackten oder abgerissenen Krankenhaus fest, abgebrochene Behandlungen,
  sterbende alte Wiggles belegen das Krankenhaus, eingelagerte Kisten blockieren das Bauen über einem Lager,
  produzierte Gegenstände können bei vollem Boden nicht abgelegt werden
* **Animationen:** Krankenhaus, Bordell-Bett, Verlassen des Fitnessstudios und einige Leerlauf-Animationen bei der Arbeit
* **Fenris:** wird in seinem Versteck in der Lavawelt nicht gefunden; Konsolenbefehl `fix_fenris`, der Fenris zurück
  auf seinen Thron setzt, falls er schon vor der Installation dieser Mod entfernt wurde
* **Texte:** Schreibfehler, fehlender Text "transportiert", fehlende Techtree-Texte (Gold, Eisen, Kristall, Barbetrieb),
  Tätigkeitstext beim Kämpfen ("kämpft gegen" statt "kampf")
* **Sonstiges:** falsche Waffenkombinationen, Bücher fliegen nicht beim Ablegen mit F9, Syntaxfehler in der KI

Die vollständige Liste mit Versionen steht im [Changelog](https://github.com/DigglesMods/BugFix/blob/master/CHANGELOG.md).
Einige Bugs werden im Folgenden genauer erklärt.

### GnomeAge-Bug
Die Obergrenze des Attributs GnomeAge beträgt 1.000.000 Spielsekunden (278 Spielstunden). Wenn danach ein Kind geboren wird, ist es älter als 0 Wiggle-Jahre.

-> Behoben, indem das Attribut GnomeAge nicht mehr verwendet wird.

### Dauerschwangerschaft
* In einigen Foren stand, dass die Wiggle-Damen manchmal verrückt spielen und dauerschwanger sind
  ([foren-city.de](http://web.archive.org/web/20091001091555/http://wiggles.foren-city.de/topic,207,-wiggle-dauerschwanger.html),
  [wiggles-kochstudio.de](http://web.archive.org/web/20040429203228/http://wiggles-kochstudio.de/forum/read.php?f=13&i=98&t=98),
  [forum-aktiv.de](http://wiggles.forum-aktiv.com/t4-dauerschwangerschaft)).
* Beim näheren Betrachten der z_spare_reprod.tcl ist aufgefallen, dass zweimal dasselbe Event `evt_zwerg_birth` deklariert wurde,
  jedoch nicht das Event `evt_zwerg_birth_forced`, das aber aufgerufen wird.

-> Behoben, indem die Events nun korrekt deklariert werden. Zusätzlich wurde eine Sicherheitsabfrage eingebaut,
sodass eine Wiggle-Dame bei einer Schwangerschaft nicht zweimal gebärt.

-> Ob es wirklich daran lag, lässt sich schwer testen. Hoffentlich treten nun keine Dauerschwangerschaften mehr auf.

### Falsche Waffenkombinationen
* In der Datei `Data\Scripts\init\fight.tcl` ist den Entwicklern ein Fehler bei den Waffenkombinationen passiert:
  * Axt_unq_1 (Smaragdaxt) und Schild_unq_1 (Prallab) sind eine Kombination
  * Axt_unq_3 (Haudrauf) und Schild_unq_2 (Smaragdschild) sind eine Kombination
  * Dabei sollten die beiden Kombinationen andersherum sein
  ([Forum](https://wiggles.ruka.at/forum/viewtopic.php?f=7&t=296&p=1777))

-> Behoben in v1.2 ([Commit](https://github.com/DigglesMods/BugFix/commit/501a71a616d7640611c993d2342cae08c4fb0433))

### Bücher fliegen nicht
* Wenn Bücher mit F9 abgelegt werden, fliegen sie manchmal nicht.

-> Behoben in v1.2: Bücher, die in Kiepen waren, wurden nicht richtig in die Welt gesetzt.
([Commit](https://github.com/DigglesMods/BugFix/commit/7b135f0667be15ba0a26979ec2417e82e1453e5b))

### Raupen in Farmen
* Die erste Raupe einer Farm wird "locked", sodass sie nicht für Rezepte zur Verfügung steht.
* Wenn ein Wiggle eine Raupenfarm betritt, verlassen die Raupen manchmal für einen kurzen Moment die Farm.
* Das führt dazu, dass die Farm sie nicht mehr erkennt und ggf. eine neue Raupe "locked".
* Nach einiger Zeit kann es also sein, dass alle Raupen einer Farm "locked" sind und die Farm somit unbrauchbar ist.

-> Behoben in v1.3: Das Verhalten im Zusammenhang mit Wiggles wurde entfernt, sodass die Raupen immer in der Farm bleiben.

### Schlafqualität
* Der Teil, der den Stimmungsverlust durch schlechte Schlafqualität (zu wenige oder schlechte Betten) berechnet,
  stand zweimal identisch im Code, sodass der Stimmungsverlust doppelt so hoch war.

-> Behoben in v1.6: Die doppelte Berechnung wurde entfernt, der Stimmungsverlust durch schlechte Schlafqualität halbiert sich dadurch.

### Krankenhaus
* Kranke Wiggles warteten auch dann weiter auf Heilung, wenn das Krankenhaus abgeschaltet oder das Heilen deaktiviert wurde.
* Wurde das Krankenhaus abgebaut, während ein Wiggle wartete, blieb er für immer stehen (auch nach Speichern und Laden).
  Ursache war u. a. ein Tippfehler im Originalskript (`sparetime_checkin` statt `sparetime_check_in`).
* Verließ ein wartender Wiggle das Krankenhaus, brach das die Behandlung des aktuellen Patienten ab.
  Zusammen mit einem bereits behobenen Fehler heilte der Arzt deshalb oft nur "durch Glück".

-> Behoben in v1.6: Wartende Wiggles verlassen ein Krankenhaus, das abgerissen, eingepackt oder abgeschaltet ist
oder nicht heilt, und suchen sich eine andere Beschäftigung. Bereits hängende Wiggles in alten Spielständen kommen
beim Laden wieder frei. Sterbende alte Wiggles gehen nicht mehr ins Krankenhaus.

### Kisten im Lager
* Eine eingelagerte Kiste, z. B. eine Industrieküche, die schon einmal aufgebaut war, konnte im obersten Regal eines Lagers
  das Bauen im Stockwerk darüber verhindern.
* Ursache: Eine eingepackte Kiste behält das Modell der Baustelle. Es ist nicht sichtbar, aber die Kollision richtet sich danach.
  Bei hohen Baustellen (z. B. Industrieküche) ragt sie aus dem obersten Regal bis ins Stockwerk darüber.

-> Behoben in v1.6.1: Beim Einpacken bekommt die Kiste das Kistenmodell, neue Kisten ebenso. Neue Kisten von Gebäuden haben
jetzt wie eingepackte eine Kollision, man kann also nicht mehr auf sie bauen. Bereits betroffene Kisten einmal auf- und wieder
abbauen. (Der Fix aus v1.6 schaltete stattdessen die Kollision der Kisten aus; dadurch hatten viele Gebäude nach dem Aufbau
keine Kollision mehr. Er wurde in v1.6.1 ersetzt.)

### Fenris zurück auf den Thron setzen
* Fenris wurde manchmal aus seinem Thronsaal entfernt. Die Mod verhindert das seit v1.5, setzt ihn aber nicht zurück,
  wenn das bereits vor der Installation der Mod passiert ist.

-> Seit v1.6 gibt es dafür den Konsolenbefehl `fix_fenris`. Er hat keine Auswirkung, solange er nicht in der Konsole eingegeben wird.

### Kleine Fehler im Quellcode
* Die KI der Computergegner hatte einen Syntaxfehler.
* Die Wachhaus-Arbeit hatte einen Syntaxfehler.
* Die Transport-Erfahrung wurde an drei Stellen falsch berechnet.
* Es konnte passieren, dass eine Holzkiepe beim Ablegen nicht richtig geleert wurde.
* Die Zwergenstatistik (F3) hatte einen Schreibfehler und eine Funktion wurde zweimal deklariert.

## Danke
An alle, die mit Bugfixes, Fehlerberichten und Übersetzungen geholfen haben / to everyone who helped with fixes, reports and translations:
saibantes, Landvogt90, NanitOne, tomscorer, Saguro und Stritch.
