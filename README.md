# qtype-musictheory-doku (deutsch)

[![Doku live auf GitHub Pages](https://img.shields.io/badge/Doku-live%20auf%20GitHub%20Pages-blue)](https://nofonbg.github.io/qtype-musictheory-doku/)
[![Sprache: Deutsch](https://img.shields.io/badge/Sprache-Deutsch-lightgrey)]()
[![Lizenz: MIT](https://img.shields.io/badge/Lizenz-MIT-green)](LICENSE)
[![Moodle qtype](https://img.shields.io/badge/Moodle-qtype__musictheory%202.9.16-orange)](https://github.com/mattgig/moodle-questiontype_musictheory)

Deutsche HTML-Dokumentation der 40 Fragetypen des Moodle-Frageplugins
[qtype_musictheory](https://github.com/mattgig/moodle-questiontype_musictheory)
(Stand: Plugin 2.9.16 / version 2026121216).
**[▶ Doku direkt ansehen: https://nofonbg.github.io/qtype-musictheory-doku/](https://nofonbg.github.io/qtype-musictheory-doku/)**

**Die Doku ist vollständig:** Alle 40 Subtypen sind dokumentiert — die Seiten
sind systemneutral gehalten und können direkt verwendet werden.

## Aufbau

- `docs/index.html` — Übersicht aller 40 Fragetypen; hier auch der Link zur
  Fragensicherung (Import-Paket)
- `docs/style.css` — gemeinsame Styles
- `docs/fragetypen/` — eine Seite pro Fragetyp, feste Reihenfolge:
  zuerst die Teilnehmer-Ansicht (gerendertes Vorschaubild Aufgabe + Lösung,
  deutsch), danach die Optionen des Editierformulars; dazu Hover-Bilder zu den
  einzelnen Formular-Abschnitten und ein Block „Ähnliche Typen"
- `docs/vorschau/` — gerenderte Vorschaubilder (Aufgabe + Lösung)
- `docs/hover/` — Abschnitt-Ausschnitte der Editierformulare (`mt-*`,
  `note-write-*`)
- `docs/sicherung/` — alle 40 Beispielfragen als Moodle-XML-Export. Importierbar
  in jeden Kurs mit installiertem `qtype_musictheory`-Plugin
  (Fragensammlung › Importieren) — so sind die dokumentierten Fragen parallel
  **live in der eigenen Moodle-Instanz** sichtbar und testbar

## Ansehen

Die Doku ist eine reine statische Seite; genügt ein beliebiger HTTP-Server,
z. B.:

```bash
cd docs
python3 -m http.server
```

Dann `http://localhost:8000/index.html` öffnen.

## Status

- Alle 40 HTML-Seiten vollständig: Teilnehmer-Ansicht, Options-Tabellen,
  Vorschau- und Hover-Bilder (deutsch), „Ähnliche Typen"-Querverweise
- Fragensicherung (40 Beispielfragen als Moodle-XML) liegt bei und ist auf der
  Hauptseite verlinkt (Download-erzwingend)
- Keine offenen Punkte

## Lizenz

MIT — siehe [LICENSE](LICENSE).