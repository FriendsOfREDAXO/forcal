## 6.8.1 - 2026-12-03

### Security

- Termin-IDs sowie Kategorie- und Ort-Filter werden vor jeder Datenbankabfrage als Ganzzahl behandelt, auch wenn sie über die öffentlichen API-Endpunkte oder eigene Module übergeben werden. Update dringend empfohlen.

### Fixed

- `forCalHandler::exchangeEntry()` liefert für eine unbekannte ID ein leeres Array statt eines Fehlers.

## 6.8.0 - 2026-09-21

### Added

- **Schnellanlage im Kalenderblatt:** Ein Klick auf einen Tag, einen Zeitslot, das Plus-Symbol oder den „+“-Knopf öffnet einen kleinen Dialog: Titel, Datum (optional mit Enddatum), ganztägig oder Uhrzeit von/bis, Kategorie. *Anlegen* speichert sofort, der Termin erscheint ohne Neuladen im Kalender. *Weitere Angaben …* führt mit allen Eingaben in den vollständigen Editor. Im Zeitraster kommt die angeklickte Uhrzeit mit, verschiebt man den Beginn, wandert das Ende mit. Abschaltbar unter *Einstellungen › Schnellanlage im Kalenderblatt*; ohne Recht zum Anlegen geht es wie bisher direkt in den Editor.
- **forCal-Picker:** Eingabefeld-Widget für das ganze Backend. Die Klasse `forcal-picker` macht aus einem Textfeld eine Auswahl von Terminen, Kategorien oder Orten (`data-fp-type`), einzeln oder mehrfach mit Sortierung per Drag & Drop oder Alt + Pfeiltaste. Optionen: `data-fp-multiple`, `data-fp-max`, `data-fp-category`, `data-fp-public`, `data-fp-past`, `data-fp-create`. Funktioniert in Modulen, MForm (auch im Repeater), MBlock, YForm, rex_form und eigenem HTML: feuert `input` und `change`, kommt ohne IDs aus und baut sich nach dem Klonen per `rex:ready` selbst neu auf.
- **Neu anlegen im Picker:** Findet man den Termin nicht, legt man ihn direkt im Dialog an. Der Suchtext wird zum Titel, der neue Termin ist sofort gewählt.
- YForm-Feld `forcal_picker` (Termine, Kategorien oder Orte; mehrere, Höchstzahl, Kategorie, nur online, vergangene).
- PHP-Helfer `forCal\Utils\forCalPicker`: `render()`, `ids()`, `entries()`, `categories()`, `venues()`, `name()`. Für die Website liefern die Auflöser nur Datensätze mit Status online.
- JavaScript-API `ForcalPicker.open()`, `ForcalPicker.create()` (Schnellanlage ohne Auswahlfeld) und `ForcalPicker.init()`.
- Recht `forcal[pick]`: im Picker aus allen Kategorien wählen, ohne Termine pflegen zu dürfen. Anlegen setzt weiterhin `forcal[]` und die Kategorie-Berechtigung voraus.
- Seite *Picker* (Admins) mit Live-Beispielen, Repeater-Probe, Attribut-Referenz und Kopiervorlagen für Modul, MForm, YForm, rex_form und PHP.

### Changed

- Der Termin-Editor übernimmt beim Anlegen jetzt auch `itemname`, `itemcategory`, `itemenddate`, `itemtime`, `itemendtime` und `itemfulltime` aus der Adresse. Die bisher schon übergebene Uhrzeit aus dem Zeitraster (`itemtime`) wurde vorher nicht ausgewertet.

## 6.7.1 - 2026-09-14

### Changed

- Abhängigkeit auf das umbenannte DateTime-Picker-Addon umgestellt: `flatpickr` (>=1.1.1) → `a11y_datetime_addon` (>=3.0.0). Das flatpickr-Addon wurde von den Maintainern komplett auf `a11y_datetime_addon` umbenannt (Package-Name, PHP-Namespace, YForm-Feldtyp) und ist unter dem alten Namen nicht mehr installierbar. Die Nutzung in forcal selbst (globales `flatpickr`/`a11y_datetime`-JS-Symbol, `_flatpickr`-Instanz-Property) ist unverändert, da das Vendor-Bundle weiterhin beide Globals setzt — nur der Addon-Name in `package.yml` `requires` und in Warnhinweisen wurde angepasst.

### Fixed

