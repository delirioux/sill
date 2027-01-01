**Patched for FM-1 units with the new chipset.**

**[Quick cheat sheet](https://delirioux.github.io/sill/cheatsheet/): every control and what it does.**

**[Sill button map basic](docs/button-map-basic.png): where each button takes you, on one page.**

# Sill

<p align="center"><img src="docs/sill-logo.png" alt="Sill" width="256"></p>

[![License: GPL-3.0-only](https://img.shields.io/badge/license-GPL--3.0--only-blue.svg)](LICENSE)

**Generative 90s eurodance for the M-VAVE FM-1, pickled in 1995.** Press PLAY and Sill writes a song and plays
it: offbeat basses, piano and supersaw stabs, a hook for the chorus, a choir singing along, and a key change for
the last chorus. Ten styles on two sides, CLUB and RADIO. You steer it with four knobs, break it down, push the key
up, and play the hook yourself on the keys. Built on [Daurade](https://github.com/delirioux/daurade), [Tuna](https://github.com/delirioux/tuna) and
[Felucca](docs/FELUCCA.md).

> **Version 1.2.2.** Runs on the FM-1. Built with no warranty. [Felucca](https://github.com/hugelton/Felucca)'s or Tuna's installer, or the official V15,
> takes the FM-1 back.

<p align="center"><img src="docs/sill-play.gif" alt="PLAY: the chords, the bar as it plays, the song's form" width="240"></p>

## Install

Open **[delirioux.github.io/sill](https://delirioux.github.io/sill/)** in Chrome or Edge on a computer, connect
the FM-1 with a USB data cable and press Install (allow MIDI when the browser asks). The page checks the package in
the browser and writes it over USB-MIDI, as Felucca's installer does. Sill keeps its settings and its eight sets
in Felucca's first two song slots: back up anything you made in Felucca first.

Or **try it in the browser** first: [delirioux.github.io/sill/try](https://delirioux.github.io/sill/try/) runs
the same firmware, compiled to WebAssembly on Felucca's browser emulator (Chrome, Edge or Firefox; the computer
keyboard plays the keys). The test build from `dev` plays at
[delirioux.github.io/sill/dev/try](https://delirioux.github.io/sill/dev/try/).

Test builds: the newest from `dev` installs from [delirioux.github.io/sill/dev](https://delirioux.github.io/sill/dev/);
every run also leaves its package in the artifact `sill-firmware`. From a terminal: `python3 tools/fm1_install.py sill-X.Y.fwsc`.

## The four knobs

| | |
| --- | --- |
| **LIFT** | The low-pass on the stabs (and the hook in some styles). The knob is its ceiling; the intro and the pre-chorus open the filter up to it, the break holds it lower. |
| **PUMP** | How deep the whole mix ducks on each kick and breathes back. The drums never duck. |
| **VOX** | The choir: OFF, singing in the CHORUS, or in ALL of the song (the verse too). |
| **ENERGY** | Density and drive together: from a bare groove to sixteenth hats, pickup kicks and extra stabs. |

## Ten styles

| CLUB | | RADIO | |
| --- | --- | --- | --- |
| **EUROSTOMP** · 136 | offbeat bass, supersaw stabs and hook, OH and AH | **SKANK** · 95 | reggae offbeat chops, dub bass, a flute hook |
| **VIKING** · 138 | harmonic minor, violin stabs, octave bass, OH | **PIANOHOUSE** · 125 | offbeat piano with sevenths over a warm pad, open hats |
| **BUBBLEGUM** · 130 | major key, bouncy plucks, a pop lead, AH | **PARTY** · 140 | bouncing bass, supersaw stabs, OH and AH |
| **HEARTACHE** · 134 | piano over a happy beat, the hook sung OOH | **BALLAD** · 100 | the slow radio edit: pads, fretless, piano |
| **RAVE** · 140 | hoover stabs, rolling bass, 16th hats | **ITALO** · 120 | strings, octave bass, an arpeggio sung OOH |

A style brings its own tempo, sounds, key, chord loop, groove, drums, choir and space; your MIX, ARC and MENU
stay. A new style or song comes in on the next bar line, so a song never changes mid-bar. ALGORITHM picks another
song in the same style: a new chord loop, bass line and hook, the same each time you come back to its number.

With **ARC** on (the default) a song has a form: an INTRO that brings the parts in one by one, a VERSE without the
hook (room for the rap that is not there), a PRE-chorus of held chords, a snare roll and the filter lifting, the
CHORUS with everything and the choir, a BREAK of chords and hook alone with a roll back in, and the last CHORUS a
semitone or two higher (KEY UP). Then round again from the verse, with a new hook.

<p align="center">
<img src="docs/screens/styles.png" alt="PRESETS: the ten styles" width="200">
<img src="docs/screens/break.png" alt="BREAK: the stabs alone" width="200">
<img src="docs/screens/arc.png" alt="ARC: the song's form" width="200">
</p>

## The controls

| | |
| --- | --- |
| SELECT | tempo |
| MASTER | volume |
| PRESETS | the style (the list shows while turning; it comes in on the next bar) |
| ALGORITHM | a new song in the same style (on the next bar) |
| KNOB 1-4 | the four cards on the screen (PLAY: LIFT PUMP VOX ENERGY) |
| PLAY | start (with the intro) / stop |
| REC | BREAK: tapped, everything but the stabs drops out for three bars, a snare roll comes in the fourth, and the chorus slams back on the bar line; held, the break stays until you let go, then the roll |
| SEQ | KEY UP: the song a semitone up from the next bar; again +2, +3, then home |
| keys | the hook, live, as you press them; MENU's SNAP on: snapped to the scale. The keys only ever play music |
| OCT- / OCT+ | the keys' octave |
| HOME | PLAY; hold it: MENU (COLOR, LOOK, SNAP, GLUE) |
| FX | SOUND (the four parts' sounds), again: TONE (RESO DRIVE DETUNE CRUSH) |
| LFO | VOX (VOWELS SHIFT CHOIR GLIDE) |
| SCL | KEY (KEY SCALE CHORDS BARS) |
| ARP | GROOVE (SWING HATS BASS FILLS) |
| EDIT | DRUMS (KIT KICK CLAP CRASH) |
| GLO | MIX (the four levels), again: SPACE (REVERB DELAY TIME WIDTH) |
| ENV | ARC (ARC VERSE CHORUS KEY UP), again: HOOK (SPEED RANGE GATE REPEAT; SPEED PAD: a pad on the chords instead of a tune) |
| SAVE | SETS: eight sets on the knobs (SET, LOAD and STORE turned right, CLEAR turned right three times) |

The keys' LEDs glow on the notes of the chord playing: the ones that fit right now. MIDI out: STABS on channel 1,
BASS on 2, HOOK on 3, the drums on 10 (General MIDI notes; the choir is not sent). The settings and the sets save
themselves while stopped. [docs/MANUAL.md](docs/MANUAL.md) goes through every page.

## The sound

Four parts on Felucca's engines, sixteen sounds each, evened out so a new sound does not jump out of the mix:

| Part | Sounds |
| --- | --- |
| STABS | PIANO, ORGAN, SUPER, STRINGS, PWM (strings), PLUCK, HOOVER, ORCH, EPIANO, PAD, HOUSE (organ), DEEP (house chord), KEYS, CHOIR, VIOLINS, TRANCE |
| BASS | FM BASS, SQUARE, SUB, FAT, ACID, REESE, SLAP, SLIDE (fretless), OCTAVE, WOW, ORGAN, SYNTH, SINE, TRANCE, DX, GROWL |
| HOOK | SUPER, SAW, PLUCK, POP, PIANO, HOOVER, OOH, SYNC, FLUTE, PAD, REEDS (accordion), ANTHEM, CHOIR, WHISTLE, TRANCE, CORNET (a solo trumpet) |

Each style has four sounds a part to choose from: song 1 plays its own, every other song (ALGORITHM) picks from
those four, so the songs of one style do not all sound alike. A card turned by hand holds until the next song.
PIANO on STABS turns any style into offbeat piano chords, the 90s way. The SUPER hook is two detuned saws on every
free voice (UNISON); the PIANO is six notes of a Kawai grand (VCSL, CC0) made bright and hard for the club; the ORCH
hit is an FM patch of Sill's own; OOH and CHOIR are Felucca's VOICE engine, a formant synthesizer, singing between two vowels (the VOX page).

The drums are Sill's own: seven one-shots (two kicks, snare, clap, closed and open hat, crash) synthesized by
[`tools/si_drums.py`](tools/si_drums.py), stored at 44.1 kHz. Above them on the same kit sits the choir: a sung OH
and AH, twelve made-up voices each through formant filters ([`tools/si_choir.py`](tools/si_choir.py)), no recording
of anyone, singing the chord's third and fifth. All of it is dedicated to the public domain (CC0). The KIT card:
EURO (these, with the choir), SESSION or MACHINE (Felucca's DRUM engine, without the choir).

Colours: LASER, Sill's own (night purple, laser cyan, hot magenta), and all of Felucca's.

## Building

As Daurade and Tuna (see [BUILDING.md](BUILDING.md)), with `FELUCCA_SILL=1 ./build.sh`. GitHub Actions builds
every push to `main` and `dev`, and publishes the site from either: main's release at the root, dev's test build
under `dev/` (`web/si_make_site.py`; the repository needs Settings > Pages > Source: GitHub Actions, and `dev`
allowed in the `github-pages` environment). `sh tests/si_tests.sh` runs the host tests;
`sh tests/si_felucca.sh OUTDIR` renders a song through Felucca's engines to a WAV; `sh tests/si_audition.sh`
measures every sound's loudness; `web/emu/si_build.sh` builds the browser version (Emscripten, or clang with a WASI
sysroot). Design notes and the plan: [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).

## Credits and licence

GPL-3.0-only. Sill by delirioux and Claude; a fork of Daurade, [Flyfish](https://github.com/delirioux/flyfish) and Tuna (delirioux), forks of
Felucca by Leo Kuroshita, Hügelton Instruments; the web installer is Felucca's; the update loader's screen by Charles Vestal and Henri David, its key lights by KarolGralewski (felucca-bsp). The drum and choir samples are CC0.
See [CREDITS.md](CREDITS.md) and [LICENSING.md](LICENSING.md).
