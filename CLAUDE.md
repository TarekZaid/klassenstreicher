# Klasse(n)Streicher e.V. – Website

Statische, responsive Website für den Verein Klasse(n)Streicher e.V.
Reines HTML/CSS, kein Build-Prozess, kein Framework, kein JavaScript nötig
(bis auf den reinen CSS-Checkbox-Trick fürs mobile Menü).

## Ordnerstruktur

```
website-streicher/
├── css/
│   └── styles.css          ← einziges, gemeinsames Stylesheet für alle Seiten
├── html/
│   ├── index.html
│   ├── verein.html
│   ├── streicherklasse.html
│   ├── methoden.html
│   ├── service.html
│   ├── schueler.html
│   ├── termine.html
│   ├── kontakt.html
│   ├── koop.html
│   ├── impressum.html      (folgt)
│   ├── presse.html         (folgt)
│   ├── veroeffentlichung.html (folgt)
│   └── subs/                ← alle Unterseiten der Hauptseiten
│       ├── satzung.html
│       ├── aufnahmeantrag.html
│       ├── streicherklasse_*.html (10 Schulseiten)
│       ├── rolland_methode.html, organisation.html, paul_rolland.html,
│       │   auswirkungen_von_streicherklassenunterricht.html, literatur.html,
│       │   statements.html
│       ├── weg_in_die_streicherklasse.html, instrument.html,
│       │   ueben_unterstuetzen.html, motivation.html, musikalisch.html
│       └── schueler_fuer_schueler.html, wissenswertes_streichinstrumente.html,
│           wissenswertes_boegen.html, humorvolles.html, downloads.html
├── logos/
│   ├── logo.png             ← auf jeder Seite im Header
│   └── instrument.jpg       ← auf jeder Seite im Header
├── pics/
│   ├── <seitenname>.jpg     ← ein Titelbild pro Hauptseite, gleicher Name wie die .html-Datei
│   └── presse/              ← alle Bilder, die auf presse.html/public.html verlinkt werden
│       └── <original-dateiname>.jpg / .JPG / .TIF
├── downloads/
│   └── <original-dateiname>.pdf   ← alle PDFs, verlinkt von presse.html und public.html
└── zitate/
    └── zitat_<seitenname>.jpg  ← ein Zitatbild pro Hauptseite (Singular "zitat_", nicht "zitate_")
```

## Namenskonvention (wichtig, bitte konsequent einhalten)

- **Seitennamen im Singular**: `streicherklasse.html` (nicht `streicherklassen.html`),
  `schueler.html` (nicht `schuelerseite.html`), `koop.html` (nicht `kooperationspartner.html`).
- **Bilder pro Hauptseite**: `pics/<dateiname-ohne-endung>.jpg`, z. B. `verein.html` → `pics/verein.jpg`.
- **Zitatbilder**: `zitate/zitat_<dateiname-ohne-endung>.jpg`, z. B. `zitate/zitat_methoden.jpg`.
  Der Ordner heißt weiterhin `zitate/` (Plural), nur die Dateien heißen `zitat_...` (Singular).
- **PDFs** (Newsletter, Infohefte, Presseartikel als PDF) liegen in `downloads/`, referenziert von
  `presse.html` und `public.html` über `../downloads/<dateiname>.pdf`.
- **Bilder zu Presseartikeln** (nicht die Titel-/Zitatbilder) liegen in `pics/presse/`, referenziert
  über `../pics/presse/<dateiname>.jpg`.
- Dateinamen mit Leerzeichen oder Sonderzeichen (z. B. `Klasse(n)Streicher Info 09-12.pdf`) werden in
  `href`-Attributen URL-kodiert (Leerzeichen → `%20`), der tatsächliche Dateiname auf der Festplatte
  bleibt aber unverändert mit Leerzeichen.
- **Unterseiten** liegen alle in `html/subs/`. Von dort aus brauchen alle Pfade zu
  `css/`, `logos/`, `pics/`, `zitate/` ein zusätzliches `../`, also `../../css/styles.css` usw.
  Links zurück zur zugehörigen Hauptseite: `../verein.html` (ein `../`, kein doppeltes).
  Links zwischen zwei Unterseiten im selben `subs/`-Ordner: einfach `dateiname.html` ohne Präfix.

## Layout-Bausteine (in styles.css definiert)

Jede Hauptseite folgt exakt diesem Grundgerüst:

