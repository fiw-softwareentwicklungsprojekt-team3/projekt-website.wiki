# HTW Studyplanner – Projektwebsite (`projekt-website`)

Wiki zur Projekt- und Messewebsite des **HTW Studyplanners** (Team 3, Frauenstudiengang Informatik und Wirtschaft, Modul **B34.1 Softwareentwicklungsprojekt**, WiSe 2026/27)

## Projektziel & Hosting
- Statische Präsentations- und Messe-Website (reines HTML5, CSS3, Vanilla JS – kein Build-Schritt, keine externen CDNs).
- Ziel-Hosting: bereitgestellter Projektserver / Unterverzeichnis auf `fiwprojekte.f4.htw-berlin.de` (deshalb durchgängig relative Pfade `./...`).

## Zugehörige Repositories
- **Frontend-Anwendung:** [`projekt-frontend`](https://github.com/fiw-softwareentwicklungsprojekt-team3/projekt-frontend)
- **Backend & Datenbank:** [`projekt-backend`](https://github.com/fiw-softwareentwicklungsprojekt-team3/projekt-backend)

## Verzeichnisstruktur
```text
projekt-website/
├── .github/workflows/website.yml  # Automatische CI-Prüfung (Syntax, Pfade, Assets, IDs)
├── assets/
│   └── favicon.svg                # HTW-grünes App-Icon
├── .editorconfig                  # Einheitliche Formatierung (UTF-8, LF, 2 Spaces)
├── .gitignore
├── index.html                     # Struktur & Sektionen (#idee bis #team)
├── styles.css                     # HTW-Design-Tokens, Layout & Responsive-Regeln
├── script.js                      # Navigation, Scroll-Spy, Scroll-Reveal & Demos
└── README.md
```

## Lokale Vorschau
1. Direkt `index.html` im Browser öffnen, **oder**
2. im Projektordner starten:
   ```bash
   python3 -m http.server 8081
   ```
   und `http://localhost:8081` aufrufen (für Unterverzeichnis-Tests: Server einen Ordner höher starten).

## Wiki-Übersicht
- [[Entwicklung-und-Workflow]] – Branch-Regeln, Design-Tokens & CI
- `Seitenstruktur-und-Demos` *(ab US-66 / US-69)*
- `Release-und-Pflege-Checkliste` *(ab US-73)*
- `Deployment-und-Qualitaetssicherung` *(ab US-75)*