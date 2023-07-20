In dieser Wiki-Seite finden Sie die [Scrum](https://www.scrum.org/)-Dokumentation unseres Projekts. Hier erfahren Sie, welche User-Storys und Tasks in welchem Sprint umgesetzt wurden, wie jede einzelne User-Story oder Task umgesetzt wurde und ob es technische Probleme bei der Umsetzung gab.

[[_TOC_]]

# Template

Zur besseren Übersicht verwenden wir eine Tabelle, die wie folgt aufgebaut ist:

<table>
<tr>
<th colspan="5">Sprint Nr.</th>
</tr>
<tr>
<td>Beginn</td>
<td colspan="4">dd.mm.jjjj</td>
</tr>
<tr>
<td>Ende</td>
<td colspan="4">dd.mm.jjjj</td>
</tr>
<tr>
<td>User-Story</td>
<td>Task</td>
<td>Bearbeitet von</td>
<td>Benötigte Zeit</td>
<td>Fazit</td>
</tr>
<tr>
<td rowspan="2">User-Story A Titel: User-Story A Beschreibung</td>
<td>Task 1 von User-Story A</td>
<td>Nachname</td>
<td>h m</td>
<td>Bewertung nach Sprintende</td>
</tr>
<tr>
<td>Task 2 von User-Story A</td>
<td>...</td>
<td>...</td>
<td>...</td>
</tr>
<tr>
<td>User-Story B Titel: User-Story B Beschreibung</td>
<td>...</td>
<td>...</td>
<td>...</td>
<td>...</td>
</tr>
<tr>
<td>Sprint-Review und -Retrospektive</td>
<td colspan="4">Gesamtbewertung des Sprints</td>
</tr>
</table>

# Sprint 1

<table>
<tr>
<th colspan="5">Sprint 1</th>
</tr>
<tr>
<td>Beginn</td>
<td colspan="4">19.04.2023</td>
</tr>
<tr>
<td>Ende</td>
<td colspan="4">04.05.2023</td>
</tr>
<tr>
<td>User-Story</td>
<td>Task</td>
<td>Bearbeitet von</td>
<td>Benötigte Zeit</td>
<td>Fazit</td>
</tr>
<tr>
<td>Ich als User möchte bei einem neuen Spieldurchgang auf einer neu generierten Map spielen können. Prozedurale Map Generierung, um einen höheren Wiederspielwert zu haben.</td>
<td>-</td>
<td>

[@mbbl33](#)
</td>
<td>-</td>
<td>Grundgerüst steht, eine Karte aus Land und Wasser lässt sich ohne Anbindung an Unity generieren.</td>
</tr>
<tr>
<td>

Ich als User möchte, auf einer vordefinierten Welt aus unterschiedlichen Elementen mit unterschiedlichen Eigenschaften spielen. Es soll unterschiedliche Landschaftselemente mit passenden Eigenschaften geben.<br>Um eine realitätsnahe und abwechslungsreiche Spielwelt zu haben.
</td>
<td>-</td>
<td>

@jmgd52, [@mbbl33](#)
</td>
<td>-</td>
<td>Hardcoded Map steht. Aktuell fehlen die Colider, um zu bestimmen, wo sich der Spieler bewegen darf.</td>
</tr>
<tr>
<td>

Ich möchte mich mit dem Charakter auf verschieden Weisen auf festem Boden bewegen können. Ich möchte mich in der Welt bewegen können. Bewegung soll nur auf Kartenelemente möglich sein, die nicht blockiert sind und nicht Wasser sind.<br><br>\* ich möchte sprinten können, um schneller zu sein<br>\* ich möchte schleichen können, um Tiere nicht zu verschrecken
</td>
<td>-</td>
<td>

[@jmgd52](#), [@mbbl33](#),<br>@rsfr10
</td>
<td>-</td>
<td>

Der Charakter kann sich in alle 4 Himmelsrichtungen bewegen. Animation ist vollständig und sehen flüssig aus. Kollision ist noch nicht ganz implementiert, sodass er noch auf jeden Untergrund laufen kann.

Es fehlt eine Testszene.
</td>
</tr>
<tr>
<td>Ich möchte, dass der Charakter ein Inventar hat. Ich möchte in meinem Inventar Ressourcen und Items lagern.</td>
<td>-</td>
<td>

@mbbl33
</td>
<td>-</td>
<td>Inventar existiert und kann über die Konsole ausgegeben werden.</td>
</tr>
<tr>
<td>

Ich als Spieler möchte den Zustand der Welt, meines Charakters und meines Inventars speichern können. <br>\* Über Menüs<br>\* um nicht immer von neu beginnen zu müssen und das Spiel nicht am Stück spielen zu müssen<br>\* speichern der Koordinaten von Gebäuden, Map-Tiles, Tieren, Charakteren<br>\* Speichern von Items und Ressourcen<br>\* Speichern von Gesundheitszustand und Hunger.
</td>
<td>-</td>
<td>

[@tsdl49](#)
</td>
<td>-</td>
<td>Die Welt lässt sich Speichern. Es fehlt noch Inventar und Spieler.</td>
</tr>
<tr>
<td>Ich möchte Laden. Ich möchte einen Spielstand laden können.</td>
<td>-</td>
<td>

@tsdl49
</td>
<td>-</td>
<td>Noch ein Bug, was die Layer der Tiles betrifft. Nach dem Laden befinden Sich die Tiles in falschen Tilemaps.</td>
</tr>
<tr>
<td>

Schnellladen & Speichern<br>\* Mithilfe von Hotkeys
</td>
<td>-</td>
<td>

@tsdl49
</td>
<td>-</td>
<td>

Fehlt noch komplett, fehlende Input Kenntnisse bei @jmgd52 .
</td>
</tr>
<tr>
<td>Sprint-Review und -Retrospektive</td>
<td colspan="4">

Der erste Sprint lief noch etwas chaotisch und die Zuständigkeiten waren ohne Task noch etwas unklar[ (Symbolvideo)](https://www.youtube.com/watch?v=VgolfyRO-RI). Wir haben viel Angefangenes, aber noch nichts Vollständiges.
</td>
</tr>
</table>

# Sprint 2

<table>
<tr>
<th colspan="5">Sprint 2</th>
</tr>
<tr>
<td>Beginn</td>
<td colspan="4">03.05.2023</td>
</tr>
<tr>
<td>Ende</td>
<td colspan="4">17.05.2023</td>
</tr>
<tr>
<td>User-Story</td>
<td>Task</td>
<td>Bearbeitet von</td>
<td>Benötigte Zeit</td>
<td>Fazit</td>
</tr>
<tr>
<td rowspan="2">

Ich als User möchte, auf einer vordefinierten Welt aus unterschiedlichen Elementen mit unterschiedlichen Eigenschaften spielen. Es soll unterschiedliche Landschaftselemente mit passenden Eigenschaften geben.<br>Um eine realitätsnahe und abwechslungsreiche Spielwelt zu haben.
</td>
<td>Anpassung der Geschwindigkeit des Players auf versch. Tiles</td>
<td>-</td>
<td>-</td>
<td>Gelöscht, da für unnötig befunden.</td>
</tr>
<tr>
<td>Collider für Objekte</td>
<td>

@jmgd52
</td>
<td>3h</td>
<td>Collider sind vorhanden. Aktuell etwas grob.</td>
</tr>
<tr>
<td rowspan="4">Ich als User möchte bei einem neuen Spieldurchgang auf einer neu generierten Map spielen können. Prozedurale Map Generierung, um einen höheren Wiederspielwert zu haben.</td>
<td>Landtiles Typ zuordnen in Abhänigkeit Nachbar-Tiles</td>
<td>

@mbbl33
</td>
<td>0h 30m</td>
<td>Nach die Tile-Regeln standen, ging es recht schnell. Einfacher gehalten als geplant.</td>
</tr>
<tr>
<td>Tiles Regel für erlaubte Nachbarn zuweisen</td>
<td>

@mbbl33
</td>
<td>10h 30m+</td>
<td>Lange Suche nach passendem Pattern. Überschneidet sich stark mit anderem Task für das Mapping.</td>
</tr>
<tr>
<td>Mappositionen konkreter Tile-Type zuweisen</td>
<td>-</td>
<td>-</td>
<td>Nicht angefangen</td>
</tr>
<tr>
<td>Map-Generierung mit Anbindung an Unity</td>
<td>-</td>
<td>-</td>
<td>Nicht angefangen</td>
</tr>
<tr>
<td rowspan="4">

Ich möchte mich mit dem Charakter auf verschieden Weisen auf festem Boden bewegen können. Ich möchte mich in der Welt bewegen können. Bewegung soll nur auf Kartenelemente möglich sein, die nicht blockiert sind und nicht Wasser sind.<br><br>\\\* ich möchte sprinten können, um schneller zu sein<br>\\\* ich möchte schleichen können, um Tiere nicht zu verschrecken
</td>
<td>Alle Bewegungsvarianten implementieren</td>
<td>

@rsfr10
</td>
<td>1h</td>
<td>Alle Bewegungsformen mit Animation sind vorhanden.</td>
</tr>
<tr>
<td>Collider (Spieler kollision)</td>
<td>

@rsfr10
</td>
<td>5h</td>
<td>Vorhanden.</td>
</tr>
<tr>
<td>Hitboxen</td>
<td>

@rsfr10
</td>
<td>1h</td>
<td>Vorhanden</td>
</tr>
<tr>
<td>Kamera soll Spieler folgen</td>
<td>

@jmgd52
</td>
<td>1h</td>
<td>Kamera folgt dem Spieler</td>
</tr>
<tr>
<td>

Ich als Spieler möchte den Zustand der Welt, meines Charakters und meines Inventars speichern können. <br>\* Über Menüs<br>\* um nicht immer von neu beginnen zu müssen und das Spiel nicht am Stück spielen zu müssen<br>\* speichern der Koordinaten von Gebäuden, Map-Tiles, Tieren, Charakteren<br>\* Speichern von Items und Ressourcen<br>\* Speichern von Gesundheitszustand und Hunger.
</td>
<td>Inventar speichern</td>
<td>-</td>
<td>-</td>
<td>Nicht angefangen</td>
</tr>
<tr>
<td>Ich möchte Laden. Ich möchte einen Spielstand laden können.</td>
<td>Bug: Falsche Tilemapeinordnung</td>
<td>

@tsdl49
</td>
<td>2h</td>
<td>Problem war das die Tiletyps nicht ordentlich gesetzt waren, das wird jetzt beim Speichern vorher von den Tilemaps ausgelesen und sichergestellt das diese richtig in das Save Game übernommen werden.</td>
</tr>
<tr>
<td>

Schnellladen & Speichern<br>\* Mithilfe von Hotkeys
</td>
<td>Neues Inputsystem Tastatureingabe Speichern & laden</td>
<td>

@tsdl49
</td>
<td>1h</td>
<td>

Funktioniert mit den Tasten k und l.<br>Aktuell nur die Map
</td>
</tr>
<tr>
<td>Sprint-Review und -Retrospektive</td>
<td colspan="4">Besser als der erste Sprint. Zeitlich besser als die geschätzten Werte. Mapgenerierung läuft noch etwas schleppend.</td>
</tr>
</table>

# Sprint 3

<table>
<tr>
<th colspan="5">Sprint 3</th>
</tr>
<tr>
<td>Beginn</td>
<td colspan="4">17.05.2023</td>
</tr>
<tr>
<td>Ende</td>
<td colspan="4">30.05.2023</td>
</tr>
<tr>
<td>User-Story</td>
<td>Task</td>
<td>Bearbeitet von</td>
<td>Benötigte Zeit</td>
<td>Fazit</td>
</tr>
<tr>
<td>Ich als User möchte, auf einer vordefinierten Welt aus unterschiedlichen Elementen mit unterschiedlichen Eigenschaften spielen.</td>
<td>Flackernde Striche der Tiles fixen</td>
<td>

@rsfr10
</td>
<td>1h</td>
<td>

Nicht auf Master muss noch gemerged werden.<br>Problem: ist auf demselben Branch wie der

Collider

für das Wasser und dieser enthält noch einen Bug.
</td>
</tr>
<tr>
<td rowspan="2">Ich als User möchte bei einem neuen Spieldurchgang auf einer neu generierten Map spielen können.</td>
<td>Alternativen Algorithmus ausprobieren</td>
<td>-</td>
<td>-</td>
<td>gelöscht, da wir mit unserem Ansatz zufrieden waren</td>
</tr>
<tr>
<td>Map-Generierung mit Anbindung an Unity</td>
<td>

@mbbl33, @tsdl49
</td>
<td>15h</td>
<td>

Abgespeckte Version des eigenen Ansatzes für die Mapgenerierung.<br>Es fehlt die Verwendung der Eck- und Randtiles.
</td>
</tr>
<tr>
<td>Ich möchte mich mit dem Charakter auf verschieden Weisen auf festem Boden bewegen können.</td>
<td>Walkable Layers realisieren</td>
<td>

@rsfr10
</td>
<td>1h 30m</td>
<td>

Noch nicht auf dem Master. Bug: in seltenen Fällen durchbricht der Spieler dennoch den

Collider zum Wasser und kann aus der Spielwelt ausbrechen.
</td>
</tr>
<tr>
<td>Ich als Spieler möchte den Zustand der Welt, meines Charakters und meines Inventars speichern können.</td>
<td>Auch Spielerzustand speichern</td>
<td>

@tsdl49
</td>
<td>1h</td>
<td>Für das zusätzliche Speichern des Spielerzustandes, ist es momentan nur nötig die Position und Rotation in der Spielwelt zu speichern. Dafür wird im SaveGame noch ein Vector3 für die Position und ein Quaternion für die Rotation hinzugefügt. Die Werte werden aus Transform des Spieler Objekts ausgelesen. Dafür werden neue Getter in der WorldHelper Klasse angelegt.</td>
</tr>
<tr>
<td>Ich möchte Laden.</td>
<td>Auch Spielerzustand laden</td>
<td>

@tsdl49
</td>
<td>2h</td>
<td>Für das Laden der Spielerposition werden noch Setter der WorldHelper Klasse hinzugefügt und diese in der LoadMap() Funktion aufgerufen.</td>
</tr>
<tr>
<td>Ich als User möchte bei einem neuen Spieldurchgang auf einer neu generierten Map spielen können.</td>
<td>Spielerspawn</td>
<td>

@tsdl49
</td>
<td>5h</td>
<td>Beim Start des Spiels wird nun, wenn nicht schon vorher passiert Generate() aufgerufen um eine neue Spielwelt zu generieren. Mit der neuen WorldHelper Funktion GetRandomTileOfMap() wird eine spawnposition am Strand ausgewählt. Mit WorldHelper.SetPlayerPosition() wird das SpielerObjekt auf die ausgewählte Position gesetzt.</td>
</tr>
<tr>
<td>Sprint-Review und -Retrospektive:</td>
<td colspan="4">

* Die Map-Generierung ist auf einem guten Stand
* Verbesserungsbedarf im

  Git-Workflow
* Wieder nicht alle Tickets auf Erledigt
* Zukünftig mehr Absprache, insbesondere vor Sprintende
</td>
</tr>
</table>

**Festzuhaltende Kenntnis:** Mit `AssetDatabase.LoadAssetAtPath<TileBase>(tilePath + "tileName.asset")` ist es möglich ein Tile zuladen und anschließend auf einer Map mit `.SetTile(vector, tileName)` zu platzieren (vielleicht wichtig für Gebäudeplatzierung).

# Sprint 4

<table>
<tr>
<th colspan="5">Sprint 4</th>
</tr>
<tr>
<td>Beginn</td>
<td colspan="4">31.05.2023</td>
</tr>
<tr>
<td>Ende</td>
<td colspan="4">13.06.2023</td>
</tr>
<tr>
<td>User-Story</td>
<td>Task</td>
<td>Bearbeitet von</td>
<td>Benötigte Zeit</td>
<td>Fazit</td>
</tr>
<tr>
<td rowspan="2">WV-12 Ich als User möchte, auf einer vordefinierten Welt aus unterschiedlichen Elementen mit unterschiedlichen Eigenschaften spielen.</td>
<td>WV-40 Flackernde Striche der Tiles fixen</td>
<td>

@rsfr10
</td>
<td>1h 30m</td>
<td>Wurde gefixt durch Verwendung einer neuen Kamera.</td>
</tr>
<tr>
<td>WV-49 Collider finetuning</td>
<td>

@rsfr10
</td>
<td>-</td>
<td>In anderem Ticket mit erledigt.</td>
</tr>
<tr>
<td>WV-15 Ich möchte mich mit dem Charakter auf verschieden weisen auf festem Boden bewegen können.</td>
<td>WV-43 Walkable Layers realisieren</td>
<td>

@rsfr10
</td>
<td>2h</td>
<td>

Der <span dir="">Bug vom letzten Sprint: Man kann aus den begrenzten Bereichen ausbrechen indem man schnell gegen die Blockade rennt mit dem Character</span><br>**wurde gefixt**
</td>
</tr>
<tr>
<td rowspan="4">WV-16 Ich möchte Ressourcen abbauen</td>
<td>WV-45 Ressourcen-Prefabs erstellen</td>
<td>

@rsfr10
</td>
<td>30m</td>
<td>sind vorhanden</td>
</tr>
<tr>
<td>WV-48 Ressource an einer Position instanziieren</td>
<td>

@rsfr10
</td>
<td>-</td>
<td>Teil eines anderen Tickets</td>
</tr>
<tr>
<td>WV-50 Ressourcen-Tile abbauen</td>
<td>

@rsfr10
</td>
<td>3h</td>
<td>

Nicht fertig Richart @rsfr10 hat zuspät angefangen und trotz mehrfachen Nachfragens beteuert es rechtzeitig zuschaffen.
</td>
</tr>
<tr>
<td>WV-47 Spieler kann Ressourcen aufnehmen</td>
<td>

[@rsfr10 ](#)@mbbl33
</td>
<td>14h</td>
<td>

Es können Ressourcen aufgesammelt werden. Die Positionszuweisung im Inventar ist noch nicht korrekt. <br>Probleme sind:<br>- korrektes Stacken<br>- der Umgang mit mehreren die nur teilweise aufgenommen werden können.
</td>
</tr>
<tr>
<td rowspan="2">WV-19 Ich möchte, dass der Charakter ein Inventar hat.</td>
<td>WV-30 Inventar speichern</td>
<td>

@tsdl49
</td>
<td>1d 7h</td>
<td>Das inventar kann gespeichert und geladen werden.</td>
</tr>
<tr>
<td>WV-27 UI Inventar</td>
<td>

@jmgd52 @mbbl33
</td>
<td>10h</td>
<td>Nicht Fertig, aber auf einem guten Stand.</td>
</tr>
<tr>
<td rowspan="3">WV-53 Ich möchte ein Startmenü haben, um das Spiel starten zu können.</td>
<td>WV-56 Designen und erstellen des UI Hauptmenü</td>
<td>

@mbbl33
</td>
<td>2h 30m</td>
<td>Hauptmenüseite mit Hintergrund und Musik steht.</td>
</tr>
<tr>
<td>WV-58 Erstellen einer UI-Seite, um einen neuen Spielstand zu starten.</td>
<td>

@mbbl33
</td>
<td>4h</td>
<td>Ist vorhanden. Hat einen Moment gedauert die Slider zu designen. Übergabe der Parameter an die nächste Scene ist etwas unsauber gelöst.</td>
</tr>
<tr>
<td>WV-59 Erstellen einer Ladenseite UI</td>
<td>

@mbbl33
</td>
<td>3h</td>
<td>Vorhanden. Auch hier die Übergabe der Parameter an die nächste Scene ist etwas unsauber gelöst.</td>
</tr>
<tr>
<td>WV-67 Ich als Spieler möchte das Spiel pausieren können und ein Pausenmenü haben.</td>
<td>WV-69 Pausenmenü erstellen</td>
<td>

@jmgd52 @mbbl33
</td>
<td>4h 30m</td>
<td>

Vorhanden. Auf der Speichernseite gibt es ein Bug:<br>bei Eingabe eines Namens kommt es gelegentlich zu unterschiedlichen Fehlermeldungen.
</td>
</tr>
<tr>
<td>Sprint-Review und -Retrospektive</td>
<td colspan="4">Nochmehr Kommunikation. Tickets nicht von beginn an resevieren und auch Leuten wieder wegnehmen wenn diese nichts machen.</td>
</tr>
</table>

# Sprint 5

<table>
<tr>
<th colspan="5">Sprint 5</th>
</tr>
<tr>
<td>Beginn</td>
<td colspan="4">14.06.2023</td>
</tr>
<tr>
<td>Ende</td>
<td colspan="4">28.06.2023</td>
</tr>
<tr>
<td>User-Story</td>
<td>Task</td>
<td>Bearbeitet von</td>
<td>Benötigte Zeit</td>
<td>Fazit</td>
</tr>
<tr>
<td>-</td>
<td>Kamerafix++</td>
<td>

@rsfr10
</td>
<td>2h 40m</td>
<td>gelöst, durch Tile-Atlas</td>
</tr>
<tr>
<td>WV-16 Ich möchte Ressourcen abbauen</td>
<td>WV-50 Ressourcenabbau</td>
<td>

@rsfr10 @mbbl33
</td>
<td>14h</td>
<td>Ressourcen sind nun abbaubar. Ressourcen sind nicht länger Tiles sondern GameObjects</td>
</tr>
<tr>
<td rowspan="2">WV-19 Ich möchte, dass der Charakter ein Inventar hat.</td>
<td>WV-89 Verbesserung des Inventars beim Einsammeln von Items</td>
<td>

@mbbl33
</td>
<td>-</td>
<td>

In andrem Ticket mit bearbeitet.<br>Items stacken jetzt korrekt und bei vollem Inventar werden Items korrekt zurück gelassen.
</td>
</tr>
<tr>
<td>WV-27 UI Inventar</td>
<td>

@mbbl33 @jmgd52
</td>
<td>24h 15m</td>
<td>

Funktioniert jetzt. War aufwändiger als gedacht aufgrund von WV-89.<br>Das Inventar ist akutell nicht optimal gelöst.
</td>
</tr>
<tr>
<td rowspan="2">WV-75 Ich möchte zum Sieg des Spiels die Insel mit einem Schiff verlassen</td>
<td>WV-81 Spieler mit Schiff wegfahren lassen</td>
<td>

</td>
<td>

</td>
<td>

</td>
</tr>
<tr>
<td>WV-82 Schiffsbau</td>
<td>

@rsfr10
</td>
<td>-</td>
<td>angefangen</td>
</tr>
<tr>
<td rowspan="2">WV-77 Ich möchte Gebäude bauen können.</td>
<td>WV-79 mindestens ein Gebäude, welches über mindestens 2 Tiles</td>
<td>

@mbbl33
</td>
<td>14h</td>
<td>Gebäude können nun platziert werden. Infrastruktur für weitere Gebäude steht.</td>
</tr>
<tr>
<td>WV-84 Baumenü UI</td>
<td>

@mbbl33
</td>
<td>4h</td>
<td>

Funktionier und Vorhanden.<br>Bug: Beim klicken im Baumenü können Gebäude platziert werden.
</td>
</tr>
<tr>
<td rowspan="3">WV-83 Ich als User möchte in der Lage sein mein Spiel zu speichern und zu laden.</td>
<td>WV-71 Bug: Stacked Tiles werden nicht richtig geladen</td>
<td>

@tsdl49
</td>
<td>-</td>
<td>in Bearbeitung</td>
</tr>
<tr>
<td>WV-72 Bug: Speicherdateien werden beim Neustart von Unity nicht gefunden</td>
<td>

[@tsdl49](#)
</td>
<td>-</td>
<td>in Bearbeitung</td>
</tr>
<tr>
<td>WV-90 Bug: Absturz bei Eingabe im Speichermenü</td>
<td>

[@tsdl49](#)
</td>
<td>-</td>
<td>in Bearbeitung</td>
</tr>
<tr>
<td>Sprint-Review und -Retrospektive</td>
<td colspan="4">Bester Sprint mit dem meisten zuwachs an Content. Das Speichern ist Kaputt, fehler war es unter anderem Ressourcen ursprünglich als Tiles aufzufassen.</td>
</tr>
</table>

# Sprint 6

<table>
<tr>
<th colspan="5">Sprint 6</th>
</tr>
<tr>
<td>Beginn</td>
<td colspan="4">28.06.23</td>
</tr>
<tr>
<td>Ende</td>
<td colspan="4">12.07.23</td>
</tr>
<tr>
<td>User-Story</td>
<td>Task</td>
<td>Bearbeitet von</td>
<td>Benötigte Zeit</td>
<td>Fazit</td>
</tr>
<tr>
<td rowspan="4">ohne Kategorie</td>
<td>WV-93 Gitlab Ci continuous delivery</td>
<td>

@jmgd52 @mbbl33
</td>
<td>4d 7h</td>
<td>

Funktioniert, der lokale Runner von @mbbl33 oder @jmgd52 muss gestartet sein. Umsetztung in der technischen Doku beschrieben.
</td>
</tr>
<tr>
<td>WV-98 Icon zum Starten des Spiels</td>
<td>

@mbbl33
</td>
<td>1h</td>
<td>Icon ist vorhanden. Zusätzlich wurden Startscreens und eine Maus hinzugefügt. Die Maus ist in WebGL sehr groß.</td>
</tr>
<tr>
<td>WV-100 Ingame-Hintergrundmusik</td>
<td>

@mbbl33
</td>
<td>30m</td>
<td>Vorhanden</td>
</tr>
<tr>
<td>WV-101 minor ui fixes</td>
<td>

@tsdl49
</td>
<td>1h 30m</td>
<td>UI u.a. schließt sich wenn das Schiff los fährt.</td>
</tr>
<tr>
<td rowspan="2">WV-18 Ich möchte mit Gebäuden interagieren können.</td>
<td>WV-97 Ressourcen für Gebäude abziehen</td>
<td>

@mbbl33
</td>
<td>30m</td>
<td>Vorhanden und Preise in der Nutzerdoku dokumentiert.</td>
</tr>
<tr>
<td>Dock Script von anderen Gebäuden entfernen</td>
<td>

@mbbl33
</td>
<td>5m</td>
<td>Gelöst. Beim Copy-pasten war das Gebäudescript vom Dock mit Kopiert worden, sodass andere Gebäude dies auch hatten.</td>
</tr>
<tr>
<td>WV-75 Ich möchte zum Sieg des Spiels die Insel mit einem Schiff verlassen</td>
<td>WV-81 Spieler mit Schiff wegfahren lassen</td>
<td>

@mbbl33
</td>
<td>1d 2h</td>
<td>

Vorhanden. "Quick and Dirty"

Noch Opimierungsbedarf, da noch nicht mit geschlossenen Seen umgegangen wird und das Pathfinding noch nicht optimal ist.
</td>
</tr>
<tr>
<td rowspan="6">WV-83 Ich als User möchte in der Lage sein mein Spiel zu speichern und zu laden.</td>
<td>WV-71 Bug: Stacked Tiles werden nicht richtig geladen</td>
<td>

@tsdl49
</td>
<td>1d 1h</td>
<td>Gelöst durch rewrite.</td>
</tr>
<tr>
<td>WV-72 Bug: Speicherdateien werden beim Neustart von Unity nicht gefunden</td>
<td>

@tsdl49
</td>
<td>2h</td>
<td>Gelöst durch angabe eines konsistenten Pfads</td>
</tr>
<tr>
<td>WV-90 Bug: Absturz bei Eingabe im Speichermenü</td>
<td>

@tsdl49
</td>
<td>-</td>
<td>

Konnte nicht reproduziert werden.<br>Vermutung: die Quick-Load and - Save Tasten wurden im Menü nicht gesperrt.
</td>
</tr>
<tr>
<td>WV-91 Laden Ore Stone Inventar</td>
<td>

@tsdl49
</td>
<td>1d 6h</td>
<td>Ist jetzt möglich, Speicher Ladesystem überarbeitet</td>
</tr>
<tr>
<td>WV-94 Laden speichern und clearen von Farmables und Gebäuden</td>
<td>

@tsdl49
</td>
<td>3d 3h</td>
<td>Ist jetzt möglich, Speicher Ladesystem überarbeitet</td>
</tr>
<tr>
<td>WV-102 LoadMenu Hotfix</td>
<td>

@tsdl49
</td>
<td>1h 30m</td>
<td>Gelöst. Lademenü aktuallisiert jetzt korrekt.</td>
</tr>
<tr>
<td>WV-95 Ressourcen Collider</td>
<td>WV-96 Collider für die verschiedenen Ressourcen anpassen</td>
<td>

@mbbl33
</td>
<td>30m</td>
<td>Vorhanden.</td>
</tr>
<tr>
<td>Sprint-Review und -Retrospektive</td>
<td colspan="4">Zum Abschluss alle Tickets gelöst und ein solides Gesamtergebenis erbracht, welches sich zeigen kann.</td>
</tr>
</table>

