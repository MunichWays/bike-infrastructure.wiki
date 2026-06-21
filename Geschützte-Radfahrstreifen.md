# Geschützte Radfahrstreifen / Protected Bike Lanes (PBL)

Geschützte Radfahrstreifen (Protected Bike Lanes, PBL) sind Radfahrstreifen auf der Fahrbahn, die durch bauliche oder aufgesetzte Schutzelemente vom Kfz-Verkehr getrennt werden.

Sie erhöhen die objektive und subjektive Sicherheit, reduzieren Konflikte mit Kraftfahrzeugen und unterstützen die Ziele der Vision Zero. Geschützte Radfahrstreifen können von Menschen jeden Alters und mit unterschiedlichen Fahrfähigkeiten komfortabel genutzt werden.

<p align="center">
<img src="https://www.munichways.de/img/infra/Geschützer-Radfahrstreifen_Brienner-Straße_2022-05.jpg" height="400">
<br>
Eine der ersten Protected Bike Lanes in München als Pilotversuch in der Brienner Straße (Mai 2022).
</p>

## Typische Schutzelemente

- Bordsteine (`kerb`)
- Poller (`bollard`)
- Leitbaken (`vertical_panel`)
- Pflanzkübel (`planter`)
- Parkstreifen als Schutzstreifen (`parking_lane`)
- Grünstreifen (`grass_verge`)
- Verkehrsinseln (`island`)
- Schutzplanken (`guard_rail`)

Die Schutzelemente befinden sich meist zwischen Radfahrstreifen und Kfz-Fahrbahn. An Kreuzungen, Einmündungen und Grundstückszufahrten werden sie in der Regel unterbrochen.

## OSM-Tagging

Geschützte Radfahrstreifen werden in OpenStreetMap üblicherweise über `cycleway:*:separation=*` erfasst.

Beispiele:

```text
cycleway:right=lane
cycleway:right:separation=bollard

cycleway:left=lane
cycleway:left:separation=kerb

cycleway:separation=kerb;vertical_panel
```

## Overpass Turbo

Abfrage aller Wege mit erfasster physischer Trennung des Radverkehrs im aktuellen Kartenausschnitt:

```overpass
[out:json][timeout:25];
// Geschützte Radfahrstreifen (Protected Bike Lanes)
(
  way[~"^cycleway(:left|:right|:both)?:separation(:left|:right|:both)?$"
      ~"(kerb|bollard|vertical_panel|planter|parking_lane|buffer|island|grass_verge|guard_rail)"]
      ({{bbox}});
);
out geom;
```

### Overpass Turbo direkt öffnen

- [München](https://overpass-turbo.eu/s/2rZP)
- [munichways.de/karte-geschuetzte-radfahrstreifen](https://www.munichways.de/karte-geschuetzte-radfahrstreifen)
---

*Image Credits: [MunichWays](https://www.munichways.de/infrastruktur-elemente), Lizenz: CC0 1.0 Universal*
