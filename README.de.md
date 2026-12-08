# Europe Weather Forecast

[English](README.md) · **Deutsch**

Eine schlichte Wetter-App für europäische Städte auf Basis der kostenlosen 7Timer-API. Sie zeigt eine 7-Tage-Vorhersage an und braucht keinen API-Schlüssel.

## Funktionen

- ☀️ 7-Tage-Vorhersage für große europäische Städte
- 🌍 Kein API-Schlüssel nötig, nutzt die kostenlose 7Timer-API
- 📱 Responsives Design, funktioniert auf allen Geräten
- ⚡ Schnell und leichtgewichtig
- 🎨 Aufgeräumte, moderne Oberfläche
- 🔄 Aktuelle Wetterdaten

## Unterstützte Städte

- Paris, Frankreich
- Berlin, Deutschland
- Rom, Italien
- Madrid, Spanien
- London, Großbritannien

## Verwendete Technologien

- **HTML5** – Struktur und Inhalt
- **CSS3** – Gestaltung und Animationen
- **JavaScript (ES6+)** – Logik und API-Anbindung
- **7Timer-API** – Quelle der Wetterdaten

## So funktioniert es

1. Eine Stadt aus der Liste auswählen
2. Die App holt die Wetterdaten anhand der Koordinaten der Stadt von der 7Timer-API
3. Die Vorhersage für die nächsten 7 Tage erscheint mit Temperatur, Wetterlage und Windgeschwindigkeit

## Zur API

Das Projekt nutzt die [7Timer-API](https://www.7timer.info/), einen kostenlosen numerischen Wettervorhersagedienst ohne Registrierung und ohne API-Schlüssel.

API-Endpunkt: `https://www.7timer.info/bin/api.pl?lon={longitude}&lat={latitude}&product=civil&output=json`

## Veröffentlichen

Das Projekt läuft direkt auf GitHub Pages:

1. In die Einstellungen des Repositorys gehen
2. Den Bereich „Pages“ öffnen
3. Den Branch main als Quelle wählen
4. Die Seite ist dann unter `https://{username}.github.io/{repository-name}` erreichbar

## Lokal entwickeln

Einfach `index.html` im Browser öffnen. Kein Build-Schritt und kein Server nötig.

## Browser

- Chrome/Edge (aktuell)
- Firefox (aktuell)
- Safari (aktuell)
- Opera (aktuell)

## Lizenz

Das Projekt ist Open Source und steht unter der MIT-Lizenz.
