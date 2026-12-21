# Musiktheorie-Fragetypen — Optionen & Möglichkeiten (Dokumentation)

Quiz: **„Qwens Spielplatz"** (cmid 7688, Quiz-ID 167) in Kurs **„Musiktheorie"** (ID 83),
Instanz `http://localhost/moodle6_nov_26` (Moodle 6.0dev ALPHA, Plugin **qtype_musictheory 2.9.16**).

Ziel: **je eine Frage pro Musiktheorie-Subtyp** — laut Code genau **40 Subtypen**
(Registry `classes/local/subtype_registry.php` und Select im Editierformular enthalten
jeweils 40 Einträge; die Zählung „41" ist damit aufgeklärt → **40**).

Fragenkategorie: **„Musiktheorie - alle Fragetypen"** (ID 835, Kurs-Kontext 8200).

---

## 1. Technische Grundlagen

### 1.1 Datenmodell (wichtig für alles Weitere)

| Ebene | Tabelle / Feld | Rolle |
| --- | --- | --- |
| Fragestamm | `mdl_question` | Name, Fragetext, Defaultmark, Penalty |
| Kategorie-Zuordnung | `mdl_question_bank_entries` + `mdl_question_versions` | Kategorie, idnumber, Status (ready) |
| Plugin-Optionen | `mdl_qtype_musictheory` | `musictheory_musicqtype` (Subtyp), `musictheory_gradingstrategy`, `musictheory_optionsxml`, `musictheory_randomoptionsxml` u. a. |
| Quiz-Zuordnung | `mdl_quiz_slots` + `mdl_question_references` | Slot im Quiz |

**Kern-Erkenntnis:** Die einzelnen Material-Felder (`musictheory_clef`,
`musictheory_givennoteletter`, `musictheory_tempo`, `musictheory_instrument`, …) sind
**keine DB-Spalten**, sondern temporäre Objekteigenschaften.
`save_question_options()` serialisiert sie **erst zur `musictheory_optionsxml`**
(zur Laufzeit liest das Plugin die XML). Deshalb muss beim Speichern **das gesamte
Import-Objekt** ans Formular — nicht nur `extra_question_fields()`.

### 1.2 Anlage-Weg (CLI-Skript)

Skript: `/Users/norbertforster/develope/moodle/mt-create-question.php`
Aufruf: `/Applications/MAMP/bin/php/php8.3.9/bin/php mt-create-question.php <subtype>`

Ablauf (für jeden Subtyp identisch):

1. **Kategorie** prüfen/anlegen (ID 835, via `core_question\category_manager`).
2. **Beispiel-Frage** aus dem Plugin-XML laden:
   `question/type/musictheory/examples/musictheory-all-question-types.xml`
   (40 Blöcke, einer pro Subtyp, idnumber `mt-all-<subtype>`), geparst mit
   `\core\xml_parser()`.
3. **Konvertierung** über den eigenen Plugin-Importer:
   `qtype_musictheory::import_from_xml()` → ruft `initialise_options_from_xml()`,
   womit die Options-XML in die einzelnen Felder zerlegt wird.
4. **Dublettenprüfung** über idnumber innerhalb der Kategorie (Rerun-sicher).
5. **Speichern**: Formular-Objekt = **alle** Eigenschaften des Import-Objekts +
   strukturierte Felder (`questiontext` als `['text'=>…, 'format'=>…]`,
   `category`, `status = READY`); dann
   `question_type::save_question()` — derselbe Pfad wie das Web-Formular
   `question/bank/editquestion/question.php`.
6. **Zum Quiz hinzufügen**: `quiz_add_quiz_question($id, $quiz167, 0)`
   aus `mod/quiz/locallib.php` (gibt `false` zurück, wenn schon vorhanden).
7. **Verifikation**: Subtyp, Strategie, Options-XML aus der DB ausgeben.

Benötigte Includes: `question/editlib.php` (lädt `question_bank`),
`question/format/xml/format.php` (`qformat_xml`). CLI-Benutzer: `admin`.

### 1.3 Gemeinsame Mechanismen aller Subtypen

- **Bewertungsstrategien** (`musictheory_gradingstrategy`):
  - `…_all_or_nothing` / `…_note_allornothing` / `…_keyboard_allornothing` /
    `…_chordqualitywrite_allornothing` / `…_harmonicfunctionid_allornothing` /
    `…_harmonicfunctionwrite_allornothing` — nur bei vollständig korrekter Antwort Punkte.
  - `…_scale_creditbynote`, `…_rhythm_creditbynote`, `…_melody_creditbynote` —
    **Teilpunkte** pro korrekter Note / Note / Onset.
  - `…_chordprogression_creditbyevent`, `…_polyphony_creditbyevent` — Teilpunkte pro Ereignis.
  - `…_scoreanalysis_creditbymark`, `…_scorematch_creditbyprompt` — Teilpunkte pro Markierung/Prompt.
- **Random-Varianten** (`*-random`, 17 Stück): statt fester Aufgaben werden pro
  Versuch **Beispiele** (eigene Liste oder Kompositions-Presets) gezogen. Die
  Material-Felder liegen dann in `musictheory_randomoptionsxml` statt in
  `musictheory_optionsxml`.
- **Audio**: keine Datei-Uploads — Tonausgabe wird zur Laufzeit per **Web Audio**
  synthetisiert. Einstellungen: Instrument, Tempo (BPM), Wiedergabelimit,
  Reference Note, Metronom, Count-In, „Play my answer", Instrumentenwahl durch Schüler.
- **ABC-Notation**: die Kompositions-Typen (Rhythmus, Melodie, Akkordfolge,
  Polyphonie, Score-Analyse/-Matching) kennen ein zusätzliches ABC-Feld
  (`musictheory_rhythm_abc`, `musictheory_melody_abc`, `musictheory_chordprogression_abc`,
  `musictheory_scoreabc`, `musictheory_scorematchabc`); beim Speichern wird es
  automatisch in das interne Material-Format konvertiert (`Abc::to_rhythm()` usw.).
- **Subtypwechsel nach dem Speichern unmöglich** (schützt gespeicherte Antworten).
- **Vorschau**: Die meisten Subtypen bieten einen „Beispiel generieren"-Button im
  Editierformular.

---

## 2. Die 40 Fragetypen im Einzelnen

Jeder Typ in vier Teilen: **Aufgabe** (was der Schuler macht) · **Eingabe beim
Erstellen** (was ich als Lehrender eingebe) · **Optionen** (Einstellungen) ·
**Beispiel** (konkret: was wird gefragt, wie sieht die Antwort aus).

### 2.0 Gemeinsame Eingabe-Bausteine (werden unten nur noch referenziert)

Diese Bausteine tauchen in den meisten Formularen wieder auf
(Quellen: `edit_musictheory_form.php`, `lang/en/qtype_musictheory.php`):

- **Schlüssel-Auswahl** (`add_clef_option`): Checkboxen Disk/Treble/Bass/Alto/Tenor,
  bei Notentypen zusätzlich **Grand Staff**.
- **Noten-Auswahl** (`add_note_option`): Dropdown für die Note (C…B × ♮/♯/♭,
  optional ♯♯/♭♭) **plus** Oktav-Dropdown (2–6). Die Beschriftung folgt dem
  **Noten-Namenssystem** (`musictheory_notenaming`): Englisch (C D E … B) /
  Deutsch (C D E … **H** = B-natürlich, B = B-♭) / Fixed-Do-Symbole / Fixed-Do-Wörter.
- **Tonart-Auswahl** (`add_key_option`): Dropdown über alle Tonarten
  (z. B. `CnM` = C-Dur … Moll-Tonarten), bei manchen Typen inkl. „leeres Vorzeichen".
- **Richtung / Qualität+Größe / Leiter-Typ / Akkord-Qualität**: Checkbox-Gruppen
  (`add_direction_option`, `add_quality_size_option`, `add_scaletype_option`,
  `add_chordquality_option`) — bei Fixed-Typen eine Auswahl, bei Random-Typen
  mehrere anwählbar (aus denen pro Versuch gezogen wird).
- **Audio-Block** (`add_audio_options`, fast immer dabei): Reference Note (Textfeld),
  Wiedergabelimit, Tempo (BPM), Instrument-Dropdown (~26 Instrumente: piano, organ,
  epiano, cello, violin, strings, clarinet, trompete, xylophone, …),
  „Play my answer", „Instrumentenwahl durch Schüler", Metronom (nur Rhythmus),
  Count-In, „Embedded Audio".
- **Tastenatur-Auswahl** (`add_keyboard_input_option`): ob der Schuler die Antwort
  auch über das On-Screen-Klavier geben darf.
- **Keyboard-Eingabe-Typen** (`keyboard-input*`): Modus-Dropdown **Einzelton /
  Akkord (Reihenfolge egal) / Sequenz (geordnet)** + Textfeld „Antwort-Töne"
  im kanonischen Format, z. B. `C4,E4,G4`.
- **Random-Blöcke**:
  - „Eigene Beispiele" (`add_random_examples_option`): Textarea, **ein Beispiel pro
    Zeile**, leere Zeilen und `#`-Zeilen werden ignoriert; Format = kanonische Tokens
    oder ABC-Subset (z. B. `clef=bass note=G3`, `C4+E4+G4:q,F4:q` oder `[CEG] [DFA]`).
  - „Vereinfachungen" (`add_random_simplification_options`): Checkboxen
    „doppelte Vorzeichen vermeiden" / „verwirrende Tonarten vermeiden".
  - „Kompositions-Presets" (`add_composition_generation_options`, bei den
    Kompositions-Typen auch bei Fixed-Fragen): Schwierigkeits-Dropdown
    (Beginner/Intermediate/Advanced/Custom) + Tonart/Modus, Pausen, Dichte,
    Kontur, Stimmen, Kadenz, Umkehrungen, Septimen + **„Generieren"-Button**,
    der das Materialfeld automatisch füllt.