- iCal-Export: Ganztägige Termine belegten im Export einen Tag zu viel. `forCalHandler::decorateEntry()` liefert das Ende bereits exklusiv (+1 Tag), der Export addierte nochmals einen Tag. DTSTART/DTEND werden jetzt direkt aus `start_date`/`end_date`/`start_time`/`end_time` des jeweiligen Vorkommens gebildet.
- iCal-Export: Der Export eines einzelnen Termins (`entry=ID`) brach mit HTTP 500 ab (`Cannot use object of type stdClass as array`).
- iCal-Export: Wiederkehrende Termine erzeugten je Vorkommen ein VEVENT mit identischer UID und jeweils vollständiger RRULE, Kalender-Clients zeigten dadurch Wiederholungen doppelt oder gar nicht. Es wird jetzt ein VEVENT je Vorkommen mit eindeutiger UID (`<id>-<Ymd>`) ausgegeben, RRULE entfällt; die Vorkommen entsprechen damit exakt der Kalenderansicht.

## 6.7.0 - 2026-06-26

### Added

- Builder-Integration: Das Builder-Element `forcal_list` wurde aus dem builder-Addon in das forcal-Addon ueberfuehrt (`elements/forcal_list`).
- Builder-Integration: Neuer Renderer `FriendsOfREDAXO\\Forcal\\ForcalRenderer` direkt im forcal-Addon bereitgestellt.
- Builder-Integration: Registrierung des forcal-Element-Pfads ueber `BUILDER_ELEMENT_PATHS`, wenn das builder-Addon verfuegbar ist.

### Changed

- Entkopplung: Das `forcal_list` Element ist nun logisch dem forcal-Addon zugeordnet und wird nicht mehr im builder-Core mitgeliefert.

## 6.6.3 - 2026-06-17

### Fixed

- **Frontend-Rechteprüfung**: Im Frontend findet keine Benutzerrechteprüfung mehr statt. `forCalUserPermission::hasPermission()`, `hasAnyPermission()` und `getCategoryFilter()` geben im Frontend immer `true` bzw. einen leeren Filter zurück, sodass alle Einträge unabhängig von Backend-Nutzerrechten angezeigt werden.

## 6.6.0 - 2026-05-27

### Added

- **Tagging-Feldtyp (`tagging`)** fuer Custom Fields weiter ausgebaut und dokumentiert, inklusive Suggest-API und Rendering-Helpern fuer farbige Tags.
- **Tagging-Assets** (`forcal-tagging.js`, `forcal-tagging.css`) werden im Backend automatisch geladen (wenn `fields` nicht aktiv ist), um Konflikte durch doppelte Widget-Initialisierung zu vermeiden.

### Changed

- **Date/Time-Picker-Integration**: ForCal nutzt den zentralen Picker aus dem REDAXO-Addon `flatpickr` (a11y_datetime-kompatibel), statt eine eigene gebuendelte Flatpickr-Version zu erwarten.
- **Theme-Verhalten des Pickers**: Das Picker-Theme folgt nun dem aktiven REDAXO-Backend-Theme (Light/Dark/Auto) und synchronisiert sich bei Theme-Wechseln zur Laufzeit.
- **RRULE-Builder**: Until-Picker nutzt dieselbe zentrale Picker-Factory (mit AirDatepicker-Prioritaet), damit die Initialisierung konsistent bleibt.
- **PHP-Mindestanforderung**: Fuer das Addon gilt nun PHP `>=8.3`.
- **Kalender-Link-Bibliothek**: `spatie/calendar-links` wurde auf `2.0` aktualisiert.
- **Dokumentation**: README-Beispiel fuer ganztagige Terminlinks um `forCalLink::createAllDay(...)` (calendar-links 2.x) ergänzt.

### Fixed

- **Ganztags-Termine (Von/Bis)**: Beim Aendern des Startdatums wird das Bis-Datum bei Bedarf robust auf den gleichen Tag gesetzt (insbesondere wenn vorher ein Vergangenheitswert gesetzt war oder das Feld durch `minDate` geleert wurde).
- **Ganztags-Termine mit manueller Eingabe**: Zusätzlicher Fallback auf `onClose`, damit die Von/Bis-Synchronisierung auch ohne direkten Kalendertag-Klick greift.
- **Picker-Verfügbarkeit**: Klarere Fallback-Logik in den JS-Initialisierungen, falls der Picker nicht geladen ist (a11y_datetime/flatpickr-Erkennung).
- **iCal-Export (RFC 5545)**: `DTSTAMP` und `CREATED` werden jetzt als UTC-Zeitstempel mit `Z` ausgegeben.
- **iCal-Export (Escaping)**: Reihenfolge beim Escaping korrigiert (erst Backslashes, dann Newlines/Sonderzeichen), damit `\n` nicht doppelt escaped wird.

