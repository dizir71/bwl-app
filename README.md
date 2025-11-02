# BWL-Lern-App

Dies ist eine einfache, dateibasierte Web-App für BWL-Lernende. Die App ist als einzelne `index.html`-Datei konzipiert, die in jedem modernen Browser (Desktop & Mobil) läuft und keine Datenbank oder Server-Logik benötigt.

## 🚀 Live-Version (für Schüler)

Die App ist öffentlich verfügbar und kann auf jedem Gerät (PC, Tablet, Handy) über den folgenden Link aufgerufen werden:

**[https://dizir71.github.io/bwl-quiz/](https://dizir71.github.io/bwl-app/)**
*(Hinweis: Der Link enthält noch "bwl-app", da dies der Name Ihres GitHub-Repositorys ist. Das ist nur technisch, der Titel der App ist jetzt korrekt.)*

---

## ✨ Funktionen

* **Responsives Design:** Funktioniert auf Desktops und Mobilgeräten.
* **Zufällige Tests:** Wählt **12 zufällige Fragen** pro Testdurchlauf aus.
* **Detailliertes Feedback:** Jede Antwort wird sofort mit einer Erklärung und einem Beispiel aufgelöst.
* **Lokaler Lernfortschritt:** Speichert alle Testergebnisse (Note, Datum, Prozent) im Browser des Schülers (`localStorage`). Es werden keine Daten an einen Server gesendet.
* **Benotung:** Verwendet ein Notensystem (z.B. "SEHR GUT" ab 90%).
* **Dynamischer Fragenpool:** Die App startet mit 50 integrierten Fragen, kann aber erweitert werden.
* **Admin-Menü:** Ein einklappbares Menü für erweiterte Funktionen (Import, Export, Reset).

---

## 🎓 Anleitung für Schüler

1.  **Starten:** Öffne den [Live-Link](https://dizir71.github.io/bwl-app/).
2.  **Testen:** Klicke auf "Start", um einen Test mit 12 zufälligen Fragen zu beginnen.
3.  **Lernen:** Sieh dir nach jeder Frage die Erklärung an, um den Lerneffekt zu maximieren.
4.  **Fortschritt:** Auf der Startseite siehst du eine Liste all deiner bisherigen Versuche und deine Durchschnittsnote. Dieser Verlauf wird nur auf deinem Gerät gespeichert.

---

## 🧑‍🏫 App-Verwaltung (für Lehrkräfte / Admins)

Auf der Startseite befindet sich ganz unten ein einklappbares Menü: **"App-Verwaltung"**. Dies sind die "Power-User"-Funktionen.

### 1. Fragen aus JSON importieren
Mit dieser Funktion können neue Fragenpakete (im `.json`-Format) in die App geladen werden.

* **Anleitung:** Klicke auf den Button und wähle eine `.json`-Datei aus (z.B. `thema_ziele.json`).
* **Effekt:** Die App fügt die neuen Fragen zum bestehenden Pool hinzu. Der Zähler (z.B. "115 Fragen geladen") wird aktualisiert.
* **Hinweis:** Die importierten Fragen werden ebenfalls im `localStorage` des Browsers gespeichert.

### 2. Alle Fragen exportieren
Dies ist die wichtigste **Backup-Funktion**.

* **Anleitung:** Klicke auf diesen Button.
* **Effekt:** Die App erstellt eine `quiz_backup.json`-Datei und lädt sie herunter. Diese Datei enthält **alle** Fragen (die 50 internen + alle jemals importierten).
* **Zweck:** Diese Datei kann als Master-Backup gespeichert oder an andere Schüler verteilt werden, damit alle denselben Fragenpool haben.

### 3. Verlauf löschen
* **Anleitung:** Klicke auf diesen Button.
* **Effekt:** Löscht **nur den Lernfortschritt** (die Liste der "Bisherigen Tests" und die Durchschnittsnote) aus dem Browser.
* **Hinweis:** Dies löscht *nicht* die importierten Fragen.

### 4. Workflow: Neue Fragen generieren (KI-Workflow)
Die `index.html` selbst kann keine Fragen erstellen. Der empfohlene Workflow zur Erstellung neuer Fragen (z.B. aus Buchseiten) ist:

1.  **Anfrage (Admin):** Der Admin gibt dem KI-Assistenten (Gemini) ein Thema (z.B. "Marketing-Mix") oder ein Foto einer Buchseite.
2.  **Generierung (KI):** Der Assistent analysiert die Inhalte und erstellt ein Paket mit neuen Fragen, cleveren "falschen Pfaden" (Distraktoren) und Erklärungen.
3.  **Lieferung (KI):** Der Assistent liefert diese Fragen als fertige `.json`-Datei (z.B. `marketing.json`).
4.  **Import (Admin/Schüler):** Diese Datei kann über den "Importieren"-Button in die App geladen werden.

---

## 🗂️ Datei-Struktur (Für das Hosting)

Damit die App über GitHub Pages korrekt funktioniert, müssen die folgenden 12 Dateien im Hauptverzeichnis des Repositorys liegen:

* `index.html` (Die Hauptanwendung)
* `externeanalyse6.jpeg`
* `hierachiestufen.jpeg`
* `interneanalyse7.jpeg`
* `mission.jpeg`
* `nominative-management.jpeg`
* `swot8.jpeg`
* `unternehmensführung.jpeg`
* `unternehmenskultur.jpeg`
* `wachstumstratagie10.jpeg`
* `wettbewerbsstratagieen9.jpeg`
* `ziele4.jpeg`
