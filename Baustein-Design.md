Jeder Baustein hat **Eigenschaften**, **Aktionen** und **Ereignisse**.

**Eigenschaften** sind grundlegende Eigenschaften wie z.B. Position und Rotation. Auf diese Eigenschaften existiert im Code lesbarer Zugriff. 

**Aktionen** sind analog zu Methoden, wiederverwendbarer Code, der mit Parameter aufgerufen werden kann. 
Aktionen können z.B. sein, die Eigenschaften zu setzen oder das Auslösen von Berechnungen oder Animationen.
Ereignisse werden durch Benutzerinteraktionen oder durch Nachrichten von anderen Objekten ausgelöst. 

Für **Ereignisse** kann ein Ereignis-Handler geschrieben werden, welcher dann spezifischen Code für ein Ereignis ausführt. Beim Ereignis-Handler können Parameter über das Ereignis mitgesendet werden. Mehrere atomare Ereignisse können miteinander verknüpft werden. Hier spielt Pattern Matching eine wichtige Rolle.

Im folgenden werden die Bausteine designt. Dabei ist zu unterscheiden zwischen **globale Objekte** und **Basis-Bausteine**. Dabei existieren globale Objekte nur einmal, wie z.B. die Welt oder die Kamera. Des weiteren haben globale Objekte andere inhärente Eigenschaften als die Basis-Bausteine. So hat die Welt z.B. keine Position oder Rotation. Zudem gibt es eine Menge von Ereignissen, die für jedes Objekt, egal ob es globales Objekt oder ein Basis-Baustein ist, definiert werden können. Diese werden zunächst definiert. Dann folgt die Beschreibung der globalen Objekte und der Basis-Bausteine.

_Template zum Kopieren_

**Eigenschaften**

| **Name**      | **Baustein-Typ** | **Beschreibung** |
|---------------|------------------|------------------|
||||

**Aktionen**

| **Signatur**  |  **Beschreibung** |
|---------------|-------------------|
|||

**Ereignisse**

| **Signatur**  |  **Beschreibung** |
|---------------|-------------------|
|||

# Objekt
Das Objekt ist nach _Nichts_ die zweithöchste Klasse der Vererbungshierarchie. Die Eigenschaften, Aktionen und Ereignisse sind somit für alle Objekte verfügbar.

**Eigenschaften**

| **Name**      | **Baustein-Typ** | **Beschreibung** |
|---------------|------------------|------------------|
|ID|`Text`|Eine eindeutige Identifikation für dieses Objekt.|
|Name|`Text`|Ein optionaler Name für das Objekt.|
|Tags|`Menge<Text>`|Tags für dieses Objekt.|

**Aktionen**

| **Signatur**  |  **Beschreibung** |
|---------------|-------------------|
|lade|Läd das Objekt aus der Datenbank, was evtl. Zeit in Anspruch nimmt. Ist das Objekt einmal geladen, kann es direkt angezeigt werden.|
|starte|Startet das Objekt im Play-Modus.|
|pausiere|Pausiert das Objekt im Play-Modus.|
|fortsetzen|Die Pause wird beendet und das Objekt wird im Play-Modus fortgesetzt.|
|zerstöre|Das Objekt wird zerstört (gelöscht).|
|bearbeite| Das Objekt wird in den Edit-Modus gesetzt. Dies kann nur ausgeführt werden, wenn sich der Container auch im Edit-Modus befindet.|

**Ereignisse**

**Lebenszyklus-Ereignisse**

Zunächst einmal gibt es eine Reihe von Lebenszyklus-Ereignissen, die ausgelöst werden, wenn das Objekt sich in einem bestimmten Zustand befindet. Diese sind vergleichbar mit den Lebenszyklus-Ereignissen bei der Game-Engine Unity oder Lebenzyklus-Ereignisse von Web-Frameworks wie React.

| **Signatur**  |  **Beschreibung** |
|---------------|-------------------|
|Lädt|Wird ausgelöst, wenn das Objekt geladen wird.|
|Start|Wird einmal ganz am Anfang des Lebenzyklus ausgeführt.|
|Pause|Wird ausgelöst, wenn das Objekt pausiert wird.|
|Weiter|Wird ausgelöst, wenn die Pause aufgehoben wird.|
|Zerstört|Wird ausgelöst, wenn das Objekt zerstört (gelöscht) wird.|
|Bearbeite|Wird ausgelöst, wenn das Objekt in den Bearbeite-Modus gesetzt wird.|

**Interaktions-Ereignisse**

Interaktions-Ereignisse sind Ereignisse, die dadurch ausgelöst werden, dass der Benutzer über Eingaben wie Maus und Tastatur mit dem Objekt interagiert.

| **Signatur**  |  **Beschreibung** |
|---------------|-------------------|
|Klick          | Wird ausgelöst, wenn das Objekt angeklickt wird. Der Klick wird `gecaptured`. Das bedeutet, dass dadrunterliegende Objekte den Klick nicht mehr erhalten. Dieses Ereignis hat keine Wirkung auf das globale Objekt Kamera.|
|Klick auf Position (`Zahl` X) (`Zahl` Y)| Das Gleiche wie das Klick-Ereignis, nur dass noch die relative Position innerhalb des Bausteins mitgegeben wird.

# Globale Objekte

## Welt

Die Welt ist der Baustein, der alle anderen Bausteine enthält. Es handelt sich um eine unendliche 2-dimensionale Fläche und der Benutzer kann über sie navigieren und Elemente platzieren und erstellen.
Eine Welt in Bearbeitung wird auch als Projekt bezeichnet.

**Eigenschaften**

