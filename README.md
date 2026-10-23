# gem-ws-to-midi

Convert songs and styles from **GEM (General Music) WS1, WS2 and WS3** arranger
workstations, also known as **GEM WS I, WS II and WS III**, into Standard MIDI
Files.

These keyboards save their memory to 3.5" floppy disks as `.ALL` files, in an
undocumented format. Thirty years later the keyboards are rare, floppy drives
are failing, and the music on those disks risks being lost. `gemws_to_midi.py`
reads the floppy files directly on any computer and turns them into MIDI files
you can play, edit or archive in any DAW, notation program or General MIDI
player.

- No keyboard needed, no floppy-to-SysEx transfer, no dependencies:
  one Python file, standard library only.
- Songs come out as multitrack MIDI with tempo, time signature, instruments,
  drums, dynamics, pedal, pitch bend and volume fades.
- User styles (accompaniment patterns) can be exported with all their
  sections (main loop, variation, fill, intro/ending), or played back over
  **a chord progression you type in**, with `[Intro]`, `[Fill]`, `[Var]` and
  `[End]` cues just like the buttons on the keyboard.
- The reverse-engineered file format is documented in [FORMAT.md](FORMAT.md).

> Developed and verified with WS2 floppy dumps (about 190 files from
> factory, commercial and user disks). WS1, WS2 and WS3 (and the WS400) share
> the same `.ALL` floppy format; reports from WS1/WS3 owners are welcome.

---

## Contents

