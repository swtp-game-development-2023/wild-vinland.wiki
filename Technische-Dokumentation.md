Willkommen auf der Wiki-Seite für die technische Dokumentation unseres Projekts. Hier finden Sie Informationen zu den Technologien, die in der App eingesetzt werden, den verwendeten Programmiersprachen, Dritt-Frameworks und -Bibliotheken sowie Informationen zur Datenhaltung und -strukturierung. Darüber hinaus finden hier die verwendeten Assets Erwähnung.

[[_TOC_]]

# Assets

- Spielercharakter: https://bdragon1727.itch.io/16x16-pixel-adventures-character
- Map-Tileset[^1] : https://pixelhole.itch.io/pixelholes-overworld-tileset[ ](https://aminoapps.com/c/desenvolvedores_indie/page/blog/pixel-art-daora-q-eu-fiz/pXZN_pZ7hQuq51bMnvYr7qDEbR3v3QZKxrYhttps://aminoapps.com/c/desenvolvedores_indie/page/blog/pixel-art-daora-q-eu-fiz/pXZN_pZ7hQuq51bMnvYr7qDEbR3v3QZKxrY)
- Soundtrack: https://www.youtube.com/watch?v=el0_8O52lf0 
- Hauptemenü-Hintergrund: https://aminoapps.com/c/desenvolvedores_indie/page/blog/pixel-art-daora-q-eu-fiz/pXZN_pZ7hQuq51bMnvYr7qDEbR3v3QZKxrY
- Ressourcen: https://cheekyinkling.itch.io/shikashis-fantasy-icons-pack

Geplante Verwendung:

- Wikingerschiff: https://helianthus-games.itch.io/pixel-art-viking-ship-16-directions
- Tierpack: https://electriclemon.itch.io/animal-wildlife-free-pack-retro-rpg-series

# Tilemap-Speicherung Backend

- Tilemap Loader aufgebaut auf Tutorials und Code von:
- Vinark117 https://github.com/Vinark117/Tutorials/tree/main/LevelEditor/Assets
- Tarodev https://www.youtube.com/watch?v=TeEWLC-QKjw
- Unity Doc https://docs.unity3d.com/Packages/com.unity.2d.tilemap@1.0/api/UnityEditor.Tilemaps.CreateTileFromPaletteAttribute.html

# Map-Generator

Der Map-Generator generiert von der Mitte der Karte aus eine Insel.

Die Insel hat einen Berg, ist von Strand umgeben. Zwischen Berg und Strand ist Gras.

![image](uploads/7d3636d524a9e5de99e32e338aa00d9c/image.png)

| Bezeichnung | Beschreibung | Wertebereich |
|-------------|--------------|--------------|
| Edge Length | Die Kantenlänge der Karte. Die Zahl zum Quadrat ist die Gesamtzahl der Tiles. | 32-128 |
| Use Seed | Ob bei der Map-Generierung ein eingebener Seed verwendet werden soll. Bei False wird die Systemzeit als Seed verwendet. | true/false |
| generateWorldOnStart | Beim Spielstart wird eine neue Map generiert, wenn `true` | true |
| Seed | Bei Auswahl von `Use Seed` wird der eingegebene Seed zur Map-Generirung verwendet. | <span dir="">Int32.MinValue</span> - <span dir="">Int32.MaxValue</span> |
| Permitted Devation From Mid | Die Abweichung des Startpunktes von der Mitte, von wo aus die Insel generiert wird. | 0%-100% |
| Percentage of Mountain | Wie viel Prozent der Landmasse Berg ist. | 0%-100% |
| Percentage of Land | Wie viel Prozent der Karte Land ist. | 0%-100% |
| Smoothness of Coast | Wie glatt die Küste der Insel ist. Bei kleinen Werten ist die Küste rau und natürlich. Bei größeren Werten ist die Küste glatt und die Insel quadratisch. | 0.01%-100% |
| Percent of Wood | Wie viel Prozent der Grasfläche mit Bäumen bedeckt ist. | 0%-100% |
| Percent of Stone | Wie viel Prozent der Bergfläche mit Stein bedeckt ist | 0%-100% |
| Percent of Ore | Wie viel Prozent der Bergfläche mit Eisen bedeckt ist | 0%-100% |
| Percent of Flowers | Wie viel Prozent der Grasfläche mit Blumen bedeckt ist. | 0%-100% |

:warning: Je nach Konstellation der Werte kann die Generierung länger benötigen.

[^1]: Vorlage wurde von uns in einem Bildbearbeitungsprogramm angepasst.