| **Name**     | **Baustein-Typ** | **Beschreibung**          |
|--------------|------------------|---------------------------|
| `Beschreibung` | Text           | Die Beschreibung der Welt |

**Aktionen**

| **Signatur**  |  **Beschreibung** |
|---------------|-------------------|
|lade Welt (`Text` ID) -> `Welt` |Läd eine andere Welt, welche Online gespeichert ist über eine ID. Die derzeitige Welt wird dabei noch nicht ersetzt, sodass noch Informationen von der derzeitigen Welt auf die geladene übertragen werden können. Wenn eine andere Welt geladen wird, dann wird automatisch eine Ladebildschirm angezeigt der andauert, bis die andere Welt geladen wurden ist.|

**Ereignisse**

## Kamera

**Eigenschaften**

| **Name**      | **Baustein-Typ** | **Beschreibung** |
|---------------|------------------|------------------|
|X|`Zahl`|Die X-Position der Kamera.|
|Y|`Zahl`|Die Y-Position der Kamera.|
|Zoom|`Zahl`|Der Zoom der Kamera.|
|Weite|`Zahl`|Die Weite des Bildes, das die Kamera erzeugt.|
|Höhe|`Zahl`|Die Höhe des Bildes, das die Kamera erzeugt.|
|frei|`Bool`|Ob die Kamera frei bewegbar ist.|
|Vollbildschirm|`Bool`|Ob die Kamera im Play-Modus in den Vollbildschirm wechselt.|
|Geschwindigkeit|`Zahl`|Die Geschwindigkeit der Kamera.|
|Beschleunigung|`Zahl`|Wie schnell die Kamera bei Bewegung auf die Geschwindigkeit beschleunigt/entschleunigt.|

**Aktionen**

| **Signatur**  |  **Beschreibung** |
|---------------|-------------------|
|setze X auf (`Zahl` X) | Setzt die X-Position der Kamera|
|setze Y auf (`Zahl` Y) | Setzt die Y-Position der Kamera|
|setze Position auf (`Zahl` X) (`Zahl` Y) | Setzt die Position der Kamera|
|setze Zoom auf (`Zahl` Z) | Setzt den Zoom der Kamera|
|setze Position auf (`Zahl` X) (`Zahl` Y) (`Zahl` Z)| Setzt die Position der Kamera mit dem Zoom-Level|
|setze Weite auf (`Zahl` W) | Setzt die Weite des Bildes, das die Kamera erzeugt.|
|setze Höhe auf (`Zahl` H) | Setzt die Höhe des Bildes, das die Kamera erzeugt.|
|setze Frei auf (`Bool` F)| Setzt ob die Kamera, frei bewegbar ist oder nicht.|
|setze Vollbildschirm auf (`Bool` V)|Setzt ob die Kamera im Play-Modus in den Vollbildschirm wechselt.|
|setze Geschwindigkeit auf (`Zahl` G)|Setzt die Geschwindigkeit der Kamera.|
|setze Beschleunigung auf (`Zahl` B)|Setzt die Beschleunigung der Kamera.|
|bewege zu Position (`Zahl` X) (`Zahl` Y)| Bewegt die Kamera zur Position. Das Zoom-Level bleibt gleich.|
|zoome auf (`Zahl` Z)| Die Kamera stellt ihren Zoom auf das ausgewählte Zoom-Level ein.|
|bewege zu Position (`Zahl` X) (`Zahl` Y) (`Zahl` Z)|Bewegt die Kamera mit Zoom-Level zur Position.|
|bewege zu Baustein (`<Baustein>` B)| Bewegt die Kamera zum Baustein. Das Zoom-Level bleibt gleich.|
|zentriere auf (`<Baustein>` B)| Zentriert die Kamera auf den Baustein.|
|zoome auf (`<Baustein>` B)|Zoomt auf den Baustein, sodass er den ganzen Sichtbereich der Kamera abdeckt
|folge (`<Baustein>` B)| Dem Baustein wird gefolgt, sodass dieser durchgehend zentriert wird.|

**Ereignisse**

| **Signatur**  |  **Beschreibung** |
|---------------|-------------------|
|Bewegt zu Position (`Zahl` X)(`Zahl` Y)|Wird ausgelöst, wenn die Kamera die ausgewählte Position erreicht.|
|Bewegt zu Position (`Zahl` X)(`Zahl` Y)(`Zahl` Z)|Wird ausgelöst, wenn die Kamera die ausgewählte Position und den Zoom erreicht.|

## Hintergrund
**Eigenschaften**

| **Name**      | **Baustein-Typ** | **Beschreibung** |
|---------------|------------------|------------------|
|Farbe|`Farbe`|Die Hintergrundfarbe|
|Bild|`Bild`|Ein optionales Hintergrundbild|
|WiederholungX|`Bool`|Ob das Bild horizontal wiederholt wird.|
|WiederholungY|`Bool`|Ob das Bild vertikal wiederholt wird.|
|SpiegelungX|`Bool`|Ob das Bild horizontal gespiegelt wird.|
|SpiegelungY|`Bool`|Ob das Bild vertikal gespiegelt wird.|

**Aktionen**

| **Signatur**  |  **Beschreibung** |
|---------------|-------------------|
|setze Farbe auf (`Farbe` F)|Setzt die Farbe des Hintergrunds.|
|setze Bild auf (`Bild` B)|Setzt das Hintergrundbild.|
|setze seitliche Wiederholung auf (`Bool` B)|Setzt, ob das Bild horizontal wiederholt wird.|
|setze seitliche Wiederholung auf (`Bool` B)|Setzt, ob das Bild vertikal wiederholt wird.|

**Ereignisse**

| **Signatur**  |  **Beschreibung** |
|---------------|-------------------|
|||


# Basis Bausteine