Obwohl Zaubercode im Code keine direkte Vererbung unterstützt, gibt es eine kurze Vererbungshierarchie, die hier in einem Klassendiagramm dargestellt und erläutert wird.
Die Vererbungshierarchie ist in folgender Abbildung dargestellt:

![Vererbungshierarchie](https://user-images.githubusercontent.com/33400080/157408547-e9f93aca-164f-4986-a18d-3efe8f829191.svg)

**Nichts**

Alle Klassen erben von der Klasse _Nichts_. Diese Klasse kann absolut nichts. Sie stellt das Nicht-Vorhandensein eines Bausteins da und ist vergleichbar mit dem Wert ``null` in anderen Programmiersprachen. Wenn eine beliebige Aktion auf diese Klasse aufgerufen wird, dann passiert einfach nichts. Es wird noch nicht einmal ein Fehler geworfen.

**Objekt**

Ein _Objekt_ ist im Gegensatz zu _Nichts_ etwas, was existiert. Es hat eine eindeutige _ID_, über welches das Objekt identifiziert werden kann. Optional kann es noch einen Namen haben, welcher nicht eindeutig sein muss, sowie eine Liste von Tags, mit denen das Objekt beschrieben werden kann. Wenn das Objekt gelöscht wird, dann geht es eine Hierarchie höher und fällt automatisch in das _Nichts_ zurück.

**Globale Objekte**

Dann gibt es die globalen Objekte: die _Welt_, die _Kamera_ und der _Hintergrund_. Die Welt ist der Bereich in dem gebaut und gespielt werden kann. Sie ist gleichzusetzen mit dem Welt-Editor. Es handelt sich dabei um eine unbegrenzte 2D-Fläche, in denen Bausteine zusammengestellt werden können. Im Create-Modus wird die Welt gebaut und im Play-Modus die Welt gespielt. Die Kamera erhält Aktionen, um den sichtbaren Bereich der Welt während des Spiels zu steuern. Im Create-Modus ist die Kamera frei bewegbar und der Benutzer kann sich über eine konventionelle Maussteuerung (Paning, Zooming) über die Welt bewegen. Im globalen Objekt _Hintergrund_, kann der Nutzer den Hintergrund der Welt einstellen.

**Basis Baustein**

Schließlich gibt es die Klasse _Basis Baustein_, die Elternklasse aller primären Bausteine. Diese enthält Basisfunktionalitäten, die alle Bausteine gemein haben, wie z.B. Bewegung und Rotation. Die primären Bausteine sind die vordefinierten Bausteine wie z.B. Text, Zahl, Boolean, Bild, Musik, Video und Liste, die der Nutzer komponieren kann, um seine eigenen Bausteine zu erstellen. Jede dieser speziellen Bausteine hat bestimmte Aktionen. Der Baustein Musik z.B. hat die Aktion „Play“, um Musik abzuspielen. Ein bedeutender Basis-Baustein ist der abstrakte Baustein __Gruppe__. Diese Gruppe kann entweder eine Liste oder eine Menge sein. Bei einer Liste, spielt die Reihenfolge der Elemente eine Rolle und identische Bausteine können mehrmals hinzugefügt werden. Bei der Menge spielt die Reihenfolge keine Rolle und identische Bausteine existieren nur einmal.

**Eigener Baustein**

Um einen eigenen Baustein zu erstellen, beginnt der Nutzer mit einem Basis-Baustein und fügt in diese weiteren Bausteine und eigene Aktionen hinzu. Eigene Bausteine können dann abgespeichert werden und als Basis für weitere eigene Bausteine verwendet werden.