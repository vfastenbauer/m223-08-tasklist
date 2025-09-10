# Aufgabenverwaltung IV: Prisma

## Aufgabe

In dieser Aufgabe überarbeiten Sie Ihre Express-Anwendung zur Verwaltung von Aufgaben und integrieren Prisma, um die Aufgaben in einer MySQL-Datenbank zu speichern.

## Hinweise

- Dokumentieren Sie Ihre Arbeitsschritte und Erkenntnisse fortlaufend in einer Datei `documentation.md`.
 
---

## 📬 Abgabe

Bitte stellen Sie sicher, dass Ihr Repository Folgendes enthält:

- Ihre Express-Anwendung muss mit dem Befehl `npm start` lauffähig sein. Achten Sie außerdem darauf, dass das Verzeichnis `node_modules` (z. B. über eine `.gitignore`-Datei) vom Repository ausgeschlossen ist. Stellen Sie zudem sicher, dass Ihre Applikation MySQL zur Datenpersistenz nutzt. Andernfalls erfolgt keine Bewertung.
- Nachvollziehbare Commits nach jedem Arbeitsschritt bzw. nach jeder Arbeitsaufgabe.
- Dokumentieren Sie Ihre Arbeitsschritte fortlaufend, d.h. mit jedem Commit erweitert sich diese Datei, in einer `documentation.md`-Datei:
  - Beschreiben Sie, welche Anpassungen Sie vorgenommen haben. Dazu zählen die Befehle, welche Sie in der Kommandozeile genutzt haben, sowie die Links oder Ressourcen, die Sie verwendet haben.
  - Erläutern Sie Ihre Entscheidungen und Implementierungsdetails.

## 🔧 Anforderungen

### 1. Integration einer bestehenden Lösung (1 Punkt)

- Integrieren Sie eine bestehende Lösung für die Aufgabenverwaltung.
- Geben Sie den/die ursprüngliche/n Urheber/in der Lösung in der `documentation.md` an.

- 📌 **Commit:** `setup: integrate base solution and add author`

### 2. Integration von Prisma (2 Punkte)

- Installieren Sie Prisma als Entwicklerabhängigkeit und initialisieren Sie Prisma unter Verwendung von MySQL. Legen Sie Ihre Zugangsdaten in der `.env`-Datei ab. Erstellen Sie das Task-Modell und führen Sie die initiale Migration durch.

- 📌 **Commit:** `setup: add prisma and create initial migration `

### 3. Migration der Anwendung zu MySQL (3 Punkte)

- Löschen Sie ggf. Dateien (z.B. utils/fileOperations.js) und passen Sie die Methoden der Datenpersistenz an.
  - Zugriff auf alle bzw. ausgewählte persistente Tasks (sortiert nach Fälligkeitsdatum)
  - Persistente Speicherung von neuen Tasks
  - Löschung einer persistent gespeicherten Aufgabe

- 📌 **Commit:** `refactor: migrate persistance to mysql`

### 4. Erweiterung der Funktionalität (4 Punkte)

- Erweitern Sie die Funktionalität, dass Aufgaben per Klick auf die Info, ob die Aufgabe „erledigt“ oder noch „offen“ ist, als erledigt oder unerledigt markiert werden können. Bedenken Sie, in allen Softwareschichten die Anpassungen vorzunehmen und v. a. Fehler entsprechend abzuarbeiten.

- 📌 **Commit:** `feat: add toggle task completion`