Willkommen auf der Wiki-Seite für die technische Dokumentation unseres Projekts. Hier finden Sie Informationen zu den Technologien, die in der App eingesetzt werden, den verwendeten Programmiersprachen, Dritt-Frameworks und -Bibliotheken sowie Informationen zur Datenhaltung und -strukturierung. Darüber hinaus finden hier die verwendeten Assets Erwähnung.

[[_TOC_]]

# Assets

- Spielercharakter: https://bdragon1727.itch.io/16x16-pixel-adventures-character
- Map-Tileset[^1] : https://pixelhole.itch.io/pixelholes-overworld-tileset Geplante Verwendung:
- Wikingerschiff: https://helianthus-games.itch.io/pixel-art-viking-ship-16-directions
- Tierpack: https://electriclemon.itch.io/animal-wildlife-free-pack-retro-rpg-series

# Tilemap-Speicherung Backend

- Tilemap Loader aufgebaut auf Tutorials und Code von:
- Vinark117 https://github.com/Vinark117/Tutorials/tree/main/LevelEditor/Assets
- Tarodev https://www.youtube.com/watch?v=TeEWLC-QKjw
- Unity Doc https://docs.unity3d.com/Packages/com.unity.2d.tilemap@1.0/api/UnityEditor.Tilemaps.CreateTileFromPaletteAttribute.html

# \
Map-Generator

Der Map-Generator generiert von der Mitte der Karte aus eine Insel.

Die Insel hat einen Berg, ist von Strand umgeben. Zwischen Berg und Strand ist Gras.

![image](uploads/cfdaaa2e0b6b3f8d5da09b3cbd2b7088/image.png)

| Bezeichnung | Beschreibung | Wertebereich | Anmerkung |
|-------------|--------------|--------------|-----------|
| Edge Length | Die Kantenlänge der Karte. Die Zahl zum Quadrat ist die Gesamtzahl der Tiles. | 32-128 |  |
| Use Seed | Ob bei der Map-Generierung ein eingebener Seed verwendet werden soll. Bei False wird die Systemzeit als Seed verwendet. | True/False |  |
| Seed | Bei Auswahl von `Use Seed` wird der eingegebene Seed zur Map-Generirung verwendet. | <span dir="">Int32.MinValue</span> - <span dir="">Int32.MaxValue</span> |  |
| Permitted Devation From Mid | Die Abweichung des Startpunktes von der Mitte, von wo aus die Insel generiert wird. | 0%-100% | Der Startpunkt kann maximal 4 Tiles vom Maprand entfernt sein.  |
| Percentage of Mountain | Wie viel Prozent der Landmasse Berg ist. | 0%-100% |  |
| Percentage of Land | Wie viel Prozent der Karte Land ist. | 0%-100% |  |
| Smoothness of Coast | Wie glatt die Küste der Insel ist. Bei kleinen Werten ist die Insel ist die Küste rau und natürlich. Bei größeren Werten ist die Küste glatt und die Insel quadratisch. | 0%-100% | Bei 0% generiert keine Insel. |
| Percent of Wood | Wie viel Prozent der Grasfläche mit Bäumen bedeckt ist. | 0%-100% |  |
| Percent of Stone | Wie viel Prozent der Bergfläche mit Stein bedeckt ist | 0%-100% |  |
| Percent of Ore | Wie viel Prozent der Bergfläche mit Eisen bedeckt ist | 0%-100% |  |
| Percent of Flowers | Wie viel Prozent der Grasfläche mit Blumen bedeckt ist. | 0%-100% |  |

:warning: Je nach werte Konstellation kann die Generierung länger benötigen.

[^1]: Vorlage wurde von uns in einem Bildbearbeitungsprogramm angepasst.