- [Quick start](#quick-start)
- [What it converts](#what-it-converts)
- [Usage](#usage)
  - [Songs](#songs)
  - [Styles](#styles)
  - [Playing a style over chords](#playing-a-style-over-chords)
  - [All options](#all-options)
- [What the MIDI files contain](#what-the-midi-files-contain)
- [The demo disk](#the-demo-disk)
- [Accuracy and limitations](#accuracy-and-limitations)
- [File format](#file-format) (details in [FORMAT.md](FORMAT.md))
- [Credits and references](#credits-and-references)
- [License](#license)

---

## Quick start

Requirements: Python 3.7 or newer. Nothing to install.

```sh
git clone <this repository> gem-ws-to-midi
cd gem-ws-to-midi

# convert every song on the included demo disk into ./midi
python3 gemws_to_midi.py demo/*.ALL
```

```
demo/BACH.ALL: 1 part(s), 28 bars -> BACH.mid
demo/BIRDLND.ALL: 1 part(s), 226 bars -> BIRDLND.mid
...
demo/WSDEMO.ALL: 6 part(s), 83 bars -> WSDEMO.mid
```

Open the files in `midi/` with any MIDI player or DAW. To convert your own
disks, copy the `.ALL` files from the floppy and point the tool at them:

```sh
python3 gemws_to_midi.py -o my_midi /path/to/floppy/*.ALL
```

---

## What it converts

| Floppy file | What it is | What you get |
|---|---|---|
| `*.ALL` | Complete memory dump (60,415 bytes): sounds, setups, drum kit, songs and user styles | Songs, and optionally styles, as MIDI |
| `*.SEQ` | Only the sequencer part of a dump (43,007 bytes) | Songs as MIDI. Sound names and setups are read from a `.VCE` and a `.GLO` file in the same folder, if present |
| `*.VCE` | Only the sounds | Used together with a `.SEQ` file |
| `*.GLO` | Only the setups ("globals") | Used together with a `.SEQ` file |

**Songs.** A dump holds up to 32 song slots. Many disks split one song into
several slots (intro, verses, chorus, ending), which the keyboard chains
together. By default the converter joins all songs of a file into one MIDI
file, in the keyboard's own **song chain** order, with a marker at each part.
With `--split` every slot becomes its own file.

**Styles.** A dump holds up to 32 user styles. Each style has up to four
patterns, one for each arranger button on the keyboard:

| Section | What it is | Typical length |
|---|---|---|
| Main | The accompaniment loop | 1 to 4 bars |
| Variation | An alternative loop (not every style has one) | same as Main |
| Fill | A drum break played once, before going back to the loop | 1 bar |
| Intro/Ending | Played once at the start or at the end (one pattern serves both) | 1 to 8 bars |

Styles can be exported as they are, or rendered over any chord progression,
with the bass and accompaniment following the chords as the keyboard's
arranger would, and the sections triggered where you place them.

---

## Usage

```
python3 gemws_to_midi.py [options] FILE [FILE ...]
```

Output goes to `./midi` unless you pass `-o DIR`.

### Songs

```sh
# all songs of a disk, one MIDI file per .ALL file
python3 gemws_to_midi.py -o midi disk1/*.ALL

# one MIDI file per song slot (useful when a file holds unrelated songs)
python3 gemws_to_midi.py --split -o midi demo/WSDEMO.ALL
#  -> WSDEMO_09_DEMO_1.mid, WSDEMO_07_DEMO_2.mid, ...  (numbers are the slots)

# show details: bars, time signature, tempo, notes and sounds of each part
python3 gemws_to_midi.py -v demo/ESPANA.ALL
#   slot  1 "PATT1": 8 bars, 2/4, tempo 124.0, 306 notes, sounds ['E.BASS', 'TRUMPET', 'JAZZGTR', 'FL.HORN']
#   ...

# a .SEQ file (sounds and setups are taken from the .VCE/.GLO next to it)
python3 gemws_to_midi.py demo/WSDEMO.SEQ
```

### Styles

```sh
# list the user styles of a file, with their sections
python3 gemws_to_midi.py --list-styles demo/NEWSTYL.ALL
#   style  1 "Twist": 2 bars, 4/4, tempo 172, sounds ['E.BASS', 'HARPSI', 'BRASS', 'JAZZGTR']
#       sections: Main 2 bars, Variation 2 bars, Fill 2 bars, Intro/Ending 4 bars
#   style  2 "Funk2": 4 bars, 4/4, tempo 84, sounds ['E.BASS', 'RHODX', 'HARPSI', 'HARMO']
#       sections: Main 4 bars, Variation 4 bars, Fill 1 bar, Intro/Ending 1 bar
#   ...

# export every style exactly as stored: Main, Variation, Fill and Ending
# one after the other, each section marked in the MIDI file
python3 gemws_to_midi.py --styles -o styles demo/NEWSTYL.ALL
#  -> NEWSTYL_style01_Twist.mid, NEWSTYL_style02_Funk2.mid, ...

# only some styles (numbers as shown by --list-styles)
python3 gemws_to_midi.py --style 1,17 -o styles demo/NEWSTYL.ALL
```

Most dumps still contain the keyboard's 32 **factory user styles**, which
hold only drum patterns. `--styles` skips drums-only styles by default; add
`--with-drums-only` to export them too. A style you ask for by number with
`--style` is always exported.

### Playing a style over chords

Give a chord progression and the style is looped over it, one chord per bar.
Drums play as stored; bass and accompaniment are moved to each chord.

```sh
python3 gemws_to_midi.py --style 1 --chords "C Am F G7" demo/NEWSTYL.ALL

# a complete arrangement: intro, verse, fill, variation and ending
python3 gemws_to_midi.py --style 1 -o styles \
    --chords "[Intro] C C C C | C Am F G7 [Fill] G7 C | [Var] Am F G | [End] C" \
    demo/NEWSTYL.ALL

# a 12-bar blues at 110 BPM
python3 gemws_to_midi.py --style 2 --bpm 110 \
    --chords "C7*4 F7*2 C7*2 G7 F7 C7 G7" demo/NEWSTYL.ALL

# two chords in a bar, repeats and slash chords
python3 gemws_to_midi.py --style 18 \
    --chords "Dm Gm,A7 Dm*2 % Bb/D" demo/NEWSTYL.ALL
```

**Chord progression syntax**

| Write | Meaning |
|---|---|
| `C Am F G7` | One chord per bar, separated by spaces (or `\|`) |
| `C,G` | Two (or more) chords splitting one bar evenly |
| `F*4` | The same bar repeated 4 times |
| `%` | Repeat the previous bar |
| `C/G` | Slash chord: the bass plays G |
| `[Intro]` `[Fill]` `[Main]` `[Var]` `[End]` | Switch section, like the arranger buttons (see below) |

Roots: `C D E F G A B`, with `#` or `b` (`F#`, `Bb`).
Chord types:

| Suffix | Chord | | Suffix | Chord |
|---|---|---|---|---|
| *(none)* | major | | `6` | major sixth |
| `m` | minor | | `m6` | minor sixth |
| `7` | dominant seventh | | `dim` | diminished |
| `m7` | minor seventh | | `dim7` | diminished seventh |
| `maj7` | major seventh | | `aug` or `+` | augmented |
| `sus4` | suspended fourth | | `7sus4` | seventh, suspended fourth |

**Sections**

Section cues work like the buttons on the keyboard. Put them before the bar
where the section should start:

| Cue | Effect |
|---|---|
| `[Intro]` | Plays the Intro/Ending pattern once, then the loop starts |
| `[Fill]` | Plays the fill once, then returns to the loop (from its first bar) |
| `[Main]` (or `[A]`) | Loops the main pattern (the default) |
| `[Var]` (or `[B]`) | Loops the variation |
| `[End]` | Plays the Intro/Ending pattern once and stops |

- `[Intro]`, `[Fill]` and `[End]` always play their whole pattern, one chord
  per bar as usual; check their length with `--list-styles`. If the chords
  run out, the last chord is held, so `... G7 [End] C` ends on C.
- A switch to `[Var]` or `[Main]` written during a fill takes effect when the
  fill ends, so `[Var] [Fill] G7 C Am` fills into the variation.
- Anything after the ending is ignored.
- If a style has no variation, fill or intro/ending, the cue is skipped with
  a note.
- The resulting MIDI file has a marker at every section change.

### All options

| Option | Description |
|---|---|
| `-o DIR`, `--outdir DIR` | Output folder (default `midi`) |
| `--split` | One MIDI file per song slot instead of joining the slots |
| `-v`, `--verbose` | Print details of every song part |
| `--list-styles` | List the user styles of each file, then exit |
| `--styles` | Convert user styles instead of songs (without `--chords`: all sections in a row) |
| `--style N[,N...]` | Convert only these styles (implies `--styles`) |
| `--with-drums-only` | Also export styles that contain only drums |
| `--chords "..."` | Play the selected styles over this chord progression, with section cues |
| `--bpm BPM` | Tempo for styles (default: the style's stored tempo) |
| `--tempo-scale F` | BPM = stored tempo value x F (default 2, see below) |
| `--drum-map "A=B,..."` | Override drum notes: keyboard note A plays General MIDI note B |
| `--raw-drums` | Keep the keyboard's drum note numbers, no drum mapping |

---

## What the MIDI files contain

Files are Standard MIDI Files, format 1, 96 ticks per quarter note.

| MIDI track | Contents |
|---|---|
| Conductor | Tempo, time signature, and markers: the name of each song part, or each style section |
| Drums | Keyboard track 0, on MIDI channel 10 |
| Bass | Keyboard track 1, channel 2 |
| Track 3 to Track 7 | Keyboard tracks 2 to 6 (chords, melody), channels 3 to 7 |
| Layer | Keyboard track 7, channel 8 |

What is carried over:

- **Notes** with their exact timing (24 steps per quarter note), length and
  velocity.
- **Tempo and time signature** (2/4, 3/4, 4/4, 5/4, 6/8, ...).
- **Instruments.** The keyboard's 128 sounds are mapped to the closest General
  MIDI program, by name, so files sound right on any GM synth. Sounds a user
  renamed are matched to the most similar factory sound in the same file.
  Each song part starts with the sounds of its own setup, and program changes
  recorded in the song are kept. The original sound names are written as
  instrument-name text events.
- **Drums.** Every dump has its own drum-kit map (which drum plays on which
  key). Notes go through the file's map to one of the keyboard's 71 drum
  sounds and then to the matching General MIDI drum.
- **Controllers.** Sustain pedal, modulation, pitch bend and volume, including
  the fade-ins and fade-outs many songs use.

---

## The demo disk

The `demo/` folder contains GEM's WS demonstration disk, so you can try the
converter straight away:

| File | Contents |
|---|---|
| `WSDEMO.ALL` | Six demo songs (DEMO 1 to 6), joined in the keyboard's chain order |
| `WSDEMO.SEQ`, `VOICES.VCE`, `GLOBALS.GLO` | The same demo as separate sequencer, sound and setup files |
| `BIRDLND.ALL` | "Birdland", 226 bars at 164 BPM |
| `B_JOEL.ALL` | "JUST", 90 bars |
| `PARKER.ALL` | A bebop piece at 220 BPM |
| `STING.ALL` | "ENGLISH", 102 bars |
| `REMARK.ALL` | 88 bars |
| `BACH.ALL`, `DEBUSSY.ALL` | Classical pieces, single track |
| `ESPANA.ALL` | A paso doble in 8 parts, each with its own sounds |
| `NEWSTYL.ALL` | User styles: Twist, Funk2, Slow2, Samba, 16Beat |

```sh
python3 gemws_to_midi.py demo/*.ALL                     # all demo songs
python3 gemws_to_midi.py --split demo/WSDEMO.ALL        # the six demos separately
python3 gemws_to_midi.py --styles -o styles demo/NEWSTYL.ALL
python3 gemws_to_midi.py --style 1 -o styles \
    --chords "[Intro] C C C C | C F G C [Fill] G7 C | [End] C" demo/NEWSTYL.ALL
```

The demo files belong to their respective owners and are included only to
demonstrate the converter (see [NOTICE](NOTICE)).

---

## Accuracy and limitations

The format was reverse-engineered from the data alone, without documentation
(see [FORMAT.md](FORMAT.md) for the evidence). Everything below was
cross-checked on about 190 dumps, but some points are inferences:

- **Tempo.** The stored tempo value is half the BPM: it gives plausible song
  lengths and style tempos (a 5/4 "Take Five" style at 166 BPM, slow ballads
  at 60 to 70). Use `--tempo-scale` if a file plays at the wrong speed.
- **Drum sounds.** The General MIDI name of each of the 71 drum sounds was
  derived from how disk authors (and GEM's own MIDI setup disk) laid them out
  on General MIDI keys, and for the rest from where they fall in the bar. A
  few rarely used sounds may be named imperfectly; `--drum-map` overrides any
  note.
- **Instruments.** Sounds are mapped to the nearest General MIDI program; the
  keyboard's own sound parameters (filters, envelopes) are not reproduced.
- **Live recordings.** Songs played in without quantization keep their human
  timing, just as the keyboard plays them back.
- **Accompaniment not recorded.** Some songs contain only a melody and
  left-hand chords, because the accompaniment was generated live by a style
  and never recorded. Those convert as recorded.
- **Styles.** Built-in (ROM) styles are not on the disks; only user styles
  can be exported. Which stored pattern belongs to which button (fill,
  intro/ending, variation) was deduced from the patterns themselves: fills
  are short drum breaks, the intro/ending pattern finishes on a final hit
  followed by silence. Chord types are applied the way arranger keyboards
  do, by moving the pattern's thirds, sixths and sevenths; a pattern with no
  sixth cannot produce a seventh, so `G7` then sounds as `G`.
- **Track 7** usually doubles another track as a layered sound; in some
  songs it carries a separate part.
- **Song chains.** Repeat counts in song chains are not expanded yet: each
  part plays once, in chain order.

---

## File format

The floppy format, how it was reverse-engineered, and the open questions are
documented in **[FORMAT.md](FORMAT.md)**: memory layout, sounds, drum kit map
(with the General MIDI equivalent of all 71 drum samples), setups,
directories, song chains, sequencer blocks, event records and style
sections.

---

## Credits and references

Reverse engineering and converter: **Gianluca Cacace**.

Useful public information that helped confirm the work:

- [GEM WS2 MIDI System Exclusive structure and checksums](https://virtwo.blogspot.com/2014/07/gem-ws2-midi-system-exclusive-structure.html):
  how a WS2 sends its memory over MIDI, and the 60,415-byte `.ALL` size.
- [bertdb/gem-ws2-floppy-to-midi-dump](https://github.com/bertdb/gem-ws2-floppy-to-midi-dump):
  converts `.ALL` files to SysEx dumps for WS1/WS2/WS3/WS400 keyboards with
  broken floppy drives.

Contributions are welcome: dumps from WS1 or WS3 keyboards, corrections to
the drum or instrument mapping, and decoding of the remaining unknown fields.

---

## License

The source code and the format description are licensed under the
[Apache License 2.0](LICENSE). You may use, modify, extend and redistribute
them, including commercially, provided that you keep the copyright notice and
the [NOTICE](NOTICE) file, which credits this project as the original source,
and mark the files you changed.

If you build on this work, please cite it as:

> Gianluca Cacace, *gem-ws-to-midi: GEM WS1/WS2/WS3 floppy to MIDI converter
> and file format description*.

The files in `demo/` are not covered by this license; see [NOTICE](NOTICE).

GEM, General Music, WS1, WS2 and WS3 are names and trademarks of their
respective owners. This project is not affiliated with or endorsed by them.
