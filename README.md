# Piano Note Converter

<p align="center">
<a href="https://t10rin.github.io/noten-konverter/"><img src="https://img.shields.io/badge/Noten--Konverter-öffnen-blue?style=for-the-badge"></a>
</p>

A small static website that converts piano notes (like `C4 D#4 E4`) into computer keyboard letters (like `t Y u`) and back. It is made for virtual pianos and games where you play songs with your keyboard.

The whole thing is one file (`index.html`). No server, no build step, no dependencies. It runs fully in your browser, so it works on GitHub Pages out of the box.

> **Heads up: this project is vibe coded.** It was built with AI help (Claude) and has not been reviewed line by line by a professional developer. It works for the cases listed below, but expect rough edges.

## Features

- Converts in both directions: notes to keyboard letters and keyboard letters to notes
- Automatic detection of the input type (or pick the direction manually)
- Switch for spaces between every note or letter in the output (on by default)
- Chords in square brackets, for example `[C2 A4]` or `[6p]`
- Notes with or without octave numbers
- Tab lines like `5|--------------------C---C-|`
- Copy button, a button to use the output as new input, and example buttons
- Key layout reference at the bottom of the page

## How to use

1. Paste or type your text into the **Input** box.
2. The result appears live in the **Output** box. The page tells you which direction it detected.
3. Press **Copy output** and paste it where you need it.

### Supported input

| Type | Example |
| --- | --- |
| Notes with octave | `E5 D#5 E5 D#5 E5 B4 D5 C5 A4` |
| Flats | `Eb4 Bb3` |
| Notes without octave | `C C G G A A G` |
| Chords | `[C2 A4]` |
| Keyboard letters | `f D f D f a d s [6p] t u p [0a]` |
| Tab lines | `5\|--------------------C---C-\|` |
| Pause or bar line | `C C G G \| A A G` |

Details:

- **Notes without octave:** by default they are placed in octave 4. You can choose octave 2 to 6 in the dropdown, or an automatic mode that picks the octave closest to the previous note. The automatic mode can drift up or down in long songs, so the fixed octave is the safer choice.
- **Pause `|`:** a `|` becomes one extra space in the output. With spaces switched on, that means three spaces in a row (the two normal ones plus one for the bar).
- **Tabs:** the number before the `|` is the octave. Notes in the same column of stacked tab lines become a chord. Tabs are only converted to keyboard letters, not the other way around.
- **Line breaks** are kept as they are.
- **Out of range:** notes outside C2 to C7 appear as `?` in the output and the page shows a warning.

### Example

Input:

```
C C G G | A A G
```

Output with the default settings (octave 4, spaces on):

```
t t o o   p p o
```

## Key layout

The layout covers 61 keys from C2 to C7, like the common virtual piano layout.

White keys, from C2 upwards:

```
1 2 3 4 5 6 7 8 9 0 q w e r t y u i o p a s d f g h j k l z x c v b n m
```

So `1` is C2, `8` is C3, `t` is C4 (middle C), `s` is C5, `l` is C6 and `m` is C7.

Black keys are played with Shift:

```
! @   $ % ^   * (   Q W E   T Y   I O P   S D   G H J   L Z   C V B
```

For example `!` is C#2, `T` is C#4 and `B` is A#6. The full list is in the "Tastenbelegung" section on the page.

If your game uses a different layout, change the two strings `WHITE` and `BLACK` at the top of the script in `index.html`.

## Run it locally

Download `index.html` and open it in any modern browser. That is all.

## Host it on GitHub Pages

You do not need Git or any command line.

1. Create a new **public** repository on GitHub (for example `piano-note-converter`).
2. Click **Add file**, then **Upload files**, drop in `index.html` (and this `README.md`) and commit.
3. Open **Settings**, then **Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select branch `main` and folder `/ (root)`, then save.
5. After a minute or two the site is live at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## Known limitations

- Text input only. It does not read sheet music from images or PDFs.
- No MIDI or MusicXML import.
- The automatic detection guesses when the input is only letters from A to G, for example `C D E`. In that case it assumes notes. Switch the direction manually if it guesses wrong.
- Tab input only supports the note letters, sharps and flats. Rhythm is ignored.

## License

No license has been chosen.
