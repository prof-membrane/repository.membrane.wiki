# Untertitel
Durch mein Mini-Framework libMediathek ist es nun sehr einfach, Untertitel in den Add-ons zu unterstützen. Momentan kann man so SRT, TTML und WEBVTT Untertitel abspielen, VTT wird noch folgen.

## Untertitelarten
### SRT
Dieses Format wird von Kodi direkt unterstützt. Alle anderen Arten werden in dieses Fortmat umgewandelt, damit Kodi die Untertitel anzeigen kann.

Diese Untertielart wird von den öffentlich rechtlichen Sendern ohne Farbinformationen ausgeliefert.

### VTT
VTT ist eine Variante von SRT. Trotzdem muss es zu SRT umgewandelt werden, damit Kodi diese Form versteht. Das Format kann Farbinformationen liefern.

### WEBVTT
Fast wie VTT, allerdings mit kleineren Unterschieden.

### TTML
TTML ist ein XML basiertes Format. Die Umwandlung ist etwas komplexer und könnte zu Fehlern führen (ich nehme gerne Bugreports entgegen). Auch hier gibt es Farbinformationen.

### JSON
Die ARD Mediathek bietet die Untertitel in einem eigenen JSON Format an, was eigentlich für HbbTV gedacht ist. Die Konvertierung zu SRT ist wesentlich robuster. Leider werden nicht alle Untertitel in diesem Format ausgeliefert.


## Bereits unterstützte Mediatheken
| Mediathek | Status | Untertitelart |
| --- | --- | --- |
| 3sat | - | n.V. |
| ARD | &#10003; | JSON,TTML* |
| BR | &#10003; | TTML* |
| Das Erste | &#10003; | SRT,VTT* |
| Funk | &#10003; | SRT |
| HR | &#10003; | TTML* |
| MDR | &#10003; | TTML* |
| NDR | &#10003; | TTML* |
| Phoenix | - | n.V. |
| SR | - | n.V. |
| SWR | &#10003; | TTML* |
| WDR | &#10003; | TTML*,VTT,SRT |
| ZDF | &#10003; | TTML*,WEBVTT |

*unterstützt farbige Markierungen der Untertitel

# Videos für Seh- und Hörbehinderte
Die Mediatheken bieten teilweise Videos für Seh-/Hörbehinderte an. In zukünftigen Add-ons werden diese Videos nur angezeigt werden, wenn die entsprechende Add-on Einstellung gesetzt wurde. Diese Videos werden außerdem entsprechend markiert werden.