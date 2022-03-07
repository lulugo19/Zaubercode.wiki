# Vererbungshierarchie



# Baustein Design

Jeder Baustein hat **Eigenschaften**, **Aktionen** und **Ereignisse**.

**Eigenschaften** sind grundlegende Eigenschaften wie z.B. Position und Rotation. Auf diese Eigenschaften existiert im Code lesbarer Zugriff. 

**Aktionen** sind analog zu Methoden, wiederverwendbarer Code, der mit Parameter aufgerufen werden kann. 
Aktionen können z.B. sein, die Eigenschaften zu setzen oder das Auslösen von Berechnungen oder Animationen.
Ereignisse werden durch Benutzerinteraktionen oder durch Nachrichten von anderen Objekten ausgelöst. 

Für **Ereignisse** kann ein Ereignis-Handler geschrieben werden, welcher dann spezifischen Code für ein Ereignis ausführt. Beim Ereignis-Handler können Parameter über das Ereignis mitgesendet werden. Mehrere atomare Ereignisse können miteinander verknüpft werden. Hier spielt Pattern Matching eine wichtige Rolle.

Im folgenden werden die Bausteine designt, die anfangs schon existieren und mit denen der Benutzer seine eigenen Bausteine erstellen kann. Dabei ist zu unterscheiden zwischen **Globale Objekte** und **Primitive Bausteine**. Dabei sind Globale Objekte, spezielle Bausteine wie Welt, Kamera und Hintergrund, die nur einmal existieren. Des weiteren haben globale Objekte andere inhärente Eigenschaften als die . So hat die Welt z.B. keine Position oder Rotation.

## Globale Objekte

### Welt

Die Welt ist der Baustein, der alle anderen Bausteine enthält. Es handelt sich um eine unendliche 2-dimensionale Fläche und der Benutzer kann über sie navigieren und Elemente platzieren und erstellen.
Eine Welt in Bearbeitung wird auch als Projekt bezeichnet.

Eigenschaften
| **Name**     | **Baustein-Typ** |      **Beschreibung**     |
|--------------|------------------|:-------------------------:|
| Name         | Text             | Der Name der Welt         |
| Beschreibung | Text             | Die Beschreibung der Welt |



### Kamera

### Hintergrund


## Primitive Bausteine


