# Vererbungshierarchie

Obwohl Zaubercode im Code keine direkte Vererbung unterstützt, gibt es eine kurze Vererbungshierarchie, die hier in einem Klassendiagramm dargestellt und erläutert wird.
Die Vererbungshierarchie ist in folgender Abbildung dargestellt:

![Vererbungshierarchie](https://user-images.githubusercontent.com/33400080/157009238-983ef5bd-6e75-4276-bcd7-d341f7045b52.svg)

### Nichts

Alle Klassen erben von der Klasse „Nichts“. Diese Klasse kann absolut nichts. Sie stellt das nicht Vorhandensein eines Bausteins da und ist vergleichbar mit dem Wert „null“ in anderen Programmiersprachen. Wenn eine beliebige Aktion auf diese Klasse aufgerufen wird, dann passiert einfach nichts. Es wird noch nicht einmal ein Fehler geworfen.

### Globale Objekte

Dann gibt es die globalen Objekte: die Welt, die Kamera und der Hintergrund. Die Welt ist der Bereich in dem gebaut und gespielt werden kann. Sie ist gleichzusetzen mit dem Welt-Editor. Es handelt sich dabei um eine unbegrenzte 2D-Fläche, in denen Bausteine zusammengestellt werden können. Im Create-Modus wird die Welt gebaut und im Play-Modus die Welt gespielt. Die Kamera erhält Aktionen, um den sichtbaren Bereich der Welt während des Spiels zu steuern. Im Create-Modus ist die Kamera frei bewegbar und der Benutzer kann sich über eine konventionelle Maussteuerung (Paning, Zooming) über die Welt bewegen. Im globalen Objekt Hintergrund, kann der Nutzer den Hintergrund der Welt einstellen.

### Baustein
Schließlich gibt es die Klasse „Baustein“, die Elternklasse aller primären Bausteine. Diese enthält Basisfunktionalitäten, die alle Bausteine gemein haben, wie z.B. Bewegung und Rotation. Die primären Bausteine sind die vordefinierten Bausteine wie z.B. Text, Zahl, Boolean, Bild, Musik, Video und Liste, die der Nutzer komponieren kann, um seine eigenen Bausteine zu erstellen. Jede dieser speziellen Bausteine hat bestimmte Aktionen. Der Baustein Musik z.B. hat die Aktion „Play“, um die Musik abzuspielen. 

### Eigene Bausteine
Um einen eigenen Baustein zu erstellen, beginnt der Nutzer mit einem primären Baustein und fügt in diese weiteren Bausteine und eigene Aktionen hinzu. Eigene Bausteine können dann abgespeichert werden und als Basis für weitere eigene Bausteine verwendet werden.