- **Graphischer Editor** (`add_graphical_editor`, bei Rhythmus/Melodie/Akkordfolge):
  JS-Editor mit zwei Modi — **graphisch** (Notenwerte per Klick auf das Notensystem
  setzen) und **ABC** (Notation eintippen) — inkl. Wiedergabe (Tempo/Instrument)
  und Synchronisation mit dem Material-Textfeld.
- **Material-Token-Formate** (Help-Texte der Formularfelder):
  - **Rhythmus**: kommagetrennte Werte-Tokens: `w h q e s`, optional Punkt dahinter,
    `r`-Präfix für Pausen, Tuplet-Suffix `*num/den` (z. B. `q,e,e,q`).
  - **Melodie**: Ereignisse `Tonhöhe:Wert`, Tonhöhe = Buchstabe + Vorzeichen
    (`n # b x bb`) + Register, z. B. `G3:q,B3:q,D4:q`; Pause = `R:q`.
  - **Akkordfolge**: wie Melodie, Akkorde als `+`-verknüpfte Töne: `C4+E4+G4:q`;
    Pause `R:q`.
  - **Polyphonie**: **eine Stimme pro Zeile**, je Zeile Melodie-Format.
- **Score-Typen**: ABC-Textarea + JS-Task-Builder (siehe unten bei 39/40).

---

**Deutsche Fragetexte:** Alle Fragen haben in Moodle einen deutschen Fragetext (Fragetyp / Einstellungen / Aufgabe — Quelle: `mt-german-texts.php`, wird beim Anlegen gesetzt). Die deutschen Texte verwenden die **deutschen Notennamen**: B = B&#9837; (B-natürlich heißt **H**), Es = E&#9837;, Cis = C&#9839;, Dis = D&#9839;, As = A&#9837;. Die englischen Original-Tokens (z. B. `note=Bb2`) bleiben in den Options-XML unverändert.

### Gruppe: Noten & Keyboard (8)

