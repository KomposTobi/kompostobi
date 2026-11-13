# Kompostobi liest Orte – statische Testversion

Öffentliche Vorschau der Website, erzeugt aus dem privaten Prototyp. **Kein Server, keine Bestellungen, keine Kontodaten.**

- Öffentliche URL (GitHub Pages, Projektseite): https://kompostobi.github.io/kompostobi/
- Später eigene Domain: eine `CNAME`-Datei in diesen Ordner legen und die Domain in den Repository-Einstellungen eintragen. Die Links sind relativ und funktionieren dann auch an der Domain-Wurzel. **Jetzt keine Domain setzen.**
- Neu erzeugen: im privaten Repo `kompostobi-gis` das Skript `tools/export_static.sh --out <ziel>` ausführen und den Inhalt hierher kopieren.

## Was funktioniert

- Startseite, Impressum- und Datenschutz-Entwürfe
- Bestellformular als Ansicht (Karte mit basemap.at / OSM über HTTPS, Zeichnen, Ortssuche)
- Beispiel-Standortlesungen: Botanischer Garten Innsbruck (Test) (Pfad r/demo/, ÖKS15-Szenario „stark“), 11 Karten, PDF, Pflanzen- und Maßnahmenvorschlag; zusätzlich Kranewitterstraße 31, 6020 Innsbruck (Pfad r/kranewitterstrasse/)
- Bestellformular: in Österreich Grundstücksgrenze aus der Digitalen Katastralmappe (BEV, WMS GetFeatureInfo, CORS *). Ohne Backend nutzt die Vorschau denselben öffentlichen Dienst direkt im Browser (EPSG:3416).

## Was abgeschaltet ist

- Absenden der Bestellung, Gesprächsanfrage und Rückmeldung
- Datei-Upload zur Geometrie-Auswertung (`/api/geometry`)
- Admin, Datenbank, E-Mail-Versand, Zahlungen

Suchmaschinen: `noindex` und `robots.txt` verbieten das Indexieren.
