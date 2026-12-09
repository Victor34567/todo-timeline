# Timeline für Microsoft To Do

Kalender für deine Microsoft-To-Do-Listen, am Laptop und am Handy. Aufgaben per Drag & Drop einplanen, Dauer ziehen, abhaken, Schritte, Stern und Deadlines mit Arbeitsblöcken. Deine Outlook-Termine siehst du grau dazu. Kein Server, kostenlos, keine Erinnerungen.

## Dateien
- `index.html` – die komplette App
- `msal-browser.min.js` – Microsoft-Login-Bibliothek (v2.38.3, unverändert von npm)
- `apple-touch-icon.png` – Icon für den Home-Bildschirm

## Update von der ersten Version
1. Im GitHub-Repo `index.html` durch die neue Datei ersetzen und `apple-touch-icon.png` dazu hochladen (Add file → Upload files, beide reinziehen, Commit)
2. Nach ca. 1 Minute die Seite neu laden
3. In der Seitenleiste unten bei „Outlook-Kalender“ einmal auf **Verbinden** klicken und den Kalender-Zugriff erlauben

Optional in Azure unter API permissions → Microsoft Graph → Delegated zusätzlich `Calendars.Read` eintragen. Nötig ist das bei privaten Konten nicht, die Zustimmung läuft beim Verbinden.

## Erst-Setup
**1. Auf GitHub Pages hochladen**
- Neues öffentliches Repo anlegen, z.B. `todo-timeline`
- Alle drei Dateien hochladen
- Settings → Pages → Source „Deploy from a branch“, Branch `main`, Ordner `/ (root)` → Save
- Nach ca. 1 Minute läuft die Seite unter `https://DEIN-USERNAME.github.io/todo-timeline/`

**2. App bei Microsoft registrieren**
- https://entra.microsoft.com mit deinem Microsoft-Konto öffnen → App registrations → New registration
- Name: `Todo Timeline`
- Supported account types: **Personal Microsoft accounts only**
- Redirect URI: Plattform **Single-page application (SPA)**, URL exakt deine GitHub-Pages-Adresse inkl. `/` am Ende
- Register → die **Application (client) ID** kopieren

**3. Verbinden**
- Seite öffnen → Client ID einfügen → „Mit Microsoft verbinden“ → Zugriff erlauben

## Am Handy
- Dieselbe GitHub-Adresse im Handy-Browser öffnen und einmal anmelden
- iPhone: Safari → Teilen → „Zum Home-Bildschirm“. Android: Chrome → ⋮ → „Zum Startbildschirm hinzufügen“
- Tippen öffnet Details, gedrückt halten und ziehen verschiebt, Griff unten rechts an einer Aufgabe ändert die Dauer, wischen blättert die Tage, + legt eine Aufgabe an

## Wie Daten gespeichert werden
- Datum → Fälligkeitsdatum der Aufgabe in To Do. Bei Aufgaben mit Deadline ist das die Abgabe
- Uhrzeit, Dauer, mehrtägige Spannen und Arbeitsblöcke → unsichtbare Zusatzinfo an der Aufgabe (Graph Open Extension `com.vici.timeline`), synchronisiert über alle Geräte
- Schritte, Stern und Erledigt → direkt die To-Do-Felder, also auch in der To-Do-App sichtbar
- Listenfarben, ausgeblendete Listen, Ansicht → lokal im jeweiligen Browser
- Outlook-Termine werden nur gelesen, nie verändert