#### 1. `note-write` — Note aufschreiben ✅ *angelegt*
- **Aufgabe:** Eine gegebene Note auf dem Notensystem notieren (Klick auf Zeile/Linie).
- **Eingabe beim Erstellen:** Schlüssel-Checkboxen (inkl. Grand Staff);
  Noten-Dropdown (z. B. „B♭") + Oktav-Dropdown (2–6), Namenssystem umschaltbar
  (Deutsch: H/B!); Checkboxen „Vorzeichen einbeziehen" / „Register beachten";
  Tastatur-Option; Audio-Block (Referenznote, Tempo, Instrument, „Play my answer" …);
  Vorschau-Button.
- **Optionen:** Schlüssel; Note + Oktave; Alterationen/Register mitzählen ja/nein;
  Klaviatur für die Schüler-Antwort; Wiedergabe der Aufgabe.
- **Beispiel** (`mt-all-note-write`):
  - *Frage:* „Notiere die Note B2 im Bassschlüssel." — Bass-Schlüssel, Note B♭2,
    Vorzeichen einbeziehen + Register beachten an, Tempo 80, Klavier, „Play answer" an.
  - *Antwort:* Der Schuler klickt im Bass-Schlüssel auf die **2. Linie** (B-Position)
    und setzt ein **♭** davor. Bewertet wird Buchstabe B + Vorzeichen ♭ + Oktave 2.

#### 2. `note-write-random` — Note zufällig aufschreiben
- **Aufgabe:** Wie 1, aber die Note wird pro Versuch aus einer Auswahl gezogen.
- **Eingabe beim Erstellen:** Schlüssel-**Mehrfachauswahl** (z. B. Bass + Alto);
  „Eigene Beispiele"-Textarea (eine Notenspezifikation pro Zeile, z. B.
  `clef=bass note=G3`); Vereinfachungs-Checkboxen; Alterationen/Register;
  Tastatur-Option; Audio-Block.
- **Optionen:** 1 Beispiel pro Versuch; Filter „doppelte Vorzeichen / verwirrende
  Tonarten vermeiden"; Register/Alterationen ein/aus.
- **Beispiel** (`mt-all-note-write-random`):
  - *Frage:* Pro Versuch z. B. „Notiere G3 im Bassschlüssel" (aus den Beispielen
    `clef=bass note=G3` und `clef=alto note=Db4`).
  - *Antwort:* G3 im Bass = **4. Space** (zwischen der 4. Linie F3 und der 5. Linie A3)
    — Klick auf diese Position, kein Vorzeichen.

#### 3. `note-identify` — Note bestimmen
- **Aufgabe:** Eine **angezeigte** Note als Buchstabe + Vorzeichen identifizieren
  (Dropdowns/Texteingabe, kein Notieren).
- **Eingabe beim Erstellen:** Schlüssel-Checkboxen; Noten-Dropdown + Oktave;
  Checkboxen Alterationen/Register. **Kein** Audio-/Klaviatur-Block nötig.
