# Secondly Verkäufe 🌼

Verkaufs-App im Secondly-Stil (Retro 70s, Creme/Orange/Senf/Türkis).
Kompletter Umbau des alten `secondly-inventar`-Prototyps: keine Lagerverwaltung
mehr, nur noch Verkäufe – schnell eingetragen, Gesamt-Erlös immer im Blick.

## Was die App kann

- **Gesamt-Erlös** groß oben, dazu Heute / Diese Woche / Dieser Monat,
  Anzahl Verkäufe und Durchschnittspreis
- **Verkauf eintragen in unter 20 Sekunden:** Foto, Titel, Preis,
  Wer (Dave/Agatha Kristy), Wo (Vinted/eBay/Depop/Kleinanzeigen/Offline),
  Zielort, Datum, Info – Foto wird automatisch komprimiert
- **Liste** aller Verkäufe mit Suche und Filtern (Person, Plattform, Monat),
  Eintrag antippen zum Bearbeiten/Löschen
- **Monatsübersicht** mit Summe und Anzahl pro Monat
- **Startdaten:** Die bekannten Verkäufe vom 22.–25.12.2026 sind beim
  ersten Start schon eingetragen (nur wenn die App leer ist)
- **PWA:** Auf dem Handy zum Startbildschirm hinzufügen, läuft offline

## Daten & Austausch

- Daten liegen **lokal auf dem Gerät** (IndexedDB, Platz für Fotos)
- **Export:** Knopf „⬇ Export“ lädt eine JSON-Datei mit allen Verkäufen
- **Import:** Knopf „⬆ Import“ liest so eine Datei ein. Neue Einträge kommen
  dazu, geänderte werden übernommen (jeder Eintrag hat ID + `updatedAt`) –
  so können Dave und Agatha Kristy ihre Stände per Datei abgleichen,
  z. B. per WhatsApp schicken

## Sync später

Noch keine Verbindung zwischen den Geräten. Die Datenstruktur ist dafür
vorbereitet (stabile IDs, `updatedAt` pro Eintrag): Ein späterer Sync
(z. B. über eine kleine Cloud-Datenbank) muss nur Einträge anhand von
ID + `updatedAt` zusammenführen – wie der Import es schon tut.

## Technik

Eine `index.html` (CSS/JS eingebettet, kein Framework, kein Build-Schritt)
plus `manifest.json`, `sw.js` (Service Worker) und Icons aus dem
Secondly-Logo. Läuft direkt auf GitHub Pages.
