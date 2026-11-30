# Analoge Welt – analogewelt.com

Fotografie-Portfolio von A.T. Fichter. Statische Seite auf GitHub Pages (Domain über `CNAME`), Inhalte aus Supabase.

## Wo was liegt

- **Supabase-Projekt** „Homepage_Alex_2“ (`owbbsnujnkhyyqvagtai`), gemeinsam mit narvaez-arts.com und der Ferienwohnung.
  Tabellen `photos`, `projects` (Bildstrecken) und `cameras`, Bilder im öffentlichen Bucket `photos`.
  Lesen darf jeder, ändern nur der Admin (Funktion `public.is_homepage_admin()`).
- **`index.html`** – die ganze Seite (Bildstrecken, Leuchttisch, Über mich). Der Schlüssel im Code ist der
  öffentliche publishable key; geheime Schlüssel gehören nie in die Seite.
- **`admin.html`** – Fotos, Bildstrecken und Kameras pflegen. Anmeldung mit dem Webseiten-Login (siehe `UEBERSICHT.md` im Projektordner).
- **`passwort.html`** – Ziel des „Passwort vergessen“-Links für alle Webseiten-Logins.
- **`impressum.html`, `datenschutz.html`, `bildrechte.html`, `404.html`** – Pflicht- und Nebenseiten.

## Eingangstüren (andalusien.html, stadtbild.html …)

Diese Seiten sind **automatisch erzeugte Kopien** von `index.html` mit eigenem Titel und Vorschaubild,
damit jede Bildstrecke eine eigene Adresse hat (z. B. analogewelt.com/andalusien). Nicht von Hand ändern:
`tools/tueren.py` erzeugt sie neu – über `.github/workflows/tueren.yml` täglich und nach jeder Änderung an `index.html`.
Dabei wird auch `sitemap.xml` geschrieben.

## Kameras

Die Kameras kommen aus der Tabelle `cameras` (im Admin pflegbar). Die kurze Namensliste im Abschnitt
„Equipment“ von `index.html` ist nur der Rückfall, falls das Laden scheitert.

## Ändern und veröffentlichen

Datei ändern → committen → pushen. GitHub Pages ist nach ca. einer Minute aktuell.