- **Optionen:** Zielnote; Alterationen/Register zählen mit oder nicht.
- **Beispiel** (`mt-all-note-identify`):
  - *Frage:* „Bestimme die angezeigte Note." — Im **Altschlüssel** ist **E♭4**
    notiert (4. Linie = E-Position, mit ♭).
  - *Antwort:* Schuler wählt **E** + **♭** (Register egal, „include register" ist aus).

#### 4. `note-identify-random` — Note zufällig bestimmen
- **Aufgabe:** Wie 3, Zielnote pro Versuch gezogen.
- **Eingabe beim Erstellen:** Schlüssel-Mehrfachauswahl; eigene Beispiele;
  Vereinfachungen; Register/Alterationen.
- **Optionen:** Register beachten an/aus; Filter.
- **Beispiel** (`mt-all-note-identify-random`):
  - *Frage:* Pro Versuch z. B. A4 im Disk-Schlüssel (Beispiele `clef=treble note=A4`,
    `clef=tenor note=C4`), Register beachten **an**.
  - *Antwort:* Schuler nennt **A** + **Oktave 4** (weil Register zählt).

#### 5. `note-aural-write` — Note nach Gehör aufschreiben
- **Aufgabe:** Gehörte Note (synthetisiert) auf dem Notensystem notieren.
- **Eingabe beim Erstellen:** Wie `note-write` (gleiche Methode) **plus** Audio-Block
  mit Referenznote, Wiedergabelimit, Instrument, Tempo.
- **Optionen:** Zielnote heard via Instrument; Referenznote vorab; Limit;
  Klaviatur-Option; „Play my answer".
- **Beispiel** (`mt-all-note-aural-write`):
  - *Frage:* Zuerst Referenznote **C4**, dann **A3** auf der **Klarinette** (76 BPM),
    Notenschlüssel **Tenor**.
  - *Antwort:* Schuler notiert A3 im Tenor-Schlüssel (Klick auf die A-Position,
    d. h. eine Terz unter der C4-Linie des Tenor-Schlüssels).

#### 6. `note-aural-identify` — Note nach Gehör bestimmen
- **Aufgabe:** Gehörte Note als Buchstabe/Vorzeichen/Register identifizieren.
- **Eingabe beim Erstellen:** Wie `note-identify` **plus** Audio-Block.
- **Optionen:** Instrument; Tempo; Wiedergabelimit; Instrumentenwahl durch Schüler;
  „Play my answer" aus.
- **Beispiel** (`mt-all-note-aural-identify`):
  - *Frage:* **D♯4** auf dem **E-Piano**, 110 BPM, **2 Wiedergaben** möglich, Disk-Schlüssel.
  - *Antwort:* Schuler wählt **D** + **♯** + **Oktave 4**.

#### 7. `keyboard-input` — Auf Klaviatur spielen
- **Aufgabe:** Gegebene Töne/Akkorde **auf der On-Screen-Klaviatur** spielen.
- **Eingabe beim Erstellen:** Modus-Dropdown (**Einzelton / Akkord (Reihenfolge egal) /
  Sequenz (geordnet)**); Textfeld „Antwort-Töne" im Format `C4,E4,G4`; optional
  statische Referenznote (`includestaticnote` + Noten-Dropdown); „Register beachten".
- **Optionen:** Akkord-Reihenfolge egal oder streng; Referenznote; Klavier-Wiedergabe.
- **Beispiel** (`mt-all-keyboard-input`):
  - *Frage:* „Spiele die Töne C4, E4 und G4." — Modus **Akkord (Reihenfolge egal)**.
  - *Antwort:* Schuler klickt auf dem Klavier **C4 (mittleres C), E4, G4** —
    Reihenfolge egal.

#### 8. `keyboard-input-random` — Zufälligen Ton auf Klaviatur spielen
- **Aufgabe:** Wie 7, Ziel-Ton pro Versuch gezogen.
- **Eingabe beim Erstellen:** Eigene Beispiele (`note=C#4` pro Zeile);
  Vereinfachungen; Alterationen/Register.
- **Optionen:** 1 Ziel pro Versuch; Filter.
- **Beispiel** (`mt-all-keyboard-input-random`):
  - *Frage:* Pro Versuch z. B. **C♯4** (aus den Beispielen `note=C#4`, `note=F4`).
  - *Antwort:* Schuler spielt **C♯4** auf der Klaviatur.

### Gruppe: Vorzeichen (Tonarten) (4)

#### 9. `keysignature-write` — Vorzeichen notieren
- **Aufgabe:** Das Vorzeichen der gegebenen Tonart auf dem Schlüssel notieren.
- **Eingabe beim Erstellen:** Schlüssel-Checkboxen; **Tonart-Dropdown**
  (alle Dur/Moll-Tonarten, z. B. `BnM`…; hier: B-Dur).
- **Optionen:** Schlüssel; Tonart.
- **Beispiel** (`mt-all-keysignature-write`):
  - *Frage:* „Notiere das Vorzeichen von B-Dur auf dem Bassschlüssel."
  - *Antwort:* Schuler setzt im Bass-Schlüssel die **standardisierten 2 Vorzeichen
    für B-Dur: B♭ und E♭** an die üblichen Positionen.

#### 10. `keysignature-write-random` — Vorzeichen zufällig notieren
- **Aufgabe:** Wie 9, Tonart pro Versuch gezogen.
- **Eingabe beim Erstellen:** Schlüssel-Mehrfachauswahl; **nur Dur oder nur Moll**;
  eigene Beispiele (`clef=treble key=DnM`); Vereinfachungen.
- **Optionen:** Modus-Beschränkung; Filter.
- **Beispiel** (`mt-all-keysignature-write-random`):
  - *Frage:* Pro Versuch z. B. **D-Dur** im Disk-Schlüssel (Beispiele D-Dur, A-Dur).
  - *Antwort:* **2 ♯: F♯ und C♯** an den Standardpositionen.

#### 11. `keysignature-identify` — Vorzeichen bestimmen
- **Aufgabe:** Angezeigtes Vorzeichen der Tonart zuordnen (Dropdown/Text).
- **Eingabe beim Erstellen:** Schlüssel-Checkboxen; Tonart-Dropdown (Ziel).
- **Optionen:** Schlüssel; Zieltönart.
- **Beispiel** (`mt-all-keysignature-identify`):
  - *Frage:* Im **Tenor-Schlüssel** ist ein Vorzeichen mit **5 ♭** notiert.
  - *Antwort:* Schuler identifiziert **B-Moll** (B♭-Moll = 5 ♭: B♭ E♭ A♭ D♭ G♭).

#### 12. `keysignature-identify-random` — Vorzeichen zufällig bestimmen
- **Aufgabe:** Wie 11, Tonart pro Versuch.
- **Eingabe beim Erstellen:** Schlüssel-Mehrfachauswahl; nur Moll; Beispiele;
  Vereinfachungen.
- **Optionen:** nur Moll; Filter; 1 Beispiel pro Versuch.
- **Beispiel** (`mt-all-keysignature-identify-random`):
  - *Frage:* Pro Versuch z. B. **F♯-Moll** im Disk-Schlüssel (Beispiele F♯m, C-moll).
  - *Antwort:* Schuler nennt **F♯-Moll** (3 ♯: F♯ C♯ G♯).

### Gruppe: Intervalle (4)

#### 13. `interval-write` — Intervall notieren
- **Aufgabe:** Givenes Intervall (Qualität + Größe) **über/unter** der gegebenen Note
  notieren.
- **Eingabe beim Erstellen:** Schlüssel; **Richtung** (über/unter); Ausgangsnote
  (Dropdown + Oktave); **Qualitäts- und Größen-Auswahl**; Wiedergabe-Modus
  (z. B. harmonisch = beide Töne zusammen); Tastatur-Option; Audio-Block.
- **Optionen:** Richtung; Qualität (P/M/m/vermindert/übermäßig); Größe (2–8).
- **Beispiel** (`mt-all-interval-write`):
  - *Frage:* „Notiere eine große Terz unter der Note E3." — Bass, Ausgangsnote E3,
    Ziel **große Terz nach unten**, harmonische Wiedergabe.
  - *Antwort:* Schuler notiert **C3** (eine große Terz unter E3) im Bass-Schlüssel.

#### 14. `interval-write-random` — Intervall zufällig notieren
- **Aufgabe:** Wie 13, Intervall pro Versuch.
- **Eingabe beim Erstellen:** Schlüssel/Richtung/Qualitäten/Größen als
  Mehrfachauswahl; Beispiele (`clef=treble direction=below quality=P size=4 note=…`);
  Vereinfachungen.
- **Optionen:** Richtung/Qualitäten/Größen als Mehrfachauswahl; Filter; 1 pro Versuch.
- **Beispiel** (`mt-all-interval-write-random`):
  - *Frage:* Pro Versuch z. B. „Notiere eine reine Quarte unter …" (Treble/Alto,
    Richtungen über/unter, Qualitäten P/m, Größen 4/6).
  - *Antwort:* Schuler notiert die berechnete Zielnote über/unter der Givennote.

#### 15. `interval-identify` — Intervall bestimmen
- **Aufgabe:** Angezeigtes Intervall (bezogen auf die gegebene Note) benennen.
- **Eingabe beim Erstellen:** Wie 13 ohne Notieren — Schlüssel, Richtung,
  Ausgangsnote, Ziel-Qualität/-Größe, Wiedergabe.
- **Optionen:** Richtung; Qualität; Größe; Wiedergabe-Modus.
- **Beispiel** (`mt-all-interval-identify`):
  - *Frage:* Im **Altschlüssel** ist über **D4** ein **übermäßig großer vierter**
    Ton notiert (D4 → G♯4).
  - *Antwort:* Schuler nennt **Qualität: übermäßig (A)** + **Größe: 4**.

#### 16. `interval-identify-random` — Intervall zufällig bestimmen
- **Aufgabe:** Wie 15, Intervall pro Versuch.
- **Eingabe beim Erstellen:** Wie 14, aber Identifikation.
- **Optionen:** wie 15 + Filter; 1 pro Versuch.
- **Beispiel** (`mt-all-interval-identify-random`):
  - *Frage:* Pro Versuch z. B. eine große Sekunde unter G3 (Bass/Tenor, M/m/P, 2/3/5).
  - *Antwort:* Schuler nennt Qualität + Größe.

