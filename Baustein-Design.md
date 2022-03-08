Jeder Baustein hat **Eigenschaften**, **Aktionen** und **Ereignisse**.

**Eigenschaften** sind grundlegende Eigenschaften wie z.B. Position und Rotation. Auf diese Eigenschaften existiert im Code lesbarer Zugriff. 

**Aktionen** sind analog zu Methoden, wiederverwendbarer Code, der mit Parameter aufgerufen werden kann. 
Aktionen können z.B. sein, die Eigenschaften zu setzen oder das Auslösen von Berechnungen oder Animationen.
Ereignisse werden durch Benutzerinteraktionen oder durch Nachrichten von anderen Objekten ausgelöst. 

Für **Ereignisse** kann ein Ereignis-Handler geschrieben werden, welcher dann spezifischen Code für ein Ereignis ausführt. Beim Ereignis-Handler können Parameter über das Ereignis mitgesendet werden. Mehrere atomare Ereignisse können miteinander verknüpft werden. Hier spielt Pattern Matching eine wichtige Rolle.

Im folgenden werden die Bausteine designt. Dabei ist zu unterscheiden zwischen **globale Objekte** und **Basis-Bausteine**. Dabei existieren globale Objekte nur einmal, wie z.B. die Welt oder die Kamera. Des weiteren haben globale Objekte andere inhärente Eigenschaften als die Basis-Bausteine. So hat die Welt z.B. keine Position oder Rotation.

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
|fahre fort| Die Welt im Play-Modus wird fortgesetzt. |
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


## Hintergrund


# Primitive Bausteine