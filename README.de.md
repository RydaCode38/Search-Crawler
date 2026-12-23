# Search Crawler

**Prototyp für Suchergebnisse und Webseiten-Textauszug**

Ein interaktives Python-Werkzeug zum Erkunden indexierter Webergebnisse und Extrahieren begrenzter lesbarer Inhalte von öffentlichen Seiten.

[English](README.md) · [Quellskript](Search%20crawler.py) · [Weitere Projekte](https://github.com/RydaCode38)

**Status:** Älterer Prototyp · Python · Lokale Ausführung

## Funktionen

- Suchergebnisse mit Titel, URL und Textausschnitt.
- Optionale Extraktion aus einer begrenzten Anzahl von Ergebnisseiten.
- HTML-Bereinigung und gekürzte lesbare Texte mit Beautiful Soup.
- Konfigurierbare Ergebnislimits, Timeouts und Anfragepausen.

## Ablauf

```text
Suchbegriff → Suchindex → Ergebnisse → Optionale Seitenauswertung → Terminal
```

## Einstieg

Benötigt werden Python 3 und Internetzugang für die externen Dienste. Die Abhängigkeiten ergeben sich aus den ursprünglichen Imports; aktuelle Paketversionen sind nicht auf Kompatibilität geprüft.

```bash
git clone https://github.com/RydaCode38/Search-Crawler.git
cd Search-Crawler
python -m venv .venv
```

Aktiviere die Umgebung (`.venv\\Scripts\\activate` unter Windows, `source .venv/bin/activate` unter macOS/Linux), anschließend:

```bash
python -m pip install -r requirements.txt
python "Search crawler.py"
```

Starte den interaktiven Prompt mit einem öffentlichen Thema und beende mit exit. Standardmäßig kann das Skript bis zu fünf Ergebnisseiten abrufen; nutze es nur für Seiten, die dies erlauben.

## Grenzen und Entwicklungsstand

Ergebnisse hängen von externen Suchdiensten ab. Der Crawler ist kein Volltextindex und führt kein JavaScript aus. Beachte robots.txt, Nutzungsbedingungen, Anfragegrenzen und Datenschutz; der Prototyp erzwingt robots.txt nicht selbst. Live-Ergebnisse wurden nicht erneut getestet.

Die ursprüngliche Implementierung ist unverändert erhalten. Diese Dokumentation beschreibt den vorhandenen Quellcode, keinen neu getesteten Release und keine Produktionsreife.

## Maintainer

[RydaCode38](https://github.com/RydaCode38)
