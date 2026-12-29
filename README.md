# GIS
## Einheit 1
### Einführung in QGIS
Übung1
![enter image description here](https://raw.githubusercontent.com/HerrQuaker/GIS/refs/heads/main/MSS_2025.png)
**Beschreibung:** Hier wurden Lebensweltlich orientierte Räume (LOR), welche kleinere Gebietseinheiten in Berlin darstellen, anhand dem Status-Index des Monitorings Soziale Stadtentwicklung (MSS) in vier Kategorien (hoch, mittel, niedrig, sehr niedrig) eingeteilt. Dieser Index basiert auf sozialen Faktoren wie Einkommen, Arbeitslosigkeit und Kinderarmut. Die Kategorien sind farblich (grün bis orange) dargestellt, unbewohnte Flächen grau.

### Datenklassifikation
Übung 2![enter image description here](https://raw.githubusercontent.com/HerrQuaker/GIS/refs/heads/main/Berlin_LOR_bev19.png)
**Beschreibung:** Hier wurden die Einwohnerzahlen von 2019 den oben erläuterten LOR-Planungsräumen zugeordnet. Die erste Karte zeigt die Gesamtbevölkerung, die anderen drei die Bevölkerungsdichte (Einwohner pro km²). Dazu wurde mit dem Feldrechner die Flächeninhalte der verschiedenen Räume berechnet.  Die Daten wurden  in unterschiedliche Klassen (Jenks, Quantlien, gleiche Intervalle) eingeteilt, wodurch sich die Karten in ihrer Darstellung unterscheiden, da sich die Grenze der jeweilig eingefärbten Bereiche verschiebt. Es wird also ersichtlich, dass man sehr unterschiedliche Botschaften erzeugen kann, je nachdem, wie man etwas visuell darstellt.

### Standortanalyse
**Gut geeignete Standorte für einen selbstorganisierten Stadtteilladen in Berlin-Spandau**
![enter image description here](https://raw.githubusercontent.com/HerrQuaker/GIS/refs/heads/main/Stadtteilladen.png)

Potenzielle Standorte für einen selbstorganisierten Stadtteilladen in Berlin-Spandau anhand folgenden Kriterien:


1.  Soziale Benachteiligung: MSS-Statusindex (SK) niedrig oder sehr niedrig - maximal 500 m Entfernung (Quelle: Berlin Open Data; Datensatz: Monitoring Soziale Stadtentwicklung (MSS) 2025 – WFS; https://daten.berlin.de/datensaetze/monitoring-soziale-stadtentwicklung-mss-2025-wfs-67692212)
    
3.  Gute Erreichbarkeit: Maximal 400 m Entfernung zu einer Haltestelle (Quelle: Berlin Open Data; Datensatz: VBB-Fahrplandaten via GTFS; https://daten.berlin.de/datensaetze/vbb-fahrplandaten-via-gtfs)
    
4.  Stadtteilzentren mindestens 1.000 m entfernt (Quelle: Berlin.de; Datensatz: Liste aller Stadtteilzentren; https://www.berlin.de/sen/soziales/buergerschaftliches-engagement/stadtteilzentren/projektuebersicht/projektliste/?q=&bezirk%5B%5D=--+Alles+--&q_geo=&q_radius=100000&einrichtungsart%5B%5D=--+Alles+--&angebot%5B%5D=--+Alles+--&ipp=100#searchresults).
    
5.  Jugendfreizeiteinrichtungen mindestens 800 m entfernt (Quelle: GDI Berlin; Datensatz: Jugendfreizeiteinrichtungen; https://gdi.berlin.de/geonetwork/srv/ger/catalog.search#/metadata/66acf6d2-5180-4668-96e3-caf7c65d60cd).
    
6.  Lage in einem dicht besiedelten Gebiet mit mindestens 5.000 Einwohner:innen/km² (Quelle: Berlin Open Data; Datensatz: Einwohnerdichte 2025 (Umweltatlas) – WFS; https://daten.berlin.de/datensaetze/einwohnerdichte-2025-umweltatlas-wfs-b2654f6b).
    
7.  Innerhalb des Bezirk Berlin-Spandau (Quelle: Berlin Open Data; ALKIS Berlin Bezirke - WFS; https://daten.berlin.de/datensaetze/alkis-berlin-bezirke-wfs-ced31d7d).
