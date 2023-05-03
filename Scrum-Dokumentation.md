In dieser Wiki-Seite finden Sie die [Scrum](https://www.scrum.org/)-Dokumentation unseres Projekts. Hier erfahren Sie, welche User-Storys und Tasks in welchem Sprint umgesetzt wurden, wie jede einzelne User-Story oder Task umgesetzt wurde und ob es technische Probleme bei der Umsetzung gab.

[[_TOC_]]

# Template
Zur besseren Übersicht verwenden wir eine Tabelle, die wie folgt aufgebaut ist:

<table role="table">
    <tbody>
        <tr>
            <th colspan="5">
                Sprint [Nr].
            </th>
        </tr>
        <tr>
            <td>
                Beginn
            </td>
            <td colspan="4">
                dd.mm.jjjj
            </td>
        </tr>
        <tr>
            <td>
                Ende
            </td>
            <td colspan="4">
                dd.mm.jjjj
            </td>
        </tr>
        <tr>
            <td>
                User-Story
            </td>
            <td>
                Task
            </td>
            <td>
                Bearbeitet von
            </td>
            <td>
                Benötigte Zeit
            </td>
            <td>
                Fazit
            </td>
        </tr>
        <tr>
            <td rowspan="2">
                User-Story A Titel: User-Story A Beschreibung
            </td>
            <td>
                Task 1 von User-Story A
            </td>
            <td>
                Nachname
            </td>
            <td>
                h m
            </td>
            <td>
                Bewertung nach Sprintende
            </td>
        </tr>
        <tr>
            <td>
                Task 2 von User-Story A
            </td>
            <td>
                ...
            </td>
            <td>
                ...
            </td>
            <td>
                ...
            </td>
        </tr>
        <tr>
            <td>
                User-Story B Titel: User-Story B Beschreibung
            </td>
            <td>
                ...
            </td>
            <td>
                ...
            </td>
            <td>
                ...
            </td>
            <td>
                ...
            </td>
        </tr>
        <tr>
            <td>
                Sprint-Review und -Retrospektive
            </td>
            <td colspan="4">
                Gesamtbewertung des Sprints
            </td>
        </tr>
    </tbody>
</table>

# Sprint 1
<table role="table">
    <tbody>
        <tr>
            <th colspan="5">
                Sprint 1
            </th>
        </tr>
        <tr>
            <td>
                Beginn
            </td>
            <td colspan="4">
                19.04.2023
            </td>
        </tr>
        <tr>
            <td>
                Ende
            </td>
            <td colspan="4">
                04.05.2023
            </td>
        </tr>
        <tr>
            <td>
                User-Story
            </td>
            <td>
                Task
            </td>
            <td>
                Bearbeitet von
            </td>
            <td>
                Benötigte Zeit
            </td>
            <td>
                Fazit
            </td>
        </tr>
        <tr>
            <td>
                Ich als User möchte bei einem neuen Spieldurchgang auf einer neu generierten Map spielen können.
                Prozedurale Map Generierung, um einen höheren Wiederspielwert zu haben.
            </td>
            <td>
                -
            </td>
            <td>
                Biebl
            </td>
            <td>
                3.5h
            </td>
            <td>
                Grundgerüst steht, eine Karte aus Land und Wasser lässt sich ohne Anbindung an Unity generieren.
            </td>
        </tr>
        <tr>
            <td>
                Ich als User möchte, auf einer vordefinierten Welt aus unterschiedlichen Elementen mit unterschiedlichen
                Eigenschaften spielen. Es soll unterschiedliche Landschaftselemente mit passenden Eigenschaften
                geben.<br>Um eine realitätsnahe und abwechslungsreiche Spielwelt zu haben.
            </td>
            <td>
                -
            </td>
            <td>
                Magdeburg, Biebl
            </td>
            <td>
                2h
            </td>
            <td>
                Hardcoded Map steht
            </td>
        </tr>
        <tr>
            <td>
                Ich möchte mich mit dem Charakter auf verschieden Weisen auf festem Boden bewegen können. Ich möchte
                mich in der Welt bewegen können. Bewegung soll nur auf Kartenelemente möglich sein, die nicht blockiert
                sind und nicht Wasser sind.<br><br>* ich möchte sprinten können, um schneller zu sein<br>* ich möchte
                schleichen können, um Tiere nicht zu verschrecken
            </td>
            <td>
                -
            </td>
            <td>
                Schäfer
            </td>
            <td>
                3h
            </td>
            <td>
                Der Charakter kann sich in alle 4 Himmelsrichtungen bewegen. Animation sind vollständig und sehen flüssig aus. Kollision sind noch nicht ganz implementiert, sodass er noch auf jeden Untergrund laufen kann.
            </td>
        </tr>
        <tr>
            <td>
                Ich möchte, dass der Charakter ein Inventar hat. Ich möchte in meinem Inventar Ressourcen und Items
                lagern.
            </td>
            <td>
                -
            </td>
            <td>
                Biebl
            </td>
            <td>
                0.5h
            </td>
            <td>
                Inventar existiert und kann über die Konsole ausgegeben werden. 
            </td>
        </tr>
        <tr>
            <td>
                Ich als Spieler möchte den Zustand der Welt, meines Charakters und meines Inventars speichern können.
                <br>* Über Menüs<br>* um nicht immer von neu beginnen zu müssen und das Spiel nicht am Stück spielen zu
                müssen<br>* speichern der Koordinaten von Gebäuden, Map-Tiles, Tieren, Charakteren<br>* speichern von
                Items und Ressourcen<br>* speichern von Gesundheitszustand und Hunger.<br>
            </td>
            <td>
                -
            </td>
            <td>
                Schmiedel
            </td>
            <td>
                ...
            </td>
            <td>
                ...
            </td>
        </tr>
        <tr>
            <td>
                Ich möchte Laden. Ich möchte einen Spielstand laden können.
            </td>
            <td>
                ...
            </td>
            <td>
                Schmiedel
            </td>
            <td>
                ...
            </td>
            <td>
                ...
            </td>
        </tr>
        <tr>
            <td>
                Schnellladen &amp; Speichern<br>* Mithilfe von Hotkeys
            </td>
            <td>
                ...
            </td>
            <td>
                ...
            </td>
            <td>
                ...
            </td>
            <td>
                ...
            </td>
        </tr>
        <tr>
            <td>
                Sprint-Review und -Retrospektive
            </td>
            <td colspan="4">
                ...
            </td>
        </tr>
    </tbody>
</table>
