# சிவகாமியின் சபதம் — self-contained HTML edition

Kalki's four-part novel as a static, offline-first HTML book: 209 chapters
across four part folders. No build step, no server, no CDN, no fonts or
scripts fetched from the network. Open `index.html` in any browser, including
straight off a USB stick.

## Layout

```
index.html                      book cover, part cards, "continue reading"
assets/book.css                 all styling (light / sepia / dark)
assets/book.js                  reader runtime
assets/book-data.js             titles + file names for every chapter
search/vol-1.js … vol-4.js      full text, loaded only for full-text search
images/                         illustrations — see images/README.md
part-N-…/index.html             part cover + chapter list
part-N-…/ch-NN.html             one chapter per page
```

| # | Folder | Title | Chapters |
|---|--------|-------|----------|
| 1 | `part-1-pookambam/` | பூகம்பம் | 47 |
| 2 | `part-2-kanchi-mutrugai/` | காஞ்சி முற்றுகை | 55 |
| 3 | `part-3-pikshuvin-kadhal/` | பிக்ஷுவின் காதல் | 57 |
| 4 | `part-4-sidhaindha-kanavu/` | சிதைந்த கனவு | 50 |

## Reading

| | |
|---|---|
| `/` | search |
| `c` | contents drawer |
| `h` | book home |
| `t` | light / sepia / dark |
| `+` `-` | text size |
| `[` `]` | reading width — narrow / medium / wide / full |
| `←` `→` | previous / next chapter |

Text size, reading width and theme are laid out in the top bar as segmented
controls — every option is visible, with the live one highlighted. Below
1000px the width control is hidden, and below 860px the column always fills
the screen.

Search has two modes: chapter titles (instant) and the full text of all four
parts (loads the `search/` payloads the first time it is used, then stays in
memory). Reading position, finished chapters, theme and text size are
remembered per browser in `localStorage`; nothing leaves the machine.

## Source

Built from the Markdown in `../markdown/`, which was converted from the four
Project Madurai TSCII PDFs — see `../markdown/README.md` for how that
conversion works and for the two discrepancies in the source text.

## Rebuilding

```
python3 build/build.py --src markdown --out sivagamiyin-sabatham-html
```
