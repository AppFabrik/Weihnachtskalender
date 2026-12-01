# Taxi Pfeiffer – Online-Adventskalender 2026 als PWA

## Inhalt
- `index.html`: vollständiger Kalender auf Basis der bereitgestellten `index-15.html`
- `manifest.webmanifest`: PWA-Metadaten
- `service-worker.js`: Offline-Caching des App-Shells
- `assets/pfiffi-weihnachten-original.png`: freigestellter Weihnachts-PFIFFI mit transparentem Hintergrund
- `assets/pfiffi-weihnachten-kalender.png`: freigestellter PFIFFI für den Kalender-Kopfbereich
- `assets/icons/`: App- und Homescreen-Icons mit dem neuen Weihnachts-PFIFFI

## Veröffentlichung
1. Alle Dateien und Ordner aus diesem Paket gemeinsam auf denselben Webspace hochladen.
2. `index.html` muss im gewünschten Kalender-Verzeichnis liegen.
3. Die Seite muss über HTTPS ausgeliefert werden (für PWA-Installation und Service Worker).
4. Anschließend die Kalenderseite auf Android/Chrome oder iPhone/Safari öffnen und „Zum Startbildschirm hinzufügen“ bzw. „App installieren“ wählen.

## Hinweise
- Die ursprünglichen 24 Türchen, Texte, Reihenfolge, Freischaltlogik, Vorschau-Modus, Teilen-Funktion und Telefonnummer wurden aus der bereitgestellten HTML-Datei übernommen.
- Der Kalender speichert geöffnete Türchen weiterhin lokal im Browser (`localStorage`).
- Der Service Worker cached die App-Dateien für den Offline-Aufruf. Die Telefonbestellung und Teilen-Funktion benötigen je nach Gerät eine Verbindung bzw. passende Systemunterstützung.
- Nach Änderungen an Dateien den Cache-Namen in `service-worker.js` erhöhen, z. B. auf `...-v2`, damit installierte Geräte die neue Version laden.


## PFIFFI-Figur
Die Kalenderbegrüßung und sämtliche App-Icons verwenden jetzt den zuletzt gelieferten Weihnachts-PFIFFI als freigestellte PNG-Datei mit transparentem Hintergrund. Der Service-Worker-Cache wurde auf v2 erhöht, damit Browser die neue Figur laden.
