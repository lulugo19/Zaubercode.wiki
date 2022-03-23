Beim Bouncing-Ball prallt ein Ball an den Rändern der Oberfläche ab:

![bouncing-ball](https://user-images.githubusercontent.com/33400080/159651188-203b767f-3d3a-42b3-ad01-588ced95c68d.gif)

1. Zuerst wird ein Baustein des Typs `Bild` von dem *Baustein-Panel* in den *Welt-Editor* gezogen. Es erscheint dann ein Dialogfenster mit folgenden Auswahlmöglichkeiten:
- Bild von Datei importieren
- Bild aus Bildsammlung auswählen
- Bild im Zeichen-Editor selbst zeichnen
- von Hand gemaltes Bild einscannen

2. Der Nutzer erstellt über die Möglichkeiten das Bild eines Balls. Die Szene sieht dann folgendermaßen aus (vorläufiges Bild von Scratch):

![bb-view](https://user-images.githubusercontent.com/33400080/159644255-b9d5a50a-38f0-4aa3-b58e-b34e4da5ddb7.png)

3. Der Nutzer positioniert, skaliert und rotiert den Ball wie gewünscht im Welt-Editor. Die Position, Rotation und Größe wird im *Objekt-Explorer* angezeigt.

4. Nun wählt der Nutzer den Ball aus und schreibt folgenden Code in den Aktions-Editor:

```
pralle ab:
    § Initialisiere die Geschwindigkeiten des Balls $
    Zahl vx <- 10;
    Zahl vy <- 10;
    []:
        Zahl hw <- Weite / 2;
        ? X - hw < 0 | X + hw > Kamera->Weite: 
            vx <- -vx;
            
            §Setze Ball zurück, sodass er nicht stecken bleibt§
            ? X - hw < 0: setze X auf (hw)!
            ? X + hw > Kamera->Weite: setze X auf (Kamera->Weite - hw)!
        .
        Zahl hh <- Höhe / 2;
        ? Y - hh < 0 | X + hh > Kamera->Höhe:
            vy <- -vy;
            
            §Setze Ball zurück, sodass er nicht stecken bleibt§
            ? Y - hh < 0: setze X auf (hh)!
            ? Y + hh > Kamera->Höhe: setze Y auf (Kamera->Höhe - hh)!
        .
        ändere X um (vx)!
        ändere Y um (vy)!
    .
.
```
Dieser Code sorgt dafür, dass der Ball an den Rändern abprallt. Bedingung ist, dass die Kamera auf der Position `(0, 0)` ist.

5. Damit dieser Code ausgeführt wird, muss die Aktion noch gestartet werden und folgender Code muss in den Ereignis-Editor geschrieben werden:

```
Start:
    pralle ab!
.
```

