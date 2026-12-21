# Optionen-Matrix Musiktheorie-Fragetypen

Stand: 2026-12-21 05:59 - qtype_musictheory 2.9.16 (version 2026121216)
Quelle: `edit_musictheory_form.php + classes/local/subtype_registry.php` (1:1 aus dem Edit-Formular-Code).
X = Option beim Subtyp wirksam; `-` = nicht vorhanden. Details je Option: `optionen-matrix.json`.

## Subtyp-Uebersicht

| Subtyp | Bezeichnung | Prompt | Vorschau | Klaviatur | Optionen (Anzahl) |
|---|---|---|---|---|---|
| `note-write` | Note aufschreiben | Notation | Ja | Ja | 15 |
| `note-write-random` | Note aufschreiben (Zufall) | Notation | Ja | Ja | 20 |
| `note-identify` | Notenbestimmung | Notation | Ja | - | 14 |
| `note-identify-random` | Notenbestimmung (Zufall) | Notation | Ja | - | 19 |
| `note-aural-identify` | Notenbestimmung nach Gehör | Audio | - | - | 13 |
| `note-aural-write` | Notendiktat (hören und aufschreiben) | Audio | - | Ja | 14 |
| `keyboard-input` | Klaviereingabe | Notation | - | - | 18 |
| `keyboard-input-random` | Klaviereingabe (Zufall) | Notation | - | - | 11 |
| `keysignature-write` | Vorzeichen aufschreiben | Notation | Ja | - | 9 |
| `keysignature-write-random` | Vorzeichen aufschreiben (Zufall) | Notation | Ja | - | 19 |
| `keysignature-identify` | Vorzeichenbestimmung | Notation | Ja | - | 9 |
| `keysignature-identify-random` | Vorzeichenbestimmung (Zufall) | Notation | Ja | - | 19 |
| `interval-write` | Intervall aufschreiben | Notation | Ja | Ja | 17 |
| `interval-write-random` | Intervall aufschreiben (Zufall) | Notation | Ja | Ja | 42 |
| `interval-identify` | Intervallbestimmung | Notation | Ja | - | 16 |
| `interval-identify-random` | Intervallbestimmung (Zufall) | Notation | Ja | - | 38 |
| `scale-write` | Tonleiter aufschreiben | Notation | Ja | Ja | 15 |
| `scale-write-random` | Tonleiter aufschreiben (Zufall) | Notation | Ja | Ja | 24 |
| `scale-identify` | Tonleiterbestimmung | Notation | Ja | - | 20 |
| `scale-identify-random` | Tonleiterbestimmung (Zufall) | Notation | Ja | - | 29 |
| `chordquality-write` | Akkordqualität aufschreiben | Notation | Ja | Ja | 13 |
| `chordquality-write-random` | Akkordqualität aufschreiben (Zufall) | Notation | Ja | Ja | 23 |
| `chordquality-identify` | Akkordqualitätsbestimmung | Notation | Ja | - | 13 |
| `chordquality-identify-random` | Akkordqualitätsbestimmung (Zufall) | Notation | Ja | - | 22 |
| `chord-aural-identify` | Akkordbestimmung nach Gehör | Audio | - | - | 12 |
| `chord-aural-write` | Akkorddiktat (hören und aufschreiben) | Audio | - | Ja | 12 |
| `harmonicfunction-write` | Schreiben der harmonischen Funktion | Notation | Ja | Ja | 14 |
| `harmonicfunction-write-random` | Schreiben der harmonischen Funktion (Zufall) | Notation | Ja | Ja | 38 |
| `harmonicfunction-identify` | Bestimmung der harmonischen Funktion | Notation | Ja | - | 30 |
| `harmonicfunction-identify-random` | Bestimmung der harmonischen Funktion (Zufall) | Notation | Ja | - | 37 |
| `rhythm-write` | Rhythmusdiktat (hören und aufschreiben) | Audio | - | - | 31 |
| `rhythm-write-random` | Rhythmusdiktat (Zufall) | Audio | - | - | 29 |
| `melody-write` | Melodiediktat (hören und aufschreiben) | Audio | - | Ja | 37 |
| `melody-write-random` | Melodiediktat (Zufall) | Audio | - | Ja | 35 |
| `chordprogression-write` | Akkordfolgendiktat (hören und aufschreiben) | Audio | - | Ja | 24 |
| `chordprogression-write-random` | Akkordfolgendiktat (Zufall) | Audio | - | Ja | 21 |
| `polyphony-write` | Mehrstimmiges Diktat (hören und aufschreiben) | Audio | - | Ja | 23 |
| `polyphony-write-random` | Mehrstimmiges Diktat (Zufall) | Audio | - | Ja | 22 |
| `score-analysis` | Partituranalyse | Notation | - | - | 5 |
| `score-match` | Partitur-Zuordnung | Audio | - | - | 10 |

