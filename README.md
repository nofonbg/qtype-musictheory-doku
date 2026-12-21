# qtype-musictheory-doku (deutsch)

Deutsche Dokumentation der 40 Fragetypen des Moodle-Frageplugins
[qtype_musictheory](https://github.com/mattgig/moodle-questiontype_musictheory)
(Stand: Plugin 2.9.16 / version 2026121216).

## Inhalt

- `musiktheorie.md` — Hauptdokumentation, alle 40 Subtypen (Datenmodell,
  Anlage, Optionen)
- `musiktheorie 2.md` — Options- und Möglichkeitsdoku; Abschnitt 2 beschreibt
  jeden der 40 Fragetypen im Einzelnen (Aufgabe, Eingabe, Optionen, Beispiel)
- `optionen-matrix.md` / `.json` — Matrix: welche Option bei welchem Subtyp
  wirksam ist (1:1 aus `edit_musictheory_form.php` + `subtype_registry.php`)
- `docs/` — interaktive HTML-Doku (Moodle-Bauweise):
  - `docs/index.html` — Übersicht aller 40 Fragetypen
  - `docs/style.css` — gemeinsame Styles
  - `docs/fragetypen/` — eine Seite pro Fragetyp (Aufgabe/Beispiel,
    Options-Tabelle, deutsche Vorschau-Bilder, Hover-Bilder zu den
    Editierformular-Abschnitten)
  - `docs/vorschau/` — gerenderte Vorschau-Bilder (Aufgabe + Lösung,
    englisch + deutsch)
  - `docs/hover/` — Abschnitt-Ausschnitte der Editierformulare
    (`note-write-*`, `mt-*`)

## Status / offene Punkte

- Alle 40 HTML-Seiten stehen; deutsche und englische Vorschaubilder sowie
  Hover-Bilder zu den Editierformular-Abschnitten sind für alle Typen
  erfasst
- Review erbeten: Struktur, Inhalt und Reihenfolge der Dokumentation —
  ob so weitergebaut oder angepasst werden soll

Die HTML-Doku lässt sich lokal ansehen:
`python3 -m http.server` im Repository-Wurzelverzeichnis, dann
`http://localhost:8000/docs/index.html` öffnen.