```html
<div class="main_content">
  <div class="header">
    <div class="wherebox">Seitenname</div>
    <div class="logos">
      <img src="../pics/<seite>.jpg" alt="Titelbild ..." />
      <img src="../logos/logo.png" alt="Klasse(n)Streicher Logo" />
      <img src="../logos/instrument.jpg" alt="Streichinstrument" />
    </div>
  </div>

  <input type="checkbox" id="nav-toggle" class="nav-toggle" />
  <label for="nav-toggle" class="nav-toggle-label">Menü ☰</label>

  <nav class="menue"> ... 6 Hauptmenüpunkte ... </nav>

  <div class="main_container">
    <nav class="submenue"> ... optional, nur wenn Unterseiten existieren ... </nav>

    <div class="content_row">
      <div class="Zitatebox"><img src="../zitate/zitat_<seite>.jpg" alt="Zitat" /></div>
      <div class="textbox"> ... Seiteninhalt ... </div>
    </div>
  </div>

  <footer class="footer"> ... 6 Footer-Links ... </footer>
</div>
```

- `.wherebox` ist die große, zentrierte Überschrift mit dem aktuellen Seitennamen.
- `.content_row` stellt Zitatbild (links, fest 250px) und Text (rechts, flexibel) nebeneinander;
  unter 700px Breite kippt das automatisch untereinander (Media Query in styles.css).
- `.submenue` ist ein eigener, dezenterer Button-Stil (umrandet statt vollflächig) für Unterseiten-Navigation.
- Termine/Event-Listen (siehe `termine.html`) nutzen `.events` / `.event` / `.event-audience` /
  `.event-details` statt einer HTML-`<table>` – das ist die bevorzugte Lösung für listenartige,
  wiederkehrende Inhalte, da Tabellen auf Mobilgeräten schlecht funktionieren.

## Design-Regeln

- Einheitliche Hintergrundfarbe **`#cccc99`** auf der gesamten Seite (kein weißer Kasten mehr,
  siehe `:root { --color-bg: ... }` in styles.css) – gilt für jede neue Seite automatisch,
  solange `styles.css` eingebunden ist.
- Akzentfarbe `--color-accent: #6b6b3a` für Buttons, Überschriften, Hover-Zustände.
- Kein Inline-CSS in den HTML-Dateien – alle Styles kommen ausschließlich aus `css/styles.css`.
- Kein JavaScript für Bild-Rollover/Navigation mehr (altes `MM_swapImage` etc. wurde entfernt) –
  Hover/Fokus-Zustände laufen rein über CSS, das mobile Menü über den Checkbox-Trick.
- `<meta name="viewport" content="width=device-width, initial-scale=1.0" />` gehört in den
  `<head>` jeder Seite (verantwortlich für responsives Verhalten).

## Wenn eine neue Hauptseite oder Unterseite entsteht

1. HTML-Grundgerüst von einer bestehenden, ähnlichen Seite kopieren (siehe Layout-Bausteine oben).
2. `<title>` und Meta-Keywords wie bei den anderen Seiten übernehmen.
3. `wherebox`-Text auf den neuen Seitennamen setzen.
4. Bild- und Zitatpfade nach Namenskonvention anlegen (auch wenn die Bilddatei noch nicht existiert –
   der Pfad soll trotzdem schon stimmen).
5. Bei Unterseiten: Datei in `html/subs/` anlegen, Pfade mit `../../` versehen, Rücklink zur
   übergeordneten Hauptseite mit `../<hauptseite>.html` setzen.
6. Hauptnavigation (`.menue`) und Footer (`.footer`) 1:1 von einer bestehenden Seite übernehmen –
   diese sind auf jeder Seite identisch.

## Offene Unterseiten (html/subs/)

Diese 27 Dateien werden bereits von den Hauptseiten verlinkt, existieren aber noch nicht.
Inhalte werden nach und nach nachgereicht:

- [ ] subs/satzung.html
- [ ] subs/aufnahmeantrag.html
- [ ] subs/streicherklasse_jenaplan_weimar.html
- [ ] subs/streicherklasse_falkschule_weimar.html
- [ ] subs/streicherklasse_apolda.html
- [ ] subs/streicherklasse_wernigerode.html
- [ ] subs/streicherklasse_suhl.html
- [ ] subs/streicherklasse_soemmerda.html
- [ ] subs/streicherklasse_gotha.html
- [ ] subs/streicherklasse_fambach.html
- [ ] subs/streicherklasse_nordhausen.html
- [ ] subs/streicherklasse_albert_schweitzer.html
- [ ] subs/rolland_methode.html
- [ ] subs/organisation.html
- [ ] subs/paul_rolland.html
- [ ] subs/auswirkungen_von_streicherklassenunterricht.html
- [ ] subs/literatur.html
- [ ] subs/statements.html
- [ ] subs/weg_in_die_streicherklasse.html
- [ ] subs/instrument.html
- [ ] subs/ueben_unterstuetzen.html
- [ ] subs/motivation.html
- [ ] subs/musikalisch.html
- [ ] subs/schueler_fuer_schueler.html
- [ ] subs/wissenswertes_streichinstrumente.html
- [ ] subs/wissenswertes_boegen.html
- [ ] subs/humorvolles.html
- [ ] subs/downloads.html