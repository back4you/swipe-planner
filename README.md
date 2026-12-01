# Swipe-Planner

Ein Single-File-HTML-Tool für die Wochen- und Tagesplanung mit Wisch-Gesten, angeschlossen an eine [Baserow](https://baserow.io)-Tabelle.

## Was macht der Swipe-Planner?

- **Montags-Ritual**: Self-Care-Check, Dubletten-Check (Trigramm-Ähnlichkeit mit Generic-Wort-Filter), Aktuell-Swipe, Deadlines-Karten, Prio-Swipe (Turnier), Final Check.
- **Heute planen**: Tages-Swipe + Tages-Turnier für die Reihenfolge des Tages.
- **Arbeitsmodus**: Fokus auf eine Aufgabe, Erster Schritt (👟) und Schwergewicht (🐘) direkt auf der Karte, Konfetti beim Erledigen.
- **Baserow-Integration**: Aufgaben liegen in einer Baserow-Tabelle (REST API); alle Felder sind in den Einstellungen frei mappbar (Titel, Lebensbereich, Status, Deadline, Prio, Tagesprio, Erster Schritt, Schwergewicht, Geplant am, Recurring, Done-Datum).

## Nutzung

1. `index.html` herunterladen und im Browser öffnen (oder über GitHub Pages hosten).
2. Baserow-Token und Tabellen-ID in den Einstellungen der App eintragen.
3. Fertig. Der Token bleibt lokal im Browser (localStorage), er ist nicht Teil dieser Datei.

## Technische Hinweise

- Komplett client-seitig, keine Abhängigkeiten, keine Server-Logik.
- Alle Datumsvergleiche laufen in UTC, um Zeitzonen-Bugs zu vermeiden.
- Bisherige Entwicklung: Version 2.25.