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

# Ereignisse

## Lebenszyklus-Ereignisse

Zunächst einmal gibt es eine Reihe von Lebenszyklus-Ereignissen, die ausgelöst werden, wenn das Objekt sich in einem bestimmten Zustand befindet. Diese sind vergleichbar mit den Lebenszyklus-Ereignissen bei der Game-Engine Unity oder Lebenzyklus-Ereignisse von Web-Frameworks wie React.

| **Signatur**  |  **Beschreibung** |
|---------------|-------------------|
|Läd|Wird ausgelöst, wenn das Objekt geladen wird.|
|Start|Wird einmal ganz am Anfang des Lebenzyklus ausgeführt.|
|Pause|Wird ausgelöst, wenn das Objekt pausiert wird.|
|Weiter|Wird ausgelöst, wenn die Pause aufgehoben wird.|
|Zerstört|Wird ausgelöst, wenn das Objekt zerstört (gelöscht) wird.|

## Interaktions-Ereignisse

Interaktions-Ereignisse sind Ereignisse, die dadurch ausgelöst werden, dass der Benutzer über Eingaben wie Maus und Tastatur mit dem Objekt interagiert, wie z.B. Klicks oder Drag-And-Drop.

| **Signatur**  |  **Beschreibung** |
|---------------|-------------------|
|Klick          | Wird ausgelöst, wenn das Objekt angeklickt wird. Der Klick wird `gecaptured`. Das bedeutet, dass dadrunterliegende Objekte den Klick nicht mehr erhalten. Dieses Ereignis hat keine Wirkung auf das globale Objekt Kamera.|
|Klick auf Position (Zahl X) (Zahl Y)| Das Gleiche wie das Klick-Ereignis, nur dass noch die relative Position innerhalb des Bausteins mitgegeben wird.|
|Ziehe|Wird ausgelöst, wenn ein Baustein mit der Maus auf gezogen wird (Drag). Sobald es ein Ereignis-Handler für dieses Ereignis gibt, ist der Baustein ziehbar (Drag) und loslassbar (Drop).|
|Losslassen|Wird ausgelöst, wenn der Baustein losgelassen wird.|
|Loslassen in (Baustein



# Globale Objekte

## Welt

Die Welt ist der Baustein, der alle anderen Bausteine enthält. Es handelt sich um eine unendliche 2-dimensionale Fläche und der Benutzer kann über sie navigieren und Elemente platzieren und erstellen.
Eine Welt in Bearbeitung wird auch als Projekt bezeichnet.

**Eigenschaften**

| **Name**     | **Baustein-Typ** | **Beschreibung**          |
|--------------|------------------|---------------------------|
| Name         | Text             | Der Name der Welt         |
| Beschreibung | Text             | Die Beschreibung der Welt |

**Aktionen**

| **Signatur**  |  **Beschreibung** |
|---------------|-------------------|
|lade (Text Welt-ID) -> Welt |Läd eine andere Welt, welche Online gespeichert ist über eine ID. Die derzeitige Welt wird dabei noch ersetzt, sodass noch Informationen von der derzeitigen Welt auf die geladene übertragen werden können.|
|spiele| Versetzt die Welt in den Play-Modus und startet sie von Beginn an.|
|pausiere| Pausiert die Welt im Play-Modus. |
|fortsetzen| Die Welt im Play-Modus wird fortgesetzt. |
|bearbeite| Versetzt die Welt in den Create-Modus. |

**Ereignisse**

| **Signatur**  |  **Beschreibung** |
|---------------|-------------------|
|Läd|Wird ausgeführt, wenn die Welt geladen wird.|
|Start|Wird ausgeführt, wenn die Welt im Play-Modus gestartet wird.|
|Pause|Wird ausgeführt, wenn die Welt im Play-Modus pausiert wird.|
|Weiter|Wird ausgeführt, wenn die Welt vom Play-Modus weitergeführt wird.|
|Bearbeitung|Wird ausgeführt, wenn die Welt in den Create-Modus versetzt wird.|

## Kamera

**Eigenschaften**

| **Name**      | **Baustein-Typ** | **Beschreibung** |
|---------------|------------------|------------------|
|Weite|Zahl|Die Weite des Bildes, das die Kamera erzeugt.|
|Höhe|Zahl|Die Höhe des Bildes, das die Kamera erzeugt.|
|frei|Bool|Ob die Kamera frei bewegbar ist.|
|Vollbildschirm|Bool|Ob die Kamera im Play-Modus in den Vollbildschirm wechselt|

**Aktionen**

| **Signatur**  |  **Beschreibung** |
|---------------|-------------------|
|||

**Ereignisse**

| **Signatur**  |  **Beschreibung** |
|---------------|-------------------|
|||

## Hintergrund


# Primitive Bausteine