## Matrix (Kern-Optionen)

| Option | note-w | note-w-r | note-i | note-i-r | note-aural-i | note-aural-w | keyboard-input | keyboard-input-r | ks-w | ks-w-r | ks-i | ks-i-r | interval-w | interval-w-r | interval-i | interval-i-r | scale-w | scale-w-r | scale-i | scale-i-r | cq-w | cq-w-r | cq-i | cq-i-r | chord-aural-i | chord-aural-w | hf-w | hf-w-r | hf-i | hf-i-r | rhythm-w | rhythm-w-r | melody-w | melody-w-r | chordprogression-w | chordprogression-w-r | polyphony-w | polyphony-w-r | score-analysis | score-match |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `musictheory_clef` | X | - | X | - | X | X | - | - | X | - | X | - | X | - | X | - | X | - | X | - | X | - | X | - | X | X | X | - | X | - | - | - | X | X | X | X | X | X | - | - |
| `musictheory_givennoteletter` | X | - | X | - | X | X | X | - | - | - | - | - | X | - | X | - | X | - | X | - | X | - | X | - | X | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| `musictheory_givennoteaccidental` | X | - | X | - | X | X | X | - | - | - | - | - | X | - | X | - | X | - | X | - | X | - | X | - | X | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| `musictheory_givennoteregister` | X | - | X | - | X | X | X | - | - | - | - | - | X | - | X | - | X | - | X | - | - | - | X | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| `musictheory_includealterations` | X | X | X | X | X | X | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| `musictheory_considerregister` | X | X | X | X | X | X | X | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| `musictheory_keyboardinput` | X | X | - | - | - | X | - | - | - | - | - | - | X | X | - | - | X | X | - | - | X | X | - | - | - | X | X | X | - | - | - | - | X | X | X | X | X | X | - | - |
| `musictheory_keymode` | - | - | - | - | - | - | - | - | X | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | X | - | - | - | - | - | - | - | - | - | - | - |
| `musictheory_displaykeysignature` | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | X | X | X | - | - | - | - | - | - | X | X | X | X | - | - | - | - | - | - | - | - | - | - |
| `musictheory_direction` | - | - | - | - | - | - | - | - | - | - | - | - | X | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| `musictheory_scaletype` | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| `musictheory_chordquality` | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | X | - | X | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| `musictheory_hfprimary` | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | X | - | - | - | - | - | - | - | - | - | - | - |
| `musictheory_showfirstnote` | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | X | X | - | X | X | - | - |
| `musictheory_reference` | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | - | X |
| `musictheory_replaylimit` | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | - | X |
| `musictheory_tempo` | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | - | X |
| `musictheory_instrument` | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | X | - | X |
| `musictheory_metronome` | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | X | X | X | X | X | X | X | - | - |
| `musictheory_intervalplayback` | - | - | - | - | - | - | - | - | - | - | - | - | X | X | X | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
