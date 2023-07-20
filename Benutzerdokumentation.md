Willkommen auf der Wiki-Seite für die Benutzerdokumentation unseres Projekts. Hier finden Sie eine Schritt-für-Schritt-Anleitung für jedes Feature unserer App aus Sicht des Nutzers.

# Steuerung

## Spielersteuerung

![](uploads/51dc3bb82742062b62e0c96c13f22a2c/image.png) 

Der Spielcharakter wippt im Idle fröhlich auf und ab.

<table>
<tr>
<th>Taste</th>
<th>Titel</th>
<th>Beschreibung</th>
<th>Bild</th>
</tr>
<tr>
<td>[W]</td>
<td>Nach oben laufen</td>
<td>-</td>
<td>-</td>
</tr>
<tr>
<td>[S]</td>
<td>Nach unten laufen</td>
<td>-</td>
<td>-</td>
</tr>
<tr>
<td>[A]</td>
<td>Nach links laufen</td>
<td>-</td>
<td>

![](uploads/1ba217a3fbca863d1b75143e2f068275/image.png)
</td>
</tr>
<tr>
<td>[D]</td>
<td>Nach rechts laufen</td>
<td>-</td>
<td>

![](uploads/aec77be4281f757fd307ebb071bfd620/image.png)
</td>
</tr>
<tr>
<td>[⇧]</td>
<td>Sprinten</td>
<td>Spieler bewegt sich schneller in angegebene Richtung.</td>
<td>

![](uploads/0ea27b822fc913c7c4c2752b2a15376c/image.png)
</td>
</tr>
<tr>
<td>[Strg]</td>
<td>Schleichen</td>
<td>Spieler bewegt sich langsam in geduckter Form.</td>
<td>

![](uploads/bff9379f7a541942a2fc0f521c7d57a4/image.png)
</td>
</tr>
<tr>
<td>[TAB]</td>
<td>Inventar</td>
<td>Öffnet das Inventar des Spielers</td>
<td>

</td>
</tr>
<tr>
<td>[B]</td>
<td>Baumenü</td>
<td>Öffnet das Baumenü</td>
<td>

</td>
</tr>
<tr>
<td>[Links Klick]</td>
<td>Hauen</td>
<td>Spieler schlägt nach vorne</td>
<td>

</td>
</tr>
<tr>
<td>[E]</td>
<td>Interagieren</td>
<td>

Interagieren

mit z.B. Dock
</td>
<td>

</td>
</tr>
</table>

## Sonstige Steuerung

