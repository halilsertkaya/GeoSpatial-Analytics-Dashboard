# GeoSpatial-Analytics-Dashboard (Clientseitige Georisiko-Analyse NRW)

Ein serverloses, clientseitiges Web-GIS-Dashboard für **räumliche Echtzeit-Pufferanalysen und dynamische statistische Auswertungen geologischer Gefährdungszonen in Nordrhein-Westfalen & der Niederrheinischen Bucht** — entwickelt mit **Leaflet.js**, **Turf.js**, **Chart.js** und **Bootstrap 5**.

**Live-Demo:** [Anwendung über GitHub Pages öffnen](https://halilsertkaya.github.io/GeoSpatial-Analytics-Dashboard/)

---

### Kernfunktionen
* **Fachlicher Referenzdatensatz (NRW & Niederrheinische Bucht):** 14 ingenieurgeologische und seismotektonische Referenzstandorte (*Erdbebenzonen nach DIN EN 1998-1 / Rurrand- & Erft-Sprungsystem, Grundwasserwiederanstieg im Rheinischen Revier, Altbergbau, Hochwasser- & Hangstabilitätszonen*).
* **Clientseitige Geodatenanalyse (Turf.js):** Dynamische Pufferzonenberechnung (`turf.buffer`), Punkt-in-Polygon-Verschneidung (`turf.booleanPointInPolygon`) und exakte geodätische Distanzberechnung (`turf.distance`) ohne Server-Overhead.
* **Echtzeit-Diagrammsynchronisation (Chart.js):** Jede Klick- oder Schieberegler-Änderung (`10 km – 120 km`) aktualisiert sofort sowohl das Risikoverteilungs-Diagramm als auch die nach Entfernung sortierte Ergebnisliste.
* **Zero-Backend-Architektur:** Vollständig statische HTML/JS-Struktur mit XSS-sicherer DOM-Ausgabe für sofortiges Hosting über GitHub Pages.

---

### Lokale Ausführung
1. Repository klonen oder als ZIP herunterladen.
2. `index.html` direkt in einem modernen Browser öffnen — keine Serverkonfiguration erforderlich.
