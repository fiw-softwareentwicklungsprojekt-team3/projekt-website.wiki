# Seitenstruktur und interaktive Demos

Diese Seite dokumentiert die Struktur der statischen Projektwebsite (`index.html`, `styles.css`, `script.js`) sowie die zentralen wiederverwendbaren Demo-Bausteine.

## 1. Seitenstruktur (`index.html`)

Die Website folgt einem klaren One-Page-Aufbau ohne Build-Schritt und ohne externe CDN-Abhängigkeiten:

| Abschnitt | Anker-ID | Inhalt / Story |
| --- | --- | --- |
| Hero | – | Projektüberblick & kompakte App-Vorschau (`US-66`) |
| Idee | `#idee` | Ausgangssituation vs. Lösung & interaktive 6-Semester-Studienplan-Miniatur (`US-67`) |
| Funktionen | `#funktionen` | Rollengetrennte Übersicht für Studierende & Lehrende (`US-68`) |
| Einblicke | `#einblicke` | Tab-Navigation über 4 zentrale App-Ansichten (`US-69`, `US-70`, `US-71`) |
| Architektur | `#architektur` | Systemarchitektur, Kennzahlen & Tech-Stack (`US-72`) |
| Verlauf | `#verlauf` | Scrum-Timeline über alle Sprints (`US-73`) |
| Team | `#team` | Team-Karten & Hochschulkontext (`US-73`) |

---

## 2. Barrierefreie Tab-Navigation (`#einblicke`)

Im Abschnitt `#einblicke` (*„Ansichten des HTW Studyplanners“*) stehen vier umschaltbare Tabs nach dem WAI-ARIA Tabs Pattern zur Verfügung:

1. **Modulkatalog** (`#tab-katalog` → `#panel-katalog`, aktiv in `US-69`)
2. **Mein Studienplan** (`#tab-plan` → `#panel-plan`, interaktive Live-Regelprüfung in `US-70`)
3. **Meine Leistungen** (`#tab-fortschritt` → `#panel-fortschritt`, Platzhalter für `US-70`)
4. **Lehrenden-Dashboard** (`#tab-statistik` → `#panel-statistik`, Platzhalter für `US-71`)

### Technische Umsetzung (`initShowcaseTabs()` in `script.js`)

- **Semantik & ARIA-Attribute:**
  - Tab-Leiste mit `role="tablist"` und `aria-label="Ansichten der Anwendung"`
  - Tab-Buttons (`.showcase-tab`) mit `role="tab"`, `aria-selected="true" | "false"`, `aria-controls="<panel-id>"` und Roving-Tabindex (`tabindex="0"` für den aktiven Tab, `tabindex="-1"` für inaktive Tabs)
  - Ziel-Panels (`.showcase-panel`) mit `role="tabpanel"`, `aria-labelledby="<tab-id>"` sowie dem nativen `hidden`-Attribut für ausgeblendete Panels
- **Tastatursteuerung:**
  - `ArrowRight`: wechselt zum nächsten Tab (mit Wrap-around zum ersten Tab) und fokussiert ihn
  - `ArrowLeft`: wechselt zum vorherigen Tab (mit Wrap-around zum letzten Tab) und fokussiert ihn
  - `Home`: springt zum ersten Tab (`Modulkatalog`)
  - `End`: springt zum letzten Tab (`Lehrenden-Dashboard`)

---

## 3. Zentrale StuPO-2024-Datenbasis (`MODULES` & `MODULE_MAP`)

In `script.js` definiert das zentrale Array `MODULES` eine repräsentative Demo-Auswahl von **12 aus allen 32 Modulen** der **FIW-StuPO 2024** (`B11`, `B13`, `B21`, `B24`, `B31`, `B32`, `B33`, `B34`, `B41`, `B43`, `B65`, `B66`), abgestimmt auf `V2__stupo_seed.sql` (`projekt-backend`) und `modules.component.ts` (`projekt-frontend`).

Zusätzlich steht über `MODULE_MAP` ein direkter Code-Index (`{ B11: {...}, ... }`) für spätere Demos (`US-70`, `US-71`) bereit.

### Struktur eines Modulobjekts

```js
{
  code: 'B34',
  name: 'Softwareentwicklungsprojekt',
  semester: 3,                 // Fachsemester (1–6)
  type: 'P',                   // 'P' (Pflicht) oder 'WP' (Wahlpflicht)
  area: 'Fachstudium (FACH)',  // Bereich laut StuPO
  lp: 10,                      // Leistungspunkte
  swsV: 0,                     // Semesterwochenstunden Vorlesung
  swsU: 6,                     // Semesterwochenstunden Übung
  term: 'WS',                  // Turnus: 'WS', 'SS' oder 'BEIDE'
  level: '1b',                 // Niveaustufe ('1a', '1b' oder null)
  graded: true,                // Benotet (true/false)
  countsForFinalGrade: true,   // Zählt für Gesamtnote (true/false)
  prerequisites: [
    { kind: 'NOTWENDIG', moduleCode: 'B11', moduleName: 'Programmierung 1' },
    { kind: 'EMPFOHLEN', moduleCode: 'B21', moduleName: 'Programmierung 2' },
  ],
}
```