### Gruppe: Tonleitern (4)

#### 17. `scale-write` — Tonleiter aufschreiben
- **Aufgabe:** Gegebene Tonleiter auf dem Schlüssel notieren (alle Töne bis zur Oktave).
- **Eingabe beim Erstellen:** Schlüssel; **Tonika** (Noten-Dropdown + Oktave);
  **Leiter-Typ**-Auswahl (dur, natürlich/harmonisch/melodisch Moll);
  „Vorzeichenanzeige" an/aus; Tastatur-Option; Audio-Block.
- **Optionen:** Tonika; Leiter-Typ; Vorzeichen oder viele Vorzeichen als Hilfen.
- **Beispiel** (`mt-all-scale-write`):
  - *Frage:* „Schreibe die A-Dur-Tonleiter auf dem Bassschlüssel." — Bass, Tonika **A2**,
    Dur, Vorzeichenanzeige **an** (3 ♯ als Hilfen).
  - *Antwort:* **A2 B2 C♯3 D3 E3 F♯3 G♯3 A3** — Teilpunkte pro korrekter Note
    (Strategie `scale_creditbynote`).

#### 18. `scale-write-random` — Tonleiter zufällig aufschreiben
- **Aufgabe:** Wie 17, Leiter pro Versuch.
- **Eingabe beim Erstellen:** Schlüssel-Mehrfachauswahl; Leiter-Typen als Auswahl;
  Beispiele (`clef=treble tonic=E4 scaletype=natural`); Vereinfachungen.
- **Optionen:** Leiter-Typen als Auswahl; Filter; 1 pro Versuch.
- **Beispiel** (`mt-all-scale-write-random`):
  - *Frage:* Pro Versuch z. B. **E-Moll (natürlich)** im Disk-Schlüssel.
  - *Antwort:* **E F♯ G A B C D E** (1 ♯), Teilpunkte pro Note.

#### 19. `scale-identify` — Tonleiter bestimmen
- **Aufgabe:** Angezeigte Tonleiter benennen.
- **Eingabe beim Erstellen:** Wie 17 **plus** Abschnitt „Antwort-Optionen":
  welche Leiter-Typen als Antworten möglich sind (Mehrfachauswahl).
- **Optionen:** Antwort-Set z. B. {dur, natürlich, harmonisch, melodisch}.
- **Beispiel** (`mt-all-scale-identify`):
  - *Frage:* Im **Disk-Schlüssel** ist eine Leiter auf **D4** notiert
    (D E F G A B♭ C D); Antworten möglich: alle vier Typen.
  - *Antwort:* Schuler nennt **natürlich Moll** (D-Moll = 1 ♭: B♭).

#### 20. `scale-identify-random` — Tonleiter zufällig bestimmen
- **Aufgabe:** Wie 19, Leiter pro Versuch.
- **Eingabe beim Erstellen:** Wie 18 + Antwort-Set.
- **Optionen:** Antwort-Set; generierte Leiter-Typen; Filter.
- **Beispiel** (`mt-all-scale-identify-random`):
  - *Frage:* Pro Versuch z. B. eine dur-Leiter (Bass/Alto; Antworten dur/nat./harv.;
    generiert dur/nat.).
  - *Antwort:* Schuler nennt den Leiter-Typ.

### Gruppe: Akkorde (6)

#### 21. `chordquality-write` — Akkord aufschreiben
- **Aufgabe:** Givenen Akkord (Grundton + Qualität) auf dem Schlüssel notieren.
- **Eingabe beim Erstellen:** Schlüssel; **Grundton** (Noten-Dropdown);
  **Akkord-Qualitäts-Auswahl** (dur/moll/übermäßig/vermindert, Dreiklänge/Siebenzen);
  Tastatur-Option; Audio-Block.
- **Optionen:** Grundton; Qualität; Dreiklang/Siebenzen; Klaviatur-Option.
- **Beispiel** (`mt-all-chordquality-write`):
  - *Frage:* „Schreibe den verminderten Dreiklang F auf dem Bassschlüssel."
  - *Antwort:* Schuler notiert den **verminderten Dreiklang F–A♭–C♭** im Bass.

#### 22. `chordquality-write-random` — Akkord zufällig aufschreiben
- **Aufgabe:** Wie 21, Akkord pro Versuch.
- **Eingabe beim Erstellen:** Schlüssel/Qualitäten als Mehrfachauswahl;
  Beispiele (`clef=treble root=Eb quality=major`); Vereinfachungen.
- **Optionen:** Qualitäten als Auswahl; Filter; 1 pro Versuch.
- **Beispiel** (`mt-all-chordquality-write-random`):
  - *Frage:* Pro Versuch z. B. **E♭-Dur** (Treble/Alto; Qualitäten dur/übermäßig).
  - *Antwort:* **E♭–G–B♭** als Dreiklang.

#### 23. `chordquality-identify` — Akkord bestimmen
- **Aufgabe:** Grundton + Qualität des angezeigten Akkords identifizieren.
- **Eingabe beim Erstellen:** Schlüssel; Grundton-Dropdown (Ziel); Qualitäts-Auswahl.
- **Optionen:** Ziel-Grundton + -Qualität.
- **Beispiel** (`mt-all-chordquality-identify`):
  - *Frage:* Im Bass ist **G–B♭–D♭** notiert.
  - *Antwort:* Schuler nennt **Grundton G**, Qualität **vermindert**.

#### 24. `chordquality-identify-random` — Akkord zufällig bestimmen
- **Aufgabe:** Wie 23, Akkord pro Versuch.
- **Eingabe beim Erstellen:** Wie 22, aber Identifikation.
- **Optionen:** wie 23 + Filter; 1 pro Versuch.
- **Beispiel** (`mt-all-chordquality-identify-random`):
  - *Frage:* Pro Versuch z. B. **A-Moll** (Treble/Bass; Qualitäten moll/vermindert).
  - *Antwort:* Grundton + Qualität.

