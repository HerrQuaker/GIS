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

Ziel der Standortanalyse ist es, potenzielle Standorte für einen selbstorganisierten Stadtteilladen in Berlin-Spandau zu identifizieren.

Folgende Kriterien wurden gewählt:

1.  **Soziale Benachteiligung:** MSS-Statusindex (SK) niedrig oder sehr niedrig - maximal 500 m Entfernung (Senatsverwaltung für Stadtentwicklung, Bauen und Wohnen, 2025: Monitoring Soziale Stadtentwicklung Berlin).
    
2.  **ÖPNV-Erreichbarkeit:** maximal 400 m Entfernung zu einer Haltestelle (Verkehrsverbund Berlin-Brandenburg, VBB: GTFS-Fahrplandaten).
    
3.  **Bestehende Stadtteilzentren:** mindestens 1.000 m Entfernung (Land Berlin: Open-Data-Datensatz der Stadtteilzentren und Nachbarschaftshäuser).
    
4.  **Jugendfreizeiteinrichtungen:** mindestens 800 m Entfernung (Land Berlin: Geodateninfrastruktur Berlin, Datensatz Jugendfreizeiteinrichtungen).
    
5.  **Bevölkerungsdichte:** Lage in einem dicht besiedelten Gebiet mit mindestens 5.000 Einwohner*innen/km² (Senatsverwaltung für Stadtentwicklung, Bauen und Wohnen: Einwohnerdichte Berlin 2025).
    
6.  **Räumliche Eingrenzung:** Bezirk Berlin-Spandau anhand der ALKIS-Bezirksgrenzen (Land Berlin: Geodateninfrastruktur Berlin).

![enter image description here](https://raw.githubusercontent.com/HerrQuaker/GIS/refs/heads/main/Stadtteilladen.png)