## 6.5.2 - 2026-03-31

### Fixed

- **Quick Navigation – ForCalButton**: Die bisherige Implementierung verwendete eine fehlerhafte eigene SQL-Query mit falschem Spaltenname (`name` statt `name_{clang_id}`) und falschem URL-Parameter (`entry_id` statt `id`). Dadurch wurden keine Termine angezeigt.
- **Quick Navigation – ForCalButton**: `forCalHandler::getEntries()` wird nun korrekt mit der PHP-Konstante `SORT_ASC` (statt dem String `'SORT_ASC'`), `pageSize=10` und einem Suchfenster von 2 Jahren ab heute aufgerufen.
- **Quick Navigation – ForCalButton**: Berechtigungsfilter (`useUserPermissions`) greift korrekt; Administratoren sehen alle Termine, normale Benutzer nur Termine aus erlaubten Kategorien.

### Changed

- **Quick Navigation – ForCalButton**: Zeigt nun die nächsten 10 Termine ab heute (aufsteigend sortiert) statt zuletzt geänderter Einträge.
- **Quick Navigation – ForCalButton**: Einträge zeigen Kategorie-Farbe als linken Randstreifen, Datum, Uhrzeit (wenn nicht ganztägig) und Kategorienamen.
- **Quick Navigation – ForCalButton**: Badges „Heute" und „Morgen" heben zeitnahe Termine hervor.
- **Quick Navigation – ForCalButton**: `ignoreStatus=true` sorgt dafür, dass auch offline-Termine und -Kategorien im Backend sichtbar sind.
- CSS-Stile für den neuen ForCalButton-Block in `forcal.css` ergänzt (Dark-Mode-Support inklusive).

## 6.5.1 - 2026-03-19

### Fixed

- **Update-Tabelle `rex_forcal_user_venues`**: Fix für #83 (Update auf 6.4.1 oder 6.5.0 nicht möglich). Spalten-Umbenennung prüft nun die Existenz der Tabelle und Spalten mit `rex_sql_table::hasColumn()` und `renameColumn()`.

## 6.5.0 - 2026-03-16

### Added

- **Inline Venue-Erstellung**: Neuer „+ Neuen Ort anlegen"-Button direkt im Termin-Formular neben dem Venue-Select. Öffnet ein Bootstrap-Modal mit mehrsprachigen Namensfeldern und Adressfeldern (Straße, Hausnummer, PLZ, Stadt, Land). Der neue Ort wird per AJAX erstellt und sofort im Select übernommen.
- **API-Endpoint `rex_api_forcal_venue_create`**: Neuer Backend-API-Endpoint für die AJAX-basierte Venue-Erstellung mit CSRF-Schutz, Berechtigungsprüfung und JSON-Response.
- **Asset `forcal-venue-inline.js`**: Eigenständiges JavaScript für das Venue-Modal mit Validierung, Fehlerbehandlung und Bootstrap-Select-Aktualisierung.
- Neue Sprachschlüssel für Inline-Venue-Erstellung (de/en).

### Fixed

- **CSRF-Token-Fehler bei Venue-Erstellung**: `rex_url::backendController()` wurde ohne `false`-Parameter aufgerufen, wodurch die URL HTML-escaped wurde (`&amp;` statt `&`). Das CSRF-Token kam dadurch als `amp;_csrf_token` beim Server an und wurde nie validiert.
- **SelectPicker-Refresh nach Venue-Erstellung**: Die Prüfung `select.hasClass('selectpicker')` schlug fehl, da REDAXO Bootstrap-Select automatisch über `data-live-search` initialisiert, ohne die Klasse `selectpicker` zwingend auf dem Element zu setzen. Geändert zu `select.data('selectpicker')`, um die tatsächliche Plugin-Instanz zu prüfen.

## 6.4.0 - 2026-03-13

### Added