| Taste | Titel | Beschreibung |
|-------|-------|--------------|
| [K] | Schnellspeichern | Speichert im Schnellspeicherstand (im Betriebssystem abhängigen Userverzeichniss) |
| [L] | Schnellladen | lädt den Schnellspeicherstand |
| [Esc] | Pausenmenü | öffnet bzw. schließt das [Pausenmenü](https://git.thm.de/rsfr10/wild-vinland/-/wikis/Benutzerdokumentation#pausenmen%C3%BC). |

# Welt

## Tiles

### Gras

![image](uploads/6b84acdb409fd30a40e7c691d7a40192/image.png)

Macht den Großteil der Insel aus, liegt zwischen Strand und Berg. Auf Gras können Tiere und Pflanzen spawnen.

### Berg

![image](uploads/6ce2e259f87a45965e5ab02fd9590968/image.png)

Ist zentral auf der Insel, umgeben von Gras. Auf ihm können Steine und Erz spawnen.

### Strand

![image](uploads/0627ac62ca84df80d20f351b5d506d71/image.png)

Liegt zwischen Gras und Meer.

### Meer

![image](uploads/b4d93629f97f192b86df10dcabea2465/image.png)

Umgibt die Insel und kann vom Spielcharakter nicht betreten werden.

### Erde

![image](uploads/1fa8ebd7362dae0fa38e7b3b378c86d1/image.png)

Nicht in Verwendung.

## Umgebung - Famables

### Bäume

![image](uploads/27abb6720c8c8facca8cc2db8c56815e/image.png) ![image](uploads/632d4754f0366103fe8120c30bf01330/image.png) Zum Abbau von Holz.

| Typ | Hitpoints | Dropmenge |
|-----|-----------|-----------|
| ![image](uploads/dc3bc20804ed9b57bd9a370258f8e541/image.png) | 4 | ![wood_icon](/rsfr10/wild-vinland/-/wikis/uploads/d370170ef24a5455550e4502e4894a8f/wood_icon.png) 3 |
| ![image](uploads/f73dec6eef15501e56b554118ec9b429/image.png) | 2 | ![wood_icon](/rsfr10/wild-vinland/-/wikis/uploads/d370170ef24a5455550e4502e4894a8f/wood_icon.png) 1 |

### Stein

![image](uploads/d15ba1a58d61859705966cf0949b3313/image.png) ![image](uploads/18262b2d68792a1a9b08d087e8346405/image.png) ![image](uploads/22052ddf6192bf4cae981aeefffdaeec/image.png) ![image](uploads/81ae43fc8a689487a5a5c0282c1b19bb/image.png) Zum Abbau von Stein.

| Typ | Hitpoints | Dropmenge |
|-----|-----------|-----------|
| ![image](uploads/7d15af3263d274d4f3635de10a9ed6b6/image.png) | 5 | ![stone_icon](/rsfr10/wild-vinland/-/wikis/uploads/5da24c445d2bd2031824e7f0466746b2/stone_icon.png) 4 |
| ![image](uploads/6cd130806a222fbcbf610347430c06ae/image.png) | 5 | ![stone_icon](/rsfr10/wild-vinland/-/wikis/uploads/5da24c445d2bd2031824e7f0466746b2/stone_icon.png) 3 |
| ![image](uploads/e17f19cd6d4f51e7e552c5cb696cab36/image.png) | 8 | ![stone_icon](/rsfr10/wild-vinland/-/wikis/uploads/5da24c445d2bd2031824e7f0466746b2/stone_icon.png)6 |

### Erz

![image](uploads/f9ee531ec851d6d44fa03b97e6d41660/image.png) Zum Abbau von Eisenerz.

| Typ | Hitpoints | Dropmenge |
|-----|-----------|-----------|
| ![image](uploads/6c677f01eecc90399d572169dc42f0ea/image.png) | 10 | ![ore_icon](/rsfr10/wild-vinland/-/wikis/uploads/c29f709634d5fdc986ac982a00c04abb/ore_icon.png) 2 |

### Dekoration

![image](uploads/1ad3a13562c908b61a3d377a8cc02bd4/image.png) ![image](uploads/c09243b6c455e7b0b299d12b0cc91205/image.png)

Hat keinen praktischen Nutzen, sieht aber hübsch aus.

# Collactable

## Ressourcen

Ressourcen, können beim Abbauen von [Farmables ](https://git.thm.de/rsfr10/wild-vinland/-/wikis/Benutzerdokumentation#umgebung-famables)zurückgelassen werden.

### Holz

![image](https://github.com/swtp-game-development-2023/wild-vinland/assets/107433517/a77cbe67-5a91-49d3-9745-aff56076a80f) Wird von Bäumen zurückgelassen, wenn diese abgebaut werden.

### Stein

![stone_icon](uploads/5da24c445d2bd2031824e7f0466746b2/stone_icon.png) Wird von Felsen zurückgelassen, wenn diese abgebaut werden.

### Eisenerz

![ore_icon](uploads/c29f709634d5fdc986ac982a00c04abb/ore_icon.png) Wird von Erzvorkommen zurückgelassen, wenn diese abgebaut werden.

## Items

Items sind nützliche Werkzeuge für den Spieler.

# Gebäude

## Anlegekai - Dock

<table>
<tr>
<th>Bild</th>
<th>Verwendungszweck</th>
<th>Größe in Tiles</th>
<th>Benötigtes Material</th>
<th>Baubedingungen</th>
</tr>
<tr>
<td>

![image](uploads/e0b4ad1ed2390e994ed25cf1f35f83f1/image.png)
</td>
<td>Bauort des Schiffs zu Flucht.</td>
<td>2</td>
<td>

* 3 ![image](https://github.com/swtp-game-development-2023/wild-vinland/assets/107433517/3110b202-6124-4658-985e-16ea205a45df)
* 3 ![image](https://github.com/swtp-game-development-2023/wild-vinland/assets/107433517/0e0a797c-4115-4469-a44f-5fc9e0ecc244)
* 3 ![image](https://github.com/swtp-game-development-2023/wild-vinland/assets/107433517/d15b0079-abd2-486d-8186-ff5ca5d13ddf)
</td>
<td>

* oberes Feld Land für das Haus
* unteres Feld Wasser für den Steg
* ein freies Wasserfeld als Spawnbereich für das Schiff

![image](uploads/43419fe836bbc4ac0023f172a2d3793c/image.png)
</td>
</tr>
</table>

**Dockmenü:**

Wird in der Nähe des Docks durch Drücken von \[E\] geöffnet.

![dock_menu.drawio](uploads/e29b46f2a2eba0cd1afd3e6ea41f076e/dock_menu.drawio.png)

| Nummer | Beschreibung |
|--------|--------------|
| 1 | Button zum Bau des Schiffs |
| 2 | Ablegen des Schiffes zur Erreichung des Siegs. Wird nach Bau des Schiffs freigeschaltet. |
|  | Sonstige Buttons sind Dummys, die für einen zukünftigen etappenweisen Bau des Schiffs vorgesehen sind. |

**Dock mit fertigem Schiff:**\
![image](uploads/9c20920ca90c9c3b5433d52c5e436866/image.png)

## Windmühle - Windmill

<table>
<tr>
<th>

<div>Bild</div></th>
<th>

<div>Verwendungszweck</div></th>
<th>

<div>Größe in Tiles</div></th>
<th>

<div>Benötigtes Material</div></th>
<th>

<div>Baubedingungen</div></th>
</tr>
<tr>
<td>

<div>

![image](uploads/bac18d496218cf16d260fbaad7b55ed5/image.png)

</div></td>
<td>

<div>Für Getreide</div></td>
<td>

<div>2</div></td>
<td>

* 3 ![image](https://github.com/swtp-game-development-2023/wild-vinland/assets/107433517/174b3dff-6954-4107-b028-40d0b67b02b7)
* 5 ![image](https://github.com/swtp-game-development-2023/wild-vinland/assets/107433517/0e0a797c-4115-4469-a44f-5fc9e0ecc244)
</td>
<td>

<div>Ein Land Tile welches nicht Berg ist.</div></td>
</tr>
</table>

## Holzfäller - Lumberman

<table>
<tr>
<th>

<div>Bild</div></th>
<th>

<div>Verwendungszweck</div></th>
<th>

<div>Größe in Tiles</div></th>
<th>

<div>Benötigtes Material</div></th>
<th>Baubedingungen</th>
</tr>
<tr>
<td>

<div>

![image](uploads/36dd56d8cae6b9eda29735fb671f983a/image.png)

</div></td>
<td>

<div>Holzgenerierung</div></td>
<td>1</td>
<td>

<div>

* 3 ![image](https://github.com/swtp-game-development-2023/wild-vinland/assets/107433517/174b3dff-6954-4107-b028-40d0b67b02b7)

</div></td>
<td>

* Ein beliebiges Landtile
</td>
</tr>
</table>

## Steinmetz - Stonecuttor

<table>
<tr>
<th>

<div>

<div>Bild</div>
</div></th>
<th>

<div>

<div>Verwendungszweck</div>
</div></th>
<th>

<div>

<div>Größe in Tiles</div>
</div></th>
<th>

<div>

<div>Benötigtes Material</div>
</div></th>
<th>

<div>Baubedingungen</div></th>
</tr>
<tr>
<td>

<div>

<div>

</div>![image](uploads/0f32e3999d41efbfd7ed13b7727f659d/image.png)

</div></td>
<td>

<div>

<div>Steingenerierung</div>
</div></td>
<td>

<div>1</div></td>
<td>

* 3 ![image](https://github.com/swtp-game-development-2023/wild-vinland/assets/107433517/174b3dff-6954-4107-b028-40d0b67b02b7)
* 5 ![image](https://github.com/swtp-game-development-2023/wild-vinland/assets/107433517/00159c0f-4632-4d6b-ad4b-fe041cb2a6d3)
</td>
<td>

<div>

* Ein beliebiges Landtile

</div></td>
</tr>
</table>

# Menüs

## Hauptmenü

![main_menu.drawio](uploads/fc75c3cd0820b947b15506fb9bae9003/main_menu.drawio.png)

| Nummer | Name | Beschreibung |
|--------|------|--------------|
| 1 | New Game Button | Wechselt zur Seite, um ein neues Spiel zu starten. [Neues Spiel-Seite](https://git.thm.de/rsfr10/wild-vinland/-/wikis/Benutzerdokumentation#neues-spiel-seite) |
| 2 | Load Game Button | Wechselt zur Seite, um ein Spiel zu laden. [Laden-Seite](https://git.thm.de/rsfr10/wild-vinland/-/wikis/Benutzerdokumentation#laden-seite) |
| 3 | Credits Button | Wechselt zur Seite, um die Credits anzuzeigen. (nicht vorhanden) |
| 4 | Exit Button | Beendet das Spiel (im fertigen Build, funktioniert in Unity nicht) |
| 5 | Sound Toggle | Pausiert/Startet alle Sounds |

## Neues Spiel-Seite

![new_game_menu.drawio__1\_](uploads/0838bafddeeeaabed3bb631a93cc4009/new_game_menu.drawio__1\_.png)

| Nummer | Bezeichnung | Beschreibung |
|--------|-------------|--------------|
| 1 | Start New Game Button | Startet ein neues Spiel mit den angegebenen Parametern |
| 2 | Seed Input | Ermöglicht die Eingabe einer Zahl, anhand der die Map geriert, wird.<br>Wird nichts eingegeben, wird die aktuelle Systemzeit als Seed verwendet.<br>Um mit einem Seed dieselbe Karte zu erhalten, müssen auch die Sliderwerte gleich sein. |
| 3 | Edge Length Slider | Die Kantenlänge der Karte, diese Zahl zum Quadrat, ist die Gesamtgröße der Karte. |
| 4 | Tree Slider | Wie viel Prozent der Grasfläche mit Bäumen bedeckt ist. |
| 5 | Stone Slider | Wie viel Prozent der Bergfläche mit Stein bedeckt ist. |
| 6 | Ore Slider | Wie viel Prozent der Bergfläche mit Eisen bedeckt ist. |
| 7 | Mountain Slider | Wie viel Prozent der Landmasse Berg ist. |
| 8 | Land Slider | Wie viel Prozent der Karte Land ist. |
| 9 | Coast Slider | Wie glatt die Küste der Insel ist. Bei kleinen Werten ist die Küste rau und natürlich. Bei größeren Werten ist die Küste glatt und die Insel quadratisch. |
| 10 | Flowers Slider | Wie viel Prozent der Grasfläche mit Blumen bedeckt ist. |
| 11 | Back Button | Zurück zum Hauptmenü. |

Siehe auch [Map-Generator](https://git.thm.de/rsfr10/wild-vinland/-/wikis/Technische-Dokumentation#map-generator)

## Laden-Seite

![Load-Seite.drawio](uploads/b011a7b7ae52d3c4defffd189cc9725c/Load-Seite.drawio.png)

| Nummer | Bezeichnung | Beschreibung |
|--------|-------------|--------------|
| 1 | Load Game Button | Lädt das angeklickte Save Game. |
| 2 | Back Button | Zurück zum Hauptmenü. |

## Pausenmenü

![pausemenu.drawio](uploads/e35b9ce73d08173b11c6ae8e701ebcea/pausemenu.drawio.png)

| Nummer | Bezeichnung | Beschreibung |
|--------|-------------|--------------|
| 1 | Zurück zum Spiel Button | Wechselt zurück zum Spiel. Alternativ mit \[Esc\] möglich. |
| 2 | Save Button | Wechselt zur Seite, um ein Spiel zu speichern. |
| 3 | Load Button | Wechselt zur Seite, um ein Spiel zu laden. [Laden-Seite](https://git.thm.de/rsfr10/wild-vinland/-/wikis/Benutzerdokumentation#laden-seite) |
| 4 | Zurück zum Hauptmenü Button | Bringt den Nutzer zurück zum Hauptmenü. |
| 5 | Exit Button | Beendet das Spiel (im fertigen Build, funktioniert in Unity nicht) |

## Savemenü

![pausenmenu.drawio](uploads/6a75b886a6659b9d437343bf01a4e665/pausenmenu.drawio.png)

| Nummer | Bezeichnung | Beschreibung |
|--------|-------------|--------------|
| 1 | Eingabefeld | Hier muss ein Name für den Save eingeben werden, um zu speichern. |
| 2 | Save Button | Speichert Spielstand unter eingegebenem Namen (im Betriebssystem abhängigen Userverzeichniss) in Windows ist das Users\\Benutzername\\AppData\\LocalLow\\SWTP-Team\\Wild-Vinland\\Saves <br>Ohne Eingabe ist der Save Button deaktiviert. |
| 3 | Back Button | Zurück zum Pausenmenü. |

# Ingame UI

## Inventar

Der Spieler hat ein Inventar mit 20 Slots, in diesen Slots kann bis zu 10-mal die gleiche Ressource gestapelt werden.

![inventar.drawio](uploads/c1fb4a5f037f5364f623f46ec70a9df3/inventar.drawio.png)

| Nummer | Beschreibung |
|--------|--------------|
| 1 | Icon der enthaltenen Ressource. |
| 2 | Menge der Ressource |
| 3 | Leerer Slot |

## Baumenü

Wenn genügend Ressourcen im Inventar vorhanden sind, wird der entsprechende Gebäude-Button aktiviert. Das Gebäude kann nun nach seinen Bauregeln per Drag-and-drop platziert werden. Rechtsklick lässt den Vorgang abbrechen.

![image](https://github.com/swtp-game-development-2023/wild-vinland/assets/107433517/95013727-a1d8-439a-8944-3854749b3e6a)

| Nummer | Beschreibung |
|--------|--------------|
| 1 | [Dock](https://git.thm.de/rsfr10/wild-vinland/-/wikis/Benutzerdokumentation#anlegekai-dock) |
| 2 | [Windmill](https://git.thm.de/rsfr10/wild-vinland/-/wikis/Benutzerdokumentation#windm%C3%BChle-windmill) |
| 3 | [Lumberman](https://git.thm.de/rsfr10/wild-vinland/-/wikis/Benutzerdokumentation#holzf%C3%A4ller-lumberman) |
| 4 | [Stonecuttor](https://git.thm.de/rsfr10/wild-vinland/-/wikis/Benutzerdokumentation#steinmetz-stonecuttor) |