#### 25. `chord-aural-write` — Akkord nach Gehör aufschreiben
- **Aufgabe:** Gehörten Akkord auf dem Schlüssel notieren.
- **Eingabe beim Erstellen:** Wie 21 **plus** Audio-Block (Referenznote, Instrument,
  Tempo, Limit).
- **Optionen:** Instrument; Tempo; Limit; Referenznote.
- **Beispiel** (`mt-all-chord-aural-write`):
  - *Frage:* Zuerst Referenznote **C4**, dann einen **F-Dur-Dreiklang auf der
    Orgel** (84 BPM), Notenschlüssel **Tenor**.
  - *Antwort:* Schuler notiert **F–A–C** im Tenor-Schlüssel.

#### 26. `chord-aural-identify` — Akkord nach Gehör bestimmen
- **Aufgabe:** Gehörten Akkord (Grundton + Qualität) identifizieren.
- **Eingabe beim Erstellen:** Wie 23 **plus** Audio-Block.
- **Optionen:** Instrument; Tempo; Wiedergabelimit; Instrumentenwahl aus.
- **Beispiel** (`mt-all-chord-aural-identify`):
  - *Frage:* **A♭-Dur auf dem Cembalo** (96 BPM), **3 Wiedergaben**, Disk-Schlüssel,
    Instrumentenwahl aus, „Play my answer" aus.
  - *Antwort:* Schuler nennt **Grundton A♭**, Qualität **dur**.

### Gruppe: Harmonische Funktionen (4)

#### 27. `harmonicfunction-write` — Funktion aufschreiben
- **Aufgabe:** Gegebene harmonische Funktion in gegebener Tonart aufschreiben.
- **Eingabe beim Erstellen:** Schlüssel; **Tonart-Dropdown** (inkl. leerem Vorzeichen);
  **Funktions-Gruppe** aus drei Dropdowns: *primär* (u. a. Gr/Fr/It = verminderte
  Sexten), *Umkehrungserweiterung* (Lage), *sekundär* (keine / /ii / /iii / /III /
  /IV / /iv / /V / …); „Vorzeichenanzeige"; Tastatur-Option.
- **Optionen:** Funktionstyp-Dropdowns; Tonart; Vorzeichen als Hilfe.
- **Beispiel** (`mt-all-harmonicfunction-write`):
  - *Frage:* „Schreibe die Töne von ii6 in D-Dur auf dem Bassschlüssel." — D-Dur,
    Funktion **ii6** (erste Umkehrung), Vorzeichenanzeige an.
  - *Antwort:* ii = E–G–B; **ii6 = Umkehrung → G im Bass**: Schuler notiert
    **G–B–E** (G in der Bass-Lage).

#### 28. `harmonicfunction-write-random` — Funktion zufällig aufschreiben
- **Aufgabe:** Wie 27, Funktion pro Versuch.
- **Eingabe beim Erstellen:** Schlüssel/Modi als Auswahl; Funktionstypen
  (diatonische Dreiklänge, Sekundar-Dominanten, Siebenzen); Beispiele; Vereinfachungen.
- **Optionen:** Tonart/Modus; Funktionstypen; Filter; 1 pro Versuch.
- **Beispiel** (`mt-all-harmonicfunction-write-random`):
  - *Frage:* Pro Versuch z. B. eine Sekundar-Dominante mit Siebene (Treble/Bass,
    Dur/Moll).
  - *Antwort:* Schuler notiert die Tone der gewählten Funktion.

#### 29. `harmonicfunction-identify` — Funktion bestimmen
- **Aufgabe:** Angezeigte Funktion in gegebener Tonart benennen.
- **Eingabe beim Erstellen:** Wie 27 **plus** Antwort-Typen als Checkbox-Gruppe
  (z. B. diatonische Dreiklänge, Sekundar-Dreiklänge).
- **Optionen:** Antwort-Typen; Tonart; Vorzeichenanzeige aus.
- **Beispiel** (`mt-all-harmonicfunction-identify`):
  - *Frage:* Im **Disk-Schlüssel** (ohne Vorzeichenanzeige) ist in **a-Moll**
    **E–G♯–B mit G♯ im Bass** notiert.
  - *Antwort:* Schuler nennt **V6** (Dominante mit Sexte = 1. Umkehrung).

#### 30. `harmonicfunction-identify-random` — Funktion zufällig bestimmen
- **Aufgabe:** Wie 29, Funktion pro Versuch.
- **Eingabe beim Erstellen:** Wie 28 + Antwort-Typen (Dominant-Siebenzen,
  Sekundar-Dominant-Siebenzen); Vorzeichenanzeige an.
- **Optionen:** Antwort-Typen (Siebenzen); Vorzeichenanzeige an; Filter.
- **Beispiel** (`mt-all-harmonicfunction-identify-random`):
  - *Frage:* Pro Versuch z. B. eine Dominante mit Siebene in Dur (Treble/Bass).
  - *Antwort:* Schuler nennt die Funktion.

### Gruppe: Rhythmus, Melodie, Progression (6)

#### 31. `rhythm-write` — Rhythmus aufschreiben
- **Aufgabe:** Gehörten Rhythmus **notieren** (Werte auf das System setzen).
- **Eingabe beim Erstellen:** **Taktart** (Zähler/Nenner); **Taktanzahl**;
  **erlaubte Notenwerte** (Checkboxen w/h/q/e/s); **Material auf drei Wegen**:
  (a) Textfeld mit Token-Liste (`q,e,e,q`), (b) **ABC-Textarea** (wird beim Speichern
  konvertiert), (c) **graphischer Editor** (Klick-Modus auf dem Notensystem,
  Umschalter graphisch↔ABC, Wiedergabe). Zusätzlich: **Kompositions-Preset +
  „Generieren"-Button** (füllt das Material automatisch). Audio: **Metronom**,
  **Count-In**, Instrument (Schlagzeug: Holzblock), Tempo, Limit.
- **Optionen:** Taktart; Taktanzahl; erlaubte Werte; Metronom/Count-In; Wiedergabelimit.
- **Beispiel** (`mt-all-rhythm-write`):
  - *Frage:* **3/4, 1 Takt**, Material `q,e,e,q` (Viertel–Achtel–Achtel–Viertel),
    Holzblock, 84 BPM, Metronom an, Count-In aus, **2 Wiedergaben**.
  - *Antwort:* Schuler notiert: **Viertel, zwei Achtel, Viertel** (Klicks im
    graphischen Editor). Teilpunkte pro korrektem Onset (`rhythm_creditbynote`).