- **Orts-Berechtigungssystem (Venue Permissions)**: Neues Rechtemodell für Orte auf Basis von Eigentümerschaft (`createuser`):
  - **Bearbeitungs-Scope** pro Benutzer einstellbar: `own` (nur eigene Orte), `all` (alle Orte bearbeiten), `by_owner` (Orte bestimmter Benutzer bearbeiten).
  - **Löschen** ist nur dem Ersteller (Owner) oder Administratoren erlaubt.
  - **Venue-Dropdown-Einschränkung** (`restrict_venue_selection`): Optionales Flag schränkt das Orte-Dropdown in der Terminmaske auf eigene Orte ein.
  - Orte-Liste zeigt Ersteller und letzten Bearbeiter als Zusatzinfo.
  - Neue Methoden in `forCalUserPermission`: `getVenueEditScope`, `getAllowedOwnerUserIds`, `getAllowedOwnerLogins`, `getOwnVenueIds`, `hasVenueEditPermission`, `canDeleteVenue`, `getVenueListWhere`, `isVenueSelectionRestricted`, `saveVenueEditPermission`, `saveVenueSelectionRestriction`.
  - Benutzeroberfläche in den Benutzerberechtigungen mit Radio-Buttons (eigene/alle/nach Ersteller) und Checkbox für Dropdown-Einschränkung.
  - Neue Datenbankspalte `owner_user_id` in `rex_forcal_user_venues` (ersetzt `venue_id`).
  - Neue Datenbankspalte `restrict_venue_selection` in `rex_forcal_user_media_permissions`.

### Fixed

- **Bug**: SQL-Fehler durch doppeltes Quoting bei `rex_sql::escape()` in `getVenueListWhere` und Venue-Dropdown-Filter in `entries.php` behoben (erzeugte `''value''` statt `'value'` in IN-Clauses).

- **Tagging-Widget für Custom Fields**: Neuer Feldtyp `tagging` in YAML-Definitionen ermöglicht farbige Schlagwörter direkt im Termin-/Kategorie-Formular.
- **`forCalTaggingHelper`** (`lib/forcal/Utils/forCalTaggingHelper.php`): Eigenständige PHP-Klasse (`forCal\Utils` Namespace) mit folgenden Methoden:
  - `decode(string $raw): array` – JSON → `list<array{text, color}>`
  - `encode(array $tags): string` – Tags → JSON-String
  - `getTexts(array $tags): array` – Nur Texte
  - `toHtml(array $tags, string $emptyText = ''): string` – Farbige Chip-Spans
  - `chipHtml(string $text, string $color): string` – Einzelner Chip
  - `fromRaw(string $raw, string $emptyText = ''): string` – Kurzform decode + render
  - `collectFromTable(string $table, string $field): array` – Alle eindeutigen Tags aus DB (alphabetisch)
  - `collectTextsFromTable(string $table, string $field): array` – Nur Texte aus DB
  - `sqlHasTag(string $field, string $tagText): string` – MySQL `JSON_SEARCH`-WHERE-Fragment
  - `filterByTag(array $rows, string $field, string $tagText): array` – PHP-seitiger Filter
  - `renderWidget(string $fieldId, string $fieldName, string $value, array $options): string` – Vollständiges Widget-HTML für `rex_form`
- **Eigener Suggest-API-Endpunkt** (`rex_api_forcal_tagging_suggest`): Tabellen-Whitelist (`forcal_entries`, `forcal_categories`, `forcal_venues`), erweiterbar via Extension Point `FORCAL_TAGGING_ALLOWED_TABLES`.
- **Eigenständige Assets** (`forcal-tagging.js`, `forcal-tagging.css`): Werden automatisch geladen, ohne Konflikte mit anderen Addons.
- **Custom Color Picker mit WCAG-Kontrastprüfung** (Ratio ≥ 3,0:1 für weiße Schrift).

## 6.3.0 - 2026-02-18

### Added
- **Features**: Added support for `callback` parameter in custom field definitions (`select`, `radio`, `checkbox`) to populate options dynamically via static PHP methods.
- **Feature**: Custom Fields editor.


### Changed
- **Permissions**: "Custom Fields" configuration page is now restricted to admins (`perm: admin[]`) and aligned to the right.
- **Layout**: Standardized entitiy form layout to use `div` structure instead of definition lists (`dl`, `dt`, `dd`).
- **Translations**: Updated save button label to correct `form_save` key.

### Fixed
- **Bug**: Fixed `Class "forcalCustomFieldService" not found` error when saving custom fields.
- **Bug**: Fixed `Undefined variable $sidebarContent` warning in custom fields page.
- **Docs**: Corrected misleading documentation regarding PHP execution in YAML files; removed unsafe examples.
