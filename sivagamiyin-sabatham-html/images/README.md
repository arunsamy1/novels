# images/

Illustrations for the HTML edition. This folder is never wiped by a rebuild;
everything else in the output is regenerated.

There are no illustrations yet — `manifest.json` is an empty object, so no
figures are emitted. To add one, drop the file in and describe it here.

## Convention

```
part_<n>/chapter_<nn>/<slug>.webp     part number plain, chapter zero-padded
```

`manifest.json` is keyed `"<part>-<chapter>"`:

```json
{
  "1-11": [
    { "src": "part_1/chapter_11/aayanar-studio.webp",
      "caption": "ஆயனச் சிற்பி",
      "alt": "a one-line description of the picture, for screen readers",
      "at": 2,
      "side": "right" }
  ]
}
```

| key | meaning |
|-----|---------|
| `src` | path under `images/`, forward slashes |
| `caption` | shown under the picture; may be empty |
| `alt` | describes the picture for screen readers — never leave this out |
| `at` | index of the body paragraph it floats beside, counting from 0 |
| `side` | `right` (default), `left`, or `full` for a full-column plate |

The build fails if `manifest.json` names a file that is not here, so a typo
cannot ship as a broken image. Width and height are read from the file itself
and written into the `<img>`, so the page does not reflow as pictures load.

On wide screens a `right`/`left` figure is pulled into the margin and the text
keeps its full measure; on medium screens it floats inside the column; on
phones it becomes a plain centred block.
