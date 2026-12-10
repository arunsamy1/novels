# ராமாயண நவாஹம் — self-contained HTML edition

Swami Brahmayogananda's nine-day Ramayana discourse as a static,
offline-first HTML book: 106 reading pages across nine navaham folders,
with the book's 28 colour plates. No build step, no server, no CDN, no
fonts or scripts fetched from the network. Open `index.html` in any browser,
including straight off a USB stick.

## Layout

```
index.html                      cover, front matter, navaham cards, "continue reading"
munnurai.html                   முன்னுரை + the opening plates
assets/book.css                 all styling (light / sepia / dark)
assets/book.js                  reader runtime
assets/book-data.js             titles + file names for every page
search/vol-1.js … vol-9.js      full text, loaded only for full-text search
images/                         cover, frontispiece, 28 colour plates, ornaments
navaham-N-…/index.html          navaham cover + contents + that navaham's plates
navaham-N-…/ch-NN.html          one reading page per section
```

| # | Folder | Title | Pages |
|---|--------|-------|-------|
| 1 | `navaham-1-valmikiyin-kathai/` | வால்மீகியின் கதை | 4 |
| 2 | `navaham-2-ramayanam-pirantha-kathai/` | ராமாயணம் பிறந்த கதை | 4 |
| 3 | `navaham-3-uthara-bala-kandam/` | உத்தர காண்டம் பால காண்டம் | 4 |
| 4 | `navaham-4-ayodhya-kandam-visvamitrar/` | அயோத்யா காண்டம் (விஸ்வாமித்ரர் வருகை) | 4 |
| 5 | `navaham-5-ayodhya-kandam-bagirathan/` | அயோத்யா காண்டம் (பகீரதன், விஸ்வாமித்திரர் கதை) | 14 |
| 6 | `navaham-6-aranya-kandam-1/` | ஆரண்ய காண்டம் | 22 |
| 7 | `navaham-7-aranya-kandam-2/` | ஆரண்ய காண்டம் | 13 |
| 8 | `navaham-8-kishkindha-sundara-kandam/` | கிஷ்கிந்தா காண்டம்–சுந்தர காண்டம் | 21 |
| 9 | `navaham-9-yutha-kandam/` | யுத்த காண்டம் – ராவணன் வதம் – ஸ்ரீ ராமர் பட்டாபிஷேகம் | 20 |

A navaham whose text opens before its first section heading gets a leading
page titled **தொடக்கம்**, so no sentence of the source is dropped.

## Reading

| | |
|---|---|
| `/` | search |
| `c` | contents drawer |
| `h` | book home |
| `t` | light / sepia / dark |
| `+` `-` | text size |
| `[` `]` | reading width — narrow / medium / wide / full |
| `←` `→` | previous / next page |

Text size, reading width and theme are laid out in the top bar as segmented
controls — every option is visible, with the live one highlighted. Below
1100px the width control is hidden, and below 860px the column always fills
the screen.

Search has two modes: section titles (instant) and the full text of all nine
navahams (loads the `search/` payloads the first time it is used, then stays
in memory). Reading position, finished pages, theme and text size are
remembered per browser in `localStorage`; nothing leaves the machine.

## Source

Built from `../Ramayanam_Tamil.md`, converted from the PageMaker PDF — see
`../README.md` for how the legacy Tamil glyph encoding was recovered and for
the known limitations of that conversion.

The printed contents page also lists **நிறைவுரை** and **ராமாயணம் யார் எவர்?**
These have no corresponding text in the scanned book — the last pages carry
colour plates instead — so there is nothing to build from, and the edition
ends with **ராம ராஜ்ஜியம் மலரட்டும்**.

## Rebuilding

```
python3 build/build.py --src . --out ramayana-navaham-html
```
