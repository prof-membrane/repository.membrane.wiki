Die verschiedenen Scraper (z.B. libdaserste) meiner Add-ons bedienen sich an verschiedensten Quellen. Oft stehen bei den Sendeanstalten mehrere APIs zur Auswahl. Für ein Add-on wird in der Regel die Quelle genommen, die möglichst alle Informationen liefert. Dies umfasst:
- vollständige Videolisten
- Metadaten (Plot, Laufzeit, ...)
- bestmögliche Videoauflösung
- saubere Datensätze
- möglichst viele Videos pro Seitenaufruf

Die Scraper bedienen sich teilweise bei mehreren Schnittstellen.

# Schnittstellen

## HTML
Fast jede Quelle gibt es als klassische HTML Webseite. Teilweise sind auch Android Apps einfach nur verpackte Webseiten. Ca. 50% aller HbbTV Webseiten liefern ihre Daten so aus. Oftmals gibt es hier weniger Metadaten wie Plot oder auch Thumbnails. Diese Schnittstelle ist durch Veränderung der Seitenstruktur äußerst fehleranfällig.

## JSON
Fast alle Android Apps nutzen ein JSON Interface. Dies lässt sich wunderbar in Kodi einbauen, ist sehr robust und bringt oft auch Metadaten mit, die von den Apps selbst nicht angezeigt werden. 

## RSS
Einige Seiten liefern ihre Inhalte auch per RSS aus. Dies kann teilweise für Add-ons genutzt werden.

## XML
XML verschwindet immer mehr. Diese Interfaces sind in der Regel sehr informationshaltig und robust, sodass sie auch jetzt noch zum Einsatz kommen.

# Genutze APIs

| Sender | HTML | JSON | RSS | XML | Von Scraper genutzt |
| --- | --- | --- | --- | --- | --- |
| 3sat | w | - | w | v | XML (versteckt) |
| ARD | w,h | a | w | - | JSON, RSS |
| BR | w,h | a | - | - | JSON |
| Das Erste | w | a,h | - | - | JSON (App) |
| HR | w | h | - | - | JSON |
| KiKa | w | h | - | w | JSON, XML |
| HR | w | h | - | - | JSON |
| HR | w | h | - | - | JSON |
| HR | w | h | - | - | JSON |
| HR | w | h | - | - | JSON |

Legende:

w: auf Webseite genutzt

v: versteckt

h: Hbbtv

a: App