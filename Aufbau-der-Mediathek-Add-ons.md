#Look and Feel

Die einzelnen Mediatheken haben unterschiedliche Eigenheiten. Dies hat Auswirkungen auf die jeweiligen Add-ons. Damit alle Add-ons von der Bedienung her möglichst gleich aussehen, sind die Inhalte des Hauptmenüs angeglichen. Ein typisches Menü sollte so aussehen:

- Neue Videos
- Meistgesehene Videos
- Sendungen A-Z
- Sendungen nach Datum
- Rubriken
- Themen
- Suche

Gerade kleinere Mediatheken haben nur eine eingeschränkte Auswahl. Oft fehlen dadurch die Rubriken/Themen. Unter Umständen gibt es zusätzliche Untermenüs/Specials, die wirklich einen Mehrwert bilden (z.B. "Olympische Spiele).

Evntl. kommt noch der Unterpunkt "Tipps der Redaktion" hinzu. 

#APIs/Quellen
Für alle Mediatheken versuche ich immer ein API zu finden. Dieses bietet mir oft viel mehr Informationen, längere Verzeichnisse mit mehr Einträgen, fehlerarmes Bearbeiten der Daten und Langzeitstabilität. 

##Die verschiedenen Interfaces

###Html
Html zu parsen ist die schlechteste Art, an Informationen zu kommen. Oft lassen kleinere Änderungen an der Webseite das Add-on komplett ausfallen.

###Json
Json Schnittstellen lassen sich am besten bearbeiten. Es ist wie gemacht für Python. Informationen lassen sich direkt verarbeiten und Änderungen wie zusätzliche Informationen haben oft keine Auswirkungen auf die Funktion

###Rss
Rss ist quasi eine Unterkategorie von XML. Änderungen gibt es praktisch keine, da man nicht vom Standard abweichen kann. Allerdings ist hier oft keine "Weitere Seite" Funktion möglich.

###XML
Nicht so toll wie Json, aber immer noch ok. Oft sind mehr Informationen zu bekommen als über Html. Änderungen führen nicht zwangsläufig zu Fehlern.

##Schnittstellen der Mediathek Add-ons

###3sat Mediathek
Die 3sat Mediathek hat ein verstecktes XML Interface, welches sich dem des ZDF gleicht. Auf der Webseite wird es nur teilweise genutzt, das Add-on kann aber das volle Potential ausschöpfen. Einziger Nachteil: der Plot ist auf einen kürzeren Text beschränkt.

###ARD Mediathek
Das Add-on selbst ist eine Mischung aus Webinterface, versteckten RSS Quellen, alten XML Interface und Android App Json API. Leider kann ich daraus noch kein komplett zufriedenstellendes Add-on zusammenbauen. Es wird also noch länger eine Baustelle bleiben.

###BR Mediathek
Hier kann ich auf ein ganz kompfortables Json Interface der Android App zugreifen. Dabei gibt es nur kleinere Kritikpunkte, die nicht großartig stören.

###Das Erste Mediathek
Auch hier nehme ich das Json Interface der App. Hier läuft nicht alles optimal, hier muss ich noch testen.

###Funk Mediathek
Hier parse ich die Webseite. Das ist fehleranfällig und ohne viel Infos. Die Android App nimmt https und nutzt ein Tokensystem, welches es mir nicht so einfach erlaubt, dieses Interface zu nutzen. 

###MDR Mediathek
Hier nutze ich hauptsächlich ein XML Interface. Dieses ist schwer zu parsen, aber immer noch besser als die Webseite. Allen Anschein nach komme ich aber nicht herum, auch diese zu nutzen.

###Phoenix Mediathek
Kleines Json Interface der Android App. Teilweise wird vom XML Interface nach Art der ZDF Mediathek gebrauch gemacht.

###SR Mediathek
Hier gibt es ein Json Interface der HbbTV Mediathek. Für den Spartensender absolut ausreichend. Leider sind die Suchergebnisse auf 60 Einträge beschränkt und es gibt keine Suche.

###SWR Mediathek
Hier gibt es eine schlanke Webseite für die Android App. Den Plot kann ich leider nicht mit abrufen, dafür ist der Rest spitze.

###WDR Mediathek
Bei dieser Webseite habe ich auch ein verstecktes XML Interface gefunden. Dieses lässt sich einfach parsen und hat einige Details

###ZDF Mediathek
Das Add-on nutzt das selbe Interface wie die Flash Seite. Hier gibt es viele Infos, das parsen ist einfach.