#### 32. `rhythm-write-random` — Rhythmus zufällig aufschreiben
- **Aufgabe:** Wie 31, Rhythmus pro Versuch.
- **Eingabe beim Erstellen:** Wie 31, zusätzlich **Kompositions-Presets**
  (z. B. „custom, dichter Rhythmus mit Pausen") und **eigene ABC-Beispiele**
  (`L:1/4 C D E z` pro Zeile); Count-In an/aus.
- **Optionen:** 2/4, 2 Takte; Metronom + Count-In an; Preset/Beispiele.
- **Beispiel** (`mt-all-rhythm-write-random`):
  - *Frage:* **2/4, 2 Takte**, Preset „custom" (dicht, mit Pausen) bzw. Beispiel
    `q,e,e,q,q`; Metronom + **Count-In an**.
  - *Antwort:* Schuler notiert den pro Versuch gezogenen Rhythmus.

#### 33. `melody-write` — Melodie aufschreiben
- **Aufgabe:** Gehörte Melodie auf dem Schlüssel notieren (Tonhöhen + Werte).
- **Eingabe beim Erstellen:** Schlüssel; Taktart; Taktanzahl; erlaubte Werte;
  **Material**: Token-Liste (`G3:q,B3:q,D4:q`), **ABC-Textarea** oder
  **graphischer Editor**; Preset/Generieren; Audio: **Referenznote**, Instrument
  (Cello), Tempo, Limit, Instrumentenwahl, „Play my answer".
- **Optionen:** Referenznote; 1 Wiedergabe; Instrumentenwahl; „Play my answer".
- **Beispiel** (`mt-all-melody-write`):
  - *Frage:* **Bass, 3/4, 1 Takt**, Melodie `G3:q,B3:q,D4:q` (drei Viertel),
    Cello, 72 BPM, **1 Wiedergabe**, Referenznote **G3**.
  - *Antwort:* Schuler notiert **G3, B3, D4** als Viertel im Bass.
    Teilpunkte pro Note (`melody_creditbynote`).

#### 34. `melody-write-random` — Melodie zufällig aufschreiben
- **Aufgabe:** Wie 33, Melodie pro Versuch.
- **Eingabe beim Erstellen:** Wie 33 + Presets („beginner: D-Dur, Bogenkontur,
  Dominanz-Kadenz") + eigene Beispiele (`E4:h,F4:h` bzw. ABC `L:1/4 E F E F`).
- **Optionen:** Preset „beginner"; Filter; 1 pro Versuch.
- **Beispiel** (`mt-all-melody-write-random`):
  - *Frage:* **Alto, 4/4, 1 Takt**, Preset „beginner" (D-Dur, Bogenkontur).
  - *Antwort:* Schuler notiert die gezogene Melodie.

#### 35. `chordprogression-write` — Akkordfolge aufschreiben
- **Aufgabe:** Gehörte **Akkordfolge** notieren.
- **Eingabe beim Erstellen:** Schlüssel; Taktart; Taktanzahl; **Material**:
  Token-Liste (`C3+E3+G3:q,F3+A3+C4:q,G3+B3+D4:q`), **ABC-Textarea** oder
  **graphischer Editor**; Preset/Generieren; Audio: Referenznote, Instrument
  (Streicher), Tempo.
- **Optionen:** Referenznote; Instrument; drei Viertel-Akkorde; 1 Takt.
- **Beispiel** (`mt-all-chordprogression-write`):
  - *Frage:* **Bass, 3/4, 1 Takt**, Progression **C–F–G** (je Viertel),
    Streicher, 88 BPM, Referenznote C3.
  - *Antwort:* Schuler notiert drei Viertel-Akkorde: **C-Dur, F-Dur, G-Dur**.
    Teilpunkte pro Akkord-Ereignis (`chordprogression_creditbyevent`).

#### 36. `chordprogression-write-random` — Akkordfolge zufällig aufschreiben
- **Aufgabe:** Wie 35, Progression pro Versuch.
- **Eingabe beim Erstellen:** Wie 35 + Presets („intermediate: D-Dur, Dominanzkadenz,
  **Umkehrungen an, Siebenzen aus**") + eigene Beispiele
  (`C4+E4+G4:h,F4+A4+C5:q,…` bzw. ABC `[CEG] [DFA]`).
- **Optionen:** Umkehrungen an, Siebenzen aus; 2 Takte; 1 pro Versuch.
- **Beispiel** (`mt-all-chordprogression-write-random`):
  - *Frage:* **Alto, 4/4, 2 Takte**, Preset „intermediate" mit Umkehrungen.
  - *Antwort:* Schuler notiert die gezogene Progression (inkl. Umkehrungen).

### Gruppe: Polyphonie (2)

#### 37. `polyphony-write` — mehrstimmigen Satz aufschreiben
- **Aufgabe:** Gehörte **zwei Stimmen** gleichzeitig notieren.
- **Eingabe beim Erstellen:** Schlüssel; Taktart; Taktanzahl;
  **„erste Note jeder Stimme anzeigen"** (Checkbox); **Material-Textarea: eine
  Stimme pro Zeile** (Melodie-Format je Zeile, z. B. `G3:q,A3:q,B3:q` ⏎ `G3:q,B3:h`)
  oder Editor; Preset/Generieren; Tastatur-Option; Audio: Instrument (Orgel), Tempo.
- **Optionen:** erste Note anzeigen; Instrument; Tempo; 1 Takt.
- **Beispiel** (`mt-all-polyphony-write`):
  - *Frage:* **Bass, 3/4, 1 Takt**, Stimme 1 `G3:q,A3:q,B3:q`, Stimme 2 `G3:q,B3:h`,
    Orgel, 80 BPM; **erste Note jeder Stimme wird angezeigt**.
  - *Antwort:* Schuler notiert beide Stimmen (Teilpunkte pro Ereignis,
    `polyphony_creditbyevent`): Obere Stimme G3–A3–B3 (Viertel), untere G3 (Viertel)
    + B3 (Halbe).

#### 38. `polyphony-write-random` — mehrstimmigen Satz zufällig aufschreiben
- **Aufgabe:** Wie 37, Satz pro Versuch.
- **Eingabe beim Erstellen:** Wie 37 + Presets („advanced: C-Dur, Pausen,
  Wellenkontur, Dominanzkadenz") + Beispiele (zwei Zeilen, `|`-getrennt).
- **Optionen:** Preset „advanced" (Pausen, Kontur); 1 pro Versuch.
- **Beispiel** (`mt-all-polyphony-write-random`):
  - *Frage:* **Disk, 3/4, 1 Takt**, Preset „advanced" (zwei Stimmen, Pausen).
  - *Antwort:* Schuler notiert beide Stimmen des gezogenen Beispiels.

### Gruppe: Score-Analyse & Matching (2)

#### 39. `score-analysis` — Partitur analysieren
- **Aufgabe:** Angezeigte Partitur analysieren: **markierte Noten** benennen
  (Dropdowns: Tonname, Notenwert).
- **Eingabe beim Erstellen:** **ABC-Score-Textarea (Pflicht)**, z. B.
  `3/4, G-Dur: G A B | c d e |`; dann **JS-Task-Builder**: im gerenderten Score
  Klick auf eine Note → Dropdown-Typ zuweisen (**Tonname** oder **Notenwert**);
  “Embedded Audio" (Score selbst abspielen) + Instrument/Tempo; Shuffle an/aus.
- **Optionen:** Anzahl/Art der Task-Gruppen; Shuffle; Score-Wiedergabe.
- **Beispiel** (`mt-all-score-analysis`):
  - *Frage:* Score in **G-Dur, 3/4** (`G A B | c d e |` = G4 A4 B4 | C5 D5 E5);
    markiert: **G** und **c** (Dropdown „Tonname"), **B** (Dropdown „Notenwert");
    Shuffle aus.
  - *Antwort:* Für G → **„G"**, für c → **„C"**, für B → **„Viertel"**
    (ABC-Standard `L:1/4`). Teilpunkte pro Markierung (`scoreanalysis_creditbymark`).

#### 40. `score-match` — Partitur-Stücke zuordnen
- **Aufgabe:** Gehörte **Clips** den richtigen **Taktbereichen** der Partitur zuordnen.
- **Eingabe beim Erstellen:** **Modus-Dropdown**: „**Eine Partitur: Clips Regionen
  zuordnen**" oder „Mehrere Scores: passenden Ausschnitt wählen"; **ABC-Textarea**;
  **JS-Regionen-Builder** (Name + Taktbereich, z. B. A = Takt 1) und
  **Clip-Zuordnung** (Clip → Regions-Antwortpaar); Prompt-Shuffle.
- **Optionen:** One-Score-Modus; Prompt-Shuffle; 3 Regionen/Clips.
- **Beispiel** (`mt-all-score-match`):
  - *Frage:* **One-Score-Modus**, Score **F-Dur, 3/4** (`F G A | B c d | e f g |`);
    Regionen **A/B/C = Takte 1/2/3**; **Clips 1/2/3** = Audio der jeweiligen Takte;
    Prompts shuffled.
  - *Antwort:* Schuler ordnet **Clip 1 → A, Clip 2 → B, Clip 3 → C**.
    Teilpunkte pro Prompt (`scorematch_creditbyprompt`).

---

## 3. Angelegte Fragen (Status)

| # | Subtyp | Frage-ID | idnumber | Quiz-Slot | Status |
| --- | --- | --- | --- | --- | --- |
| 1 | `note-write` | **21031** | `mt-all-note-write` | 1227 (Slot 1, Seite 1) | ✅ angelegt + verifiziert |

Verifikation Frage 21031:
- `mdl_qtype_musictheory`: Subtyp `note-write`, Strategie `qtype_musictheory_strategy_note_allornothing`
- Options-XML korrekt: `considerregister=true`, `includealterations=true`, Note **B/b/2**, Clef **bass**
- Auf der Quiz-Bearbeitungsseite sichtbar (HTTP 200, Bearbeiten-Link vorhanden)
- Screenshot: [`screenshots/quiz-edit-note-write.jpeg`](screenshots/quiz-edit-note-write.jpeg) —
  Quiz-Bearbeitungsseite mit der Frage (Noten-Symbol ♩♭, Kategorie-Filter sichtbar)
- **REST (39):** mit `php mt-create-question.php <subtype>` einzeln anlegen

---

## 4. Nützliche Befehle

```bash
# Neue Frage anlegen (Subtyp aus der 40er-Liste, z. B. note-identify):
/Applications/MAMP/bin/php/php8.3.9/bin/php \
  /Users/norbertforster/develope/moodle/mt-create-question.php note-identify

# DB-Pruefung (Options-Felder einer Frage):
/Applications/MAMP/Library/bin/mysql80/bin/mysql \
  --socket=/Applications/MAMP/tmp/mysql/mysql.sock -u m4 -p12345 mod6_nov_26 \
  -e "SELECT musictheory_musicqtype, musictheory_gradingstrategy, musictheory_optionsxml \
      FROM mdl_qtype_musictheory WHERE questionid=<ID>\G" 2>&1 | grep -v Warning

# Quiz-Slots anzeigen:
... -e "SELECT s.id, s.slot, s.page, qbe.idnumber FROM mdl_quiz_slots s \
      JOIN mdl_question_references r ON r.itemid=s.id \
      JOIN mdl_question_bank_entries qbe ON qbe.id=r.questionbankentryid \
      WHERE s.quizid=167;" 2>&1 | grep -v Warning
```

## 5. Offene Punkte / Risiken

- Plugin 2.9.16 zielt auf Moodle 5.2/5.3, läuft hier auf **6.0dev ALPHA** → experimentell;
  einzelne Renderpfade (z. B. `questioncategory`-Element im Editierformular) werfen
  unter Umständen Coding-Exceptions — created Fragen sind aber im **Quiz-Slot** nutzbar.
- Die 40-vs-41-Diskrepanz: Code zählt **40** Subtypen (registry + Formular-Select).
  Falls im UI eine 41. Option sichtbar war, bitte Screenshot/Name — sonst als Zähl-Dopplung abhaken.
- Core-Update (`moodle6-update.sh`) bleibt auf ausdrücklichen Wunsch **nicht** ausgeführt.