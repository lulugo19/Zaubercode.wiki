### Textbasierte Programmierung
Der Code wird in Schriftzeichen geschrieben und nicht in Blöcken, die aneinandergehängt werden. Textbasierte Programmierung ermöglicht mehr Flexibilität beim Ausdruck, einen einfacheren Lesefluss, und ein einfaches Kopieren und Teilen von Programmen.

### Visuell und 2D-Grafiken
Hierbei geht es nicht darum, dass der Code in Blöcken visuell dargestellt wird, sondern darum, dass es ein grafisches mit Bildern arbeitendes Interface gibt, welches mit dem textbasierten Code-Editor gekoppelt ist. Es werden 2D-Grafiken verwendet, da 2D weniger komplex als 3D ist.

### Objektorientiert
Zaubercode ist objektorientiert. Ein Objekt besteht aus der Komposition von weiteren Objekten. Jedes Objekt hat Aktionen (Methoden), die Aktionen auf dem Objekt und dessen Teile ausführen. Dies ist Code, der unter einem Namen abgespeichert ist und Parameter haben kann, welche immer wieder verwendet werden können. Diese Kapselung von Aktionen und Daten (weiteren Objekten) wird auch als Datenkapselung (Encapsulation) bezeichnet. 

### Verzicht auf Vererbung
Es wird auf Vererbung verzichtet, da diese leichten Fehler in ein Programm einführen kann. Jedes Objekt existiert nur einmal. Wird dieses Objekt geklont, dann existiert es zunächst einmal als Klon und der Code zwischen den Klonen wird geteilt und Eigenschaften können zwischen den Klonen variieren. Es kann jedoch auch ein neues Objekt aus einem vorhandenen Objekt erstellt werden, wobei die Änderung des Codes des einen Objekts, nicht das Neue betrifft. Statt Vererbung wird Komposition verwendet, sodass Funktionalitäten von existierenden Objekten entweder als Teil auf ein Objekt übertragen wird oder ein existierendes Objekt durch weitere Objekte und Code erweitert wird.

### Transparenz
Um die Komplexität zu verwalten, werden in der Objektorientierung im Zusammhang mit Datenkapselung oft Informationen versteckt. So gibt es in Sprachen wie Java die Zugriffsmodifzierer `public`, `private`, `protected`, die angeben ob auf ein Feld oder eine Methode zugegriffen werden kann.

Zaubercode hält es da anders und gibt die Code-Strukturen so transparent wie möglich wieder, sodass auf innere und verschachtelte Objekte und Aktionen zugegriffen werden kann. Es gibt mehrere Gründe für diese Entscheidung. Zunächst einmal wird dadurch die Komplexität der Sprache verringert und sie somit anfängertauglicher gemacht. Warum sollten Anfänger, die noch nie gecodet haben, sich darum kümmern, ob auf ein Objekt zugegriffen werden kann oder nicht? Zum anderen läd diese Entscheidung zum Experimentieren ein. Fremde Objekte können problemlos durchleuchtet und das Zusammenspiel der Teile verstanden werden. Es geht auch darum, dass Anfänger mit Komplexität Erfahrung machen und eigene Herangehensweisen finden, mit diesen umzugehen und nicht von vorne rein etablierte Lösungen adaptieren müssen. So können Anfänger eigene Codestrukturen oder Namenskonventionen finden, um äußere Informationen von internen Informationen abzugrenzen.

### Nachrichten
Um eine große Interaktivtät zwischen Objekten zu ermöglichen, gibt es Nachrichten. Dabei können beliebige Nachrichten von Objekten entweder an alle Objekte (Broadcast) oder an bestimmte Objekte (Unicast) ausgesendet werden. Andere Objekte können bestimmte Nachrichten dann über Ereignisse empfangen und somit auf sie reagieren.

### Ereignisse
Benutzerinteraktionen wie Klicks, Tastendrücke