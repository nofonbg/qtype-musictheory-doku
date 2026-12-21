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
- `docs/fragetypen/` — interaktive HTML-Doku (Moodle-Bauweise): Übersicht
  (`index.html`) + eine Seite pro Fragetyp; Typen 1–2 zusätzlich mit
  gerenderten Vorschaubildern und Hover-Bildern zu den
  Editierformular-Abschnitten (`docs/hover/`); Typen 3–40 zuerst als
  Text-Referenz (Aufgabe/Beispiel + komplette Options-Tabelle), Screenshots
  und Hover-Bilder folgen
- `docs/*.png` — gerenderte Vorschau-Bilder (Aufgabe + Lösung)

## Status / offene Punkte

- Alle 40 HTML-Seiten stehen; deutsche Vorschaubilder sind für Typ 1–2
  erfasst, die restlichen 38 folgen
- Review erbeten: Struktur, Inhalt und Reihenfolge der Dokumentation —
  ob so weitergebaut oder angepasst werden soll

Die HTML-Doku lässt sich lokal ansehen:
`python3 -m http.server` im Repository-Wurzelverzeichnis, dann
`http://localhost:8000/docs/fragetypen/index.html` öffnen.
