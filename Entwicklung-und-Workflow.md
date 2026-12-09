# Entwicklung und Workflow

## Branches, Commits & Pull Requests
- **Protected `main`:** Direkte Pushes auf `main` sind gesperrt; jede Änderung läuft über einen Pull Request mit mindestens 1 Approving Review.
- **Branch-Schema:** `feature/US-<Nummer>-<kurztitel>` (ohne Umlaute, z. B. `feature/US-65-grundgeruest-designsystem-navigation-footer`).
- **Commit-Stil:** Conventional Commits (z. B. `feat: ...`, `fix: ...`, `docs: ...`, `chore: ...`).
- **Formatierung:** `.editorconfig` beachten (UTF-8, LF-Zeilenenden, 2 Leerzeichen Einrückung).

## HTW-Design-Tokens (`styles.css` → `:root`)
| Token | Wert | Verwendung |
| :--- | :--- | :--- |
| `--htw-green` | `#76B900` | Primärfarbe, CTAs, aktive Tabs |
| `--htw-green-dark` | `#588b00` | Kontraststarker Text auf hellem Grund, Kicker, Links |
| `--htw-blue` | `#0082D1` | Sekundärakzent, Lehrenden-/Statistik-Elemente, Fokusrahmen |
| `--htw-orange` | `#FF5F00` | Warnungen, Überlast-Hinweise, notwendige Voraussetzungen |
| `--status-error` | `#d32f2f` | Fehlerstatus, Lösch-Bestätigungen |
| `--surface` / `--surface-alt` | `#faf9fd` / `#f2f4ef` | Seiten- und abwechselnde Sektionshintergründe |

## Konventionen im Code
- **Relative Pfade:** Immer `./...` nutzen, niemals `/...`.
- **Sicheres DOM:** Neue Elemente über `createEl(tag, className, text)` und `textContent` erzeugen (kein `innerHTML`).
- **Barrierefreiheit:** Semantische Tags, sichtbare `:focus-visible`-Rahmen, native `<button>`-Elemente und `aria-*`-Attribute pflegen; `[hidden]`-Regel in `styles.css` beibehalten.

## Automatische CI-Prüfung (`website.yml`)
Läuft bei jedem Push und Pull Request:
1. JavaScript-Syntaxprüfung (`node --check script.js`)
2. Pflichtdateien & `[hidden]`-Regel vorhanden
3. Keine absoluten Root-Pfade (`/`) in `index.html`
4. Alle referenzierten `./`-Assets existieren und alle per `getElementById()` genutzten IDs sind in `index.html` vorhanden