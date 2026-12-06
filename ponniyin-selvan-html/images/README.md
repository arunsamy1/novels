# images/

Illustrations for the HTML edition.

Part 2 chapter 1 (பூங்குழலி) is the worked example. **Every future image
follows the same convention** — it is recorded below so the book stays
consistent.

This folder is never wiped by a rebuild; everything else in the output is.

---

## The convention

### Folder and naming

```
images/part_<N>/chapter_<NN>/<descriptive-name>.webp
```

- `part_2/chapter_01/` — part number plain, chapter zero-padded to two digits.
- Name the file for what it shows, in lowercase kebab-case:
  `poonguzhali-portrait.webp`, `poonguzhali-shore.webp`. Never ship a camera
  or generator filename such as `IMG-20200426-WA0025` or
  `Gemini_Generated_Image_…`.
- Keep the untouched original alongside. It is not referenced by the book and
  can be deleted at any time.

### Size — 600px wide WebP

Side figures display at **248px** (`--fig-w: 15.5rem`), so a 600px source is
about 2.4x: sharp on any screen, cheap to load. Do not ship anything larger.

```bash
python3 -c "
from PIL import Image
im = Image.open('ORIGINAL').convert('RGB'); w = 600
im.resize((w, round(im.height*w/im.width)), Image.LANCZOS).save('OUT.webp','WEBP',quality=82,method=6)"
```

WebP, width 600, quality 82, method 6. Expect **100–250 KB**; the two in part 2
are 99 KB and 244 KB. If a file lands far above that, the source is probably
dense hatching — try quality 78 before going larger.

Crop away anything that is not the artwork: book edges, the facing page, a
scanner's white border.

### Position

| | |
|---|---|
| `at` | the body paragraph the figure sits beside, counted from **0** |
| `side` | alternate `right`, `left`, `right`… down the chapter; the first is `right` |
| `full` | reserved for a plate that genuinely deserves the whole column — rare |

Pin a figure to the paragraph that describes what it shows, not to the top of
the chapter. In part 2 chapter 1 the portrait is at the paragraph where she
is introduced singing (`at: 2`) and the boat scene at the paragraph where she
rows ashore (`at: 6`).

Leave several paragraphs between figures so two never collide on the same
side.

**`at` counts only direct body paragraphs. Verse inside a blockquote does not
count**, so the number rarely matches a raw read of the markdown — part 2
chapter 1 has 31 `<p>` elements but only 28 that count. Print the real
indices before guessing; the snippet is in `NOTES.md`.

### Caption and alt

- `caption` — short Tamil, naming the moment, not the file.
- `alt` — a fuller Tamil description for screen readers. Falls back to
  `caption` if omitted, but write it.

---

## Adding one

1. Drop the file in, named and sized as above.
2. Add an entry to `manifest.json`.
3. **Rebuild** — `python3 build/build.py`. Figures are written into the
   chapter HTML, so unlike plain assets a manifest change needs a build.

The build refuses to run if `manifest.json` names a file that is not there.

```json
{
  "2-1": [
    { "src": "part_2/chapter_01/poonguzhali-portrait.webp",
      "caption": "பூங்குழலி",
      "alt": "மழையிலே, காற்றில் பறக்கும் கூந்தலுடன் நிற்கும் பூங்குழலியின் முகம்",
      "at": 2,
      "side": "right" }
  ]
}
```

Keys are `"<volume>-<chapter>"`.

---

## How it renders

| room | behaviour |
|---|---|
| < 46rem | full-width block, centred, capped at 22rem |
| ≥ 46rem | floats beside the text, text wraps around it |
| wide enough | pulled into the page margin; text keeps its full measure |

"Wide enough" is `viewport >= measure + 35rem`, which differs per reading
width, so there is a separate threshold for each (79 / 91 / 105rem) and the
`full` setting is never pulled. Clicking a figure opens the file at full size.
Scans are dimmed in dark mode. See `NOTES.md` before changing any of this.
