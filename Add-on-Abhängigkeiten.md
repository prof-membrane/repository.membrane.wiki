In meinen Add-ons habe ich so viel wie möglich ausgelagert. So teilen sich Add-ons große Teile an Code. Dies macht die Wartung und Verbesserung aller Add-ons um einiges einfacher. Außerdem können neue Add-ons effektiver darauf aufbauen.

# Übersicht der einzelnen Module

## Scripte

lib3sat - Scraper für das Backend der 3sat Mediathek

libArd - Scraper für www.ardmediathek.de (bzw. der App Variante)

libBr - Scraper für die Android App des BR

libSwr - Scraper für die Web-App des SWR

libWdr - Scraper für www1.wdr.de/mediathek/video

libZdf - Scraper für das Backend der ZDF Mediathek

## Sonstige Utilities

libMediathek - Framework, was sich um die Verzeichnisauflistung bei Kodi kümmert

mediathekxmlservice - Framework zur Kommunikation mit xmlservice Interfaces

# Add-ons und deren Abhängigkeiten
## Mediatheken
### 3sat Mediathek 
- lib3sat
- libMediathek
- mediathekxmlservice

### ARD Mediathek
- libArd
- libMediathek

### BR Mediathek
- libBr
- libMediathek

### SWR Mediathek
- libSwr
- libMediathek

### Unithek
- lib3sat
- libArd
- libBr
- libZdf
- libWdr
- libZdf
- libMediathek
- mediathekxmlservice

### WDR Mediathek
- libWdr
- libMediathek

### ZDF Mediathek
- libZdf
- libMediathek
- mediathekxmlservice

## Sonstige Add-ons

### PVR Replay 
- lib3sat
- libArd
- libBr
- libZdf
- libWdr
- libZdf
- libMediathek

### ARD Multicam
- libMediathek

### Olympia Livestreams (nicht mehr aktuell)
- libMediathek

### ZDF MyView
- libMediathek