### Struktur einer Voraussetzung (`prerequisites`)

Jeder Eintrag in `prerequisites` unterstützt – analog zu `PrerequisiteDto` in `projekt-frontend` – folgende Felder:

- `kind`: `'NOTWENDIG'` oder `'EMPFOHLEN'`
- `moduleCode` & `moduleName` (optional): Verweis auf ein konkretes Voraussetzungsmodul
- `minLp` & `toleranceLp` (optional): Mindest-LP-Regel (z. B. `60 LP` für `B43`, `151 LP` mit `10 LP` Toleranz für `B66`)
- `note` (optional): ergänzender StuPO-/RStPO-Hinweis

Hilfsfunktionen:
- `formatSws(mod, detailed)`: liefert kompakt `V/Ü` für die Tabellenzeile oder ausführlich `Gesamt (xV + yÜ)` bzw. `0` für die Detailansicht.
- `formatPrerequisite(prereq)`: formatiert Modul- oder LP-Voraussetzungen einheitlich als Klartext.

---

## 4. Wiederverwendbare Modulkatalog-Komponente (`mountModulesCatalog`)

Die Funktion `mountModulesCatalog(config)` in `script.js` kapselt Filterung, Live-Trefferanzeige, Leerzustand und aufklappbare Detailansicht vollständig über Element-IDs, sodass sowohl **Tab 1 (`#panel-katalog`)** als auch das **Hero-Mockup (`US-66`)** dieselbe Logik nutzen können.

### Konfigurationsparameter

```js
mountModulesCatalog({
  semId: 'demo-cat-semester',             // <select> für Fachsemester
  typeId: 'demo-cat-type',                // <select> für Modulart (P / WP)
  termId: 'demo-cat-term',                // <select> für Turnus (WS / SS)
  resetId: 'demo-cat-reset',              // Optional: Button "Filter zurücksetzen"
  countId: 'demo-catalog-count',          // Optional: Live-Badge ("X von 12 Modulen")
  tableWrapId: 'demo-catalog-table-wrap', // Optional: Tabellen-Wrapper (wird bei 0 Treffern ausgeblendet)
  tableBodyId: 'demo-catalog-table-body', // <tbody> für Modul- und Detailzeilen
  emptyHintId: 'demo-catalog-empty',      // Optional: Meldung bei 0 Treffern
  initialSelectedCode: 'B34',             // Optional: initial aufgeklapptes Modul (oder null)
});
```

### Sicherheit, Interaktion & Barrierefreiheit

- **Kein `innerHTML`:** Alle Tabellenzeilen, Badges, Metadaten-Karten und Voraussetzungslisten werden ausschließlich über `document.createElement` und `textContent` (`createEl`) aufgebaut.
- **Filter & Reset:** Die drei Filter sind beliebig kombinierbar; eine Filteränderung oder ein Reset schließt eine aktuell geöffnete Detailansicht. Der Reset-Button ist automatisch deaktiviert (`disabled`), solange kein Filter aktiv ist.
- **Empty State:** Liefern die Filter keine Treffer, wird `#demo-catalog-table-wrap` über `hidden` ausgeblendet und stattdessen `#demo-catalog-empty` angezeigt.
- **Tastaturbedienbare Zeilen:** Jede Modulzeile trägt `tabIndex = 0`, `role="button"`, `aria-expanded` und reagiert auf Klick sowie `Enter` und `Space`. Beim Zuklappen per Tastatur oder `✕`-Button wird der Fokus zurück auf die zugehörige Modulzeile gesetzt.

---

## 4b. Interaktive Studienplan-Demo (`mountStudyPlanDemo`, `US-70`)

Die Funktion `mountStudyPlanDemo()` in `script.js` setzt Tab 2 (**Mein Studienplan**, `#panel-plan`) um und orientiert sich in Aufbau und Statusfarben an `plan.component.ts` und `plan-entry.component.ts` aus `projekt-frontend`.

### Simulierte StuPO- und RStPO-Regeln (clientseitig)

Als lokaler Ausgangszustand sind die vier Basismodule `B11`, `B13`, `B21` und `B24` (**21 LP**) bereits als bestanden hinterlegt. Nach jeder Benutzeraktion (Verschieben per Dropdown, *„+ Modul hinzufügen“*, Bestanden-Toggle, Entfernen nach Bestätigung oder *„Zurücksetzen“*) werden Summen und Regelverstöße vollständig neu berechnet:

| Regel / Zustand | Schweregrad / Darstellung | Auslöser in der Demo |
| --- | --- | --- |
| Semester-Überlast | Orange Hervorhebung (`.ueberlast`) + Warnbanner | Summe der eingeplanten LP in einer Spalte (`WS 2027` oder `SS 2028`) liegt über `30 LP` |
| Notwendige Voraussetzungen & RStPO | `FEHLER` (roter Rand `.plan-eintrag--fehler`) | Fehlende `NOTWENDIG`-Module, unterschrittene Mindest-LP (z. B. `B43`: `60 LP`, `B65`: `177 LP` nach StuPO § 13) oder nicht alle Sem.-1–3-Module bestanden (`B65`, RStPO § 25 Abs. 1 Satz 4) |
| Turnus-Abweichung | `WARNUNG` (orange) | Modul-Turnus (`WS` / `SS`) passt nicht zur Semesterart der Spalte (`WS 2027` vs. `SS 2028`) |
| Empfohlene Voraussetzungen | `HINWEIS` (blau) | Eine `EMPFOHLEN`-Voraussetzung aus `MODULES` ist noch nicht bestanden (z. B. `B23` bei `B32`) |
| Bestandenes Modul | Grüner Rand (`.plan-eintrag--bestanden`) + Badge `✓ bestanden` | Per Button *„Als bestanden“* umgeschaltet (sofern kein `FEHLER` vorliegt, sonst roter Fehler-Rand) |

### Bewusste Abgrenzung zum echten Backend-`PlanService`

- **Keine Backend-Synchronisation:** Alle Berechnungen laufen rein lokal im Browser auf Basis der 12 Demo-Module aus `MODULES` (ohne API-Aufrufe an `/api/plan` oder `/api/results` und ohne Datenbank-Persistenz).
- **Verschieben per Dropdown statt Drag-and-Drop:** Statt Angular CDK Drag-and-Drop wird das Verschieben zwischen `WS 2027` und `SS 2028` bewusst über ein `<select>`-Dropdown abgebildet; dabei bleiben auch turnusfremde Zielsemester wählbar, damit Besucher die `WARNUNG` live auslösen können.
- **Sicheres DOM & Barrierefreiheit:** Re-Rendering ohne `innerHTML` über `createEl` und `replaceChildren()`, `aria-live="polite"` auf `#demo-plan-columns` sowie inline Lösch-Bestätigung mit `role="alertdialog"`.

---

## 5. Architektur-Abschnitt pflegen (`#architektur`)

Der Abschnitt `#architektur` (`US-72`) besteht aus vier Teilen: einem Inline-SVG-Architekturdiagramm, vier Kennzahl-Karten, vier Tech-Stack-Karten und einer Link-Leiste zu den GitHub-Repositories.

> **Wartungshinweis:** Bei größeren Änderungen an der Architektur oder am Tech-Stack im Hauptprojekt (`projekt-frontend`, `projekt-backend`) müssen das Inline-SVG und die Kennzahlen synchron gehalten werden. Sonst zeigt die Website veraltete Angaben.

| Teil | Stelle in `index.html` | Quelle der Angaben | Prüfen bei |
| --- | --- | --- | --- |
| Architekturdiagramm | `<svg class="arch-svg">` | `docs/architektur.mmd` im Backend-Repository | neuen oder entfernten Schichten, Services oder Rollen |
| Kennzahl „Datenbank-Tabellen" | `.kpi-grid`, erste Karte | `CREATE TABLE` in `src/main/resources/db/migration` (Backend) | neuer Flyway-Migration mit einer Tabelle |
| Kennzahl „JaCoCo-Coverage" | `.kpi-grid`, zweite Karte | Regel `check-coverage` (`minimum`) in der `pom.xml` des Backends | geändertem Schwellenwert |
| Kennzahlen „OpenAPI / Swagger" und „GitHub Actions" | `.kpi-grid`, dritte und vierte Karte | springdoc-Abhängigkeit in der `pom.xml`, Ordner `.github/workflows` | Wegfall oder Wechsel des Werkzeugs |
| Tech-Stack-Karten | `.stack-grid` | `package.json` (Frontend), `pom.xml` (Backend) | größeren Versionssprüngen (Angular, Spring Boot, Java, PostgreSQL) |
| Link-Leiste | `#repo-leiste` | Repository-URLs der GitHub-Organisation | Umbenennung oder Verschiebung eines Repositories |

### Vorgehen bei einer Änderung

1. Angabe in der zugehörigen Quelle prüfen (siehe Tabelle).
2. Wert oder Text in `index.html` anpassen.
3. Das Datum im Kommentar „Stand ..." über dem Block aktualisieren (Kennzahlen und Tech-Stack).
4. Beim Diagramm: Die Knoten und Linien sind im SVG mit festen Koordinaten (`viewBox="0 0 1235 420"`) gesetzt. Neue Knoten erhalten die Klassen `arch-knoten` und eine Farbklasse (`arch-knoten-rolle`, `-frontend`, `-backend`, `-db`). Die Beschreibung im `<desc>` muss zum Diagramm passen.
5. Seite lokal mit `python3 -m http.server 8081` ansehen und die Links der Link-Leiste prüfen.
