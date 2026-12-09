# Swipe-Planner

A single-file HTML app for weekly and daily planning with swipe gestures, connected to a [Baserow](https://baserow.io) table. No install, no backend, no account: just one `index.html` file plus your own Baserow database. Your tasks and your token stay on your device.

<p>
  <img src="screenshots/start.png" width="270" alt="Home screen" />
  <img src="screenshots/advent.png" width="270" alt="Advent calendar" />
  <img src="screenshots/swipe.svg" width="270" alt="Swipe card" />
  <img src="screenshots/work.svg" width="270" alt="Work session" />
</p>

*(Real screenshots for the home screen and the advent calendar; the swipe-card and work-session images are design mockups. UI language is German.)*

## What it does

- **Monday ritual** – A guided weekly planning flow:
  - Self-care checklist (calendar, relaxation, fun, endurance, strength, social – planned per week)
  - Duplicate check with trigram similarity
  - "Still relevant?" swipe: every task gets a decision (done / on hold / not anymore / keep)
  - Deadline cards: hard deadlines and planned dates per task
  - Priority tournament: pairwise duels turn your gut feeling into a ranked list
  - Final check before you start
- **Plan today** – Daily swipe + a lightweight tournament to order the day.
- **Work mode** – Focus on one task at a time. First step (👟) and heavy tasks (🐘) right on the card, confetti when you finish, and you can drag a task card to the right to complete it.
- **Advent calendar (December)** – Got tasks you never want to carry into the new year? Mark them as "Weg damit" (get rid of it). Each December day opens a little door with one of those tasks – and it even asks whether you're at home, so you only get mobile-friendly tasks while you're out. Tasks flagged this way disappear from all other planning lists.
- **Print view** – Weekly or day overview for paper, including today's advent task.
- **Recurring tasks** – When you complete one, the app offers to set up the next instance.

## How it works

- Swipe **right** = keep/yes, swipe **left** = no/options (Tinder-style, works with mouse and touch).
- All data lives in your Baserow table; the app talks to the Baserow REST API directly from your browser.
- The API token is stored locally in your browser only.

## Setup

1. Create a free [Baserow](https://baserow.io) account and a table with these fields (you can map different names in the app's settings):

   | Field | Type |
   |---|---|
   | Projekt (title) | Text |
   | Lebensbereich (area) | Text |
   | Warum wichtig (why) | Text |
   | Status | Single select (optional) |
   | Deadline (hart) | Date |
   | Prio / Tagesprio | Number |
   | Done / Done-Datum | Checkbox / Date |
   | Erster Schritt (first step) | Text |
   | Schwergewicht (heavy) | Checkbox |
   | Geplant am (planned) | Date |
   | Recurring | Checkbox |
   | Weg damit / Ortsunabhängig | Checkbox |
Advent-Tag | Number (optional, Adventskalender-Sync über Geräte) |

2. Create a database token (Profile → Settings → Database tokens) with read+write access to the table.
3. Open `index.html` in your browser, enter the token and table ID in the settings, and start planning.

## Feature highlights

- Everything in one HTML file (~390 KB) – host it anywhere or just open it locally
- Works offline once loaded (except Baserow sync)
- Undo for every swipe decision, confetti every 10th completed task
- New tasks via a Baserow form are detected and sorted into your priority list with an intake flow
- Prio repair tool for broken number values
- Privacy-first: no tracking, no server, your data stays in your Baserow

---

# Swipe-Planner (Deutsch)

Eine Single-File-HTML-App für die Wochen- und Tagesplanung mit Wisch-Gesten, angeschlossen an eine [Baserow](https://baserow.io)-Tabelle. Keine Installation, kein Backend, kein Account: nur eine `index.html` plus deine eigene Baserow-Datenbank. Deine Aufgaben und dein Token bleiben auf deinem Gerät.

## Was macht der Swipe-Planner?

- **Montags-Ritual** – Geführter Wochenplanungs-Flow:
  - Selbstfürsorge-Checkliste (Kalender, Entspannung, Spaß, Ausdauer, Kraft, soziale Aktivität – pro Woche geplant)
  - Dubletten-Check mit Trigramm-Ähnlichkeit
  - Aktuell-Swipe: jede Aufgabe bekommt eine Entscheidung (erledigt / On hold / nicht mehr / noch aktuell)
  - Deadline-Karten: harte Deadlines und geplante Termine pro Aufgabe
  - Prio-Turnier: paarweise Duelle machen aus dem Bauchgefühl eine Rangliste
  - Lossstart-Check vor dem Start
- **Heute planen** – Tages-Swipe + kleines Turnier für die Reihenfolge des Tages.
- **Arbeitsmodus** – Fokus auf eine Aufgabe. Erster Schritt (👟) und Schwergewichte (🐘) direkt auf der Karte, Konfetti beim Erledigen, und die Karte kann nach rechts gezogen werden für Done.
- **Adventskalender (Dezember)** – Aufgaben, die du nicht mit ins neue Jahr nehmen willst, bekommst du ein Häkchen „Weg damit". Jeder Dezember-Tag öffnet ein Türchen mit genau so einer Aufgabe – mit Nachfrage, ob du zu Hause bist, damit du unterwegs nur ortsunabhängige Aufgaben bekommst. Diese Aufgaben verschwinden aus allen anderen Planungslisten.
- **Druckansicht** – Wochen- oder Tagesübersicht fürs Papier, inklusive heutigem Advent-Task.
- **Wiederkehrende Aufgaben** – Beim Erledigen bietet die App an, die nächste Instanz anzulegen.

## Einrichtung

1. Lege eine kostenlose [Baserow](https://baserow.io)-Tabelle mit den Feldern aus der englischen Tabelle oben an (abweichende Namen lassen sich in den Einstellungen mappen).
2. Erstelle einen Datenbank-Token (Profil → Einstellungen → Datenbank-Tokens) mit Lese- und Schreibrechten.
3. Öffne `index.html` im Browser, trage Token und Tabellen-ID in den Einstellungen ein – und leg los.

Alle Daten bleiben in deiner Baserow-Tabelle, der Token wird nur lokal im Browser gespeichert.