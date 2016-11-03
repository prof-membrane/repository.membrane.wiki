Die libMediathek2 ist ein kleines Script, welches die Kodi Python-Schnittstelle abstrahiert. Da hat eine Reihe von Vorteilen gegenüber von dem direkten Ansprechen der xbmc* Module:
- Einheitliche Schnittstelle
- Code kann von anderen Add-ons angesprochen werden
- Keine Abhängigkeit von xbmc* Modulen
- Code kann extern getestet werden
- Code kann als Scraper (wie z.B. MediathekView) verwendet werden
- Änderungen der Webseiten können automatisch per Cronjob überwacht werden
- Redundanzen bei dem managen der listitems werden vermieden (kürzere Entwicklungsdauer)

Früher hatte ich ein riesiges Template um ein Add-on zu schreiben. Eine Verbesserung musste immer mühsam auf andere Add-ons portiert werden. Jetzt kann ich in kürzester Zeit Add-ons schreiben und brauche keine großen Teile an Code zu kopieren.

# Funktionen der libMediathek2
## libMediathek2.addEntries(l)
Dies ist die Kernfunktion der libMediathek2. Sie erwartet eine Liste mit Dicts mit Keys/Values für Audio/Videodateien bzw. Verzeichnissen. Alle Keys ohne '_' am Anfang gehen ohne Weiteres mit Url-encoding in das "plugin://" Protokoll. Verschiedene Schlüsselwörter haben dabei spezielle Bedeutungen, um das Auftreten der einzelnen Einträge zu bestimmen.

###Spezielle Schlüsselwörter

| Key | Value | Eigenschaft |
| --- | --- | --- |
| fanart | http:// | URL zur Fanart |
| name | Name | Name des Videos |
| thumb | http:// | URL zum Thumbnail |
| tvshowtitle | Name Show | Name der TV Show |
| type | video | Typ des Eintrages (mögliche Werte: video, dir) |
| episode | 1 | Episodennummer |
| season | 2 | Stafelnummer |

### Beispiele

Schaut euch einfach mal das Phoenix Add-on an (https://github.com/prof-membrane/plugin.video.phoenixmediathek/blob/master/default.py). Dieses Add-on kommuniziert über die libMediathek mit Kodi.