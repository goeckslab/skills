---
name: nature-methods-figures
description: Prepare, assemble, export and check Nature Methods manuscript figures from data using the bundled Inkscape SVG templates.
---

# Nature Methods figures from the templates

Build manuscript figures from data using copies of the bundled Inkscape SVG
templates. Follow the sizes, fonts, line weights and colour rules below.
Instructions from the journal's editor override this file.

Sources consulted on **11 December 2026**:

- [Nature Methods: AIP and formatting](https://www.nature.com/nmeth/submission-guidelines/aip-and-formatting)
- [Nature research figure guide](https://research-figure-guide.nature.com/figures/building-and-exporting-figure-panels/)

The fixed typography, palette and layout choices also include this skill's
house style. The general Nature guide uses 183 mm for double-column figures and
lists different Extended Data formats; these templates deliberately use the
stricter 180 mm width. **Recheck the journal's current instructions before each
new submission, especially Extended Data file formats.** A working PDF is not
automatically an accepted Extended Data submission.

## 0. Files

`<SKILL_DIR>` means the base directory shown when this skill loads.

| File | Purpose |
| --- | --- |
| `README.md` | Overview and manual template workflow |
| `SKILL.md` | Figure preparation instructions |
| `templates/NatureMethods_template_2col_180x170mm.svg` | Two-column figure, 180 x 170 mm; working master for Extended Data figures |
| `templates/NatureMethods_template_1col_89x120mm.svg` | One-column figure, 89 x 120 mm |

Only documentation and SVG templates are bundled. Assembly, export and checks
use Inkscape and external tools; no Python helper or automated checker is provided.

### First use in a manuscript

Copy the appropriate template to a working figure file; never edit the original.
List recurring entities (conditions, methods, groups, datasets), at most six, in
a fixed order. Take them from the authors or the manuscript's main comparison;
if you choose them yourself, say so in your report. Record their colour mapping
with the manuscript and never reorder or recolour them between figures.

Use these entity colours in order: blue `#0072B2`, orange `#E69F00`, bluish green
`#009E73`, black `#000000`, reddish purple `#CC79A7`, and sky blue `#56B4E9`.
Black replaces vermillion to avoid pairing red and green. Use different marker
shapes or line styles when needed; colour-vision checks remain mandatory.

### Files per figure

Keep the following outputs in the manuscript repository, not in this skill:

- `figures/panels/FigureN_<letter>.svg`: data-derived vector plot panels, where applicable.
- `figures/FigureN.svg`: editable assembled master, retaining reference layers.
- `figures/FigureN.pdf`: vector PDF for main-figure submission.
- `figures/FigureN_legend.md`: draft legend.

Retain source data, original images, plotting code or analysis settings, and a
record of assembly changes so the figure can be reconstructed. Plotting code is
manuscript-specific and is not supplied here.

Extended Data figures follow the same naming pattern as `ExtendedDataFigN`.
There are at most 10, one per page, using the two-column template as the working
master. They are published as supplied, without restyling. Confirm the required
submission format with the journal and retain editable masters.

## 1. Fixed specification

| Item | Value |
| --- | --- |
| Width | 89 mm (one column) or no more than 180 mm (two columns) |
| Height | No more than 170 mm; legend in the manuscript, not in the figure |
| Font | Arial throughout (Helvetica acceptable if chosen consistently); Symbol for Greek letters; Courier for sequences |
| Panel letters | 8 pt bold lowercase a, b, c..., top left; supplied in the template |
| Other text | 7 pt axis/panel titles, key entries and schematic labels; 6 pt ticks and annotations; 5 pt only for sub/superscripts |
| Lines | 0.25-1 pt: 1 pt data lines; 0.5 pt axes, ticks, error bars, scale bars and box outlines; 0.25 pt keylines |
| Images | At least 300 dpi at printed size (450 preferred), embedded, never upscaled |
| Colour | RGB, colour-blind safe, no red-green pairs, no coloured text |
| Never | Gridlines, shadows, patterns/hatching, 3D effects, decorative icons, outlined text, rasterized text or line art |
| Export | Vector PDF, embedded fonts (no Type 3), editable text |

Screenshots are the explicit raster exception: preserve their original pixels
and apply the legibility rules in step 4. Do not rasterize newly drawn labels,
plots or schematics to work around font or export problems.

## 2. Template anatomy

The page is the printed size; **1 SVG user unit = 1 mm**.

Layer IDs: `layer-images`, `layer-plots`, `layer-schem`, `layer-bars` (scale bars
and keylines), `layer-labels`, `layer-frames` (dashed frames and notes), and
`layer-ref` (off-page reference card). Keep the last two in the master, but hide
them before PDF export (step 7). Nothing hides or removes them automatically.

Do all work from the command line: edit the SVG as XML text and run Inkscape
only through its CLI. Do not rely on Inkscape GUI dialogs.

Slots are `(x, y, width, height)` in mm, with 6 mm gutters:

| Template | Slots |
| --- | --- |
| Two-column | a (0, 0, 56, 82); b (62, 0, 56, 82); c (124, 0, 56, 82); d (0, 88, 56, 82); e (62, 88, 56, 82); f (124, 88, 56, 82) |
| One-column | a (0, 0, 41.5, 57); b (47.5, 0, 41.5, 57); c (0, 63, 89, 57) |

Every plot area is 10 mm in from the left, 7 mm from the top, 1 mm from the right
and 10 mm from the bottom. Align axes to these margins.

Groups and IDs for slot `<x>`, addressable by `id` in the SVG XML:

- `labels-<x>`: `panel-letter-<x>` and `ph-<x>-title`.
- `frames-<x>`: `slot-<x>` (slot geometry) and `plotarea-<x>`.
- Slot a: `example-a-plot` and `example-a-text` contain **FAKE data** and its
  axes/labels. Always delete both in the working copy.
- Image slot (two-column d, one-column b): `image-placeholder-<x>`;
  `bars-<x>` contains the scale bar and `ph-<x>-scalebar`.
- Two-column e: `schem-e`; `schem-e-text` contains `ph-e-box1` to `ph-e-box3`
  and `ph-e-keyline`; the keyline is in `bars-e`.

Replace or remove all `[square bracket]` placeholders in exported content.
Removing example labels alone does not make the fake data real: delete both
example groups.

## 3. Procedure

### Step 1. Plan

Write the figure's claim in one sentence. Every panel must state, support or
bound it. List panels in reading order (left to right, top to bottom); letters
follow that order. Use one column if every panel stays legible at 89 mm;
otherwise use two columns. Size panels by their content; leave no large gaps.

Adjust the working copy before preparing panel content:

- To combine two-column slots b and c, make b 118 mm wide, spanning x=62-180 mm,
  and remove c's labels, frames and content. Update b's plot-area width to 107 mm.
- For an unused slot, delete its labels, frames and all associated content
  across the layers, including image placeholders, scale bars and schematics.
- If the bottom row is unused, remove its slots and reduce the document height
  to 82 mm (two-column) or 57 mm (one-column), without scaling retained artwork.
- Relabel surviving panels consecutively in reading order.

### Step 2. Check the environment

Use Inkscape with the intended fonts installed. The templates use Arial; confirm
it is available rather than silently substituted. If Helvetica is deliberately
chosen, apply it consistently to standard text across all manuscript figures.
Keep Symbol and Courier for their specified uses.

Use Poppler's `pdffonts`, `pdfinfo` and `pdftoppm` for PDF inspection and rendering.
These tools and a colour-vision simulator are external prerequisites, not bundled
files. Report missing tools or fonts and do not claim the corresponding check
passed. Do not install system packages without permission.

### Step 3. Prepare plot panels from data

Generate vector SVG panels in the authors' plotting software from real data.
Set the exported page to the intended slot's exact dimensions, with the plot
area margins in section 2. Configure fonts, line weights and colours explicitly
to match section 1; no bundled code applies them automatically.

Copy the panel SVG's content into a `<g>` in `layer-plots` of the working SVG at
its original physical size (1 user unit = 1 mm). Position it within the
assigned slot and verify axes alignment. Do not scale
the panel to fit: change its source dimensions and regenerate it instead.

Plot rules:

- Preserve page dimensions on export; avoid automatic cropping or layout changes
  that alter the fixed margins. Keep text editable, not converted to paths.
- Use the manuscript's fixed entity mapping; non-recurring series and reference
  lines use black or grey.
- Do not duplicate panel letters or titles inside plots; use the template labels.
- Axis labels use sentence-case plain-language names and parenthesized units,
  e.g. `Time (min)` or `Expression (TPM)`. Every axis has ticks.
- With roughly 20 or fewer values per group, show every value as a point, not
  only the mean.
- When panels share an axis and limits, show tick labels only on the leftmost
  or bottom panel.
- Shorten text or widen the slot if it does not fit; never go below 5 pt.
- Keys are frameless, occupy empty space (or use direct labels), and have black text.
- Data marks come only from data. Never move or edit them by hand.

### Step 4. Images and screenshots

Remove the image placeholder in the working copy. Add an `<image>` element to
`layer-images` with the file embedded as a base64 `data:` URI rather than a
linked path, and preserve its aspect ratio. Leave space for the panel
letter/title and check the actual printed size.

Calculate effective resolution in both dimensions:
`dpi = pixels / printed size in mm * 25.4`. Both must be at least 300 dpi.
Pixels required = printed size in mm / 25.4 * dpi, rounded up: 56 mm needs
662 px at 300 dpi (993 at 450); 180 mm needs 2,126 px (3,189 at 450).
Never upscale an image to meet the threshold.

Use PNG for screenshots and line-art rasters, JPEG only for photographs; convert
TIFF to PNG first. Set any scale bar's true length from the original image's
calibration and final printed size, then update its label. Changing the label
alone does not calibrate the bar. Remove the bar if not applicable.

Screenshot interface text must print at >= 5 pt. For 14 px UI text, crop to at
most 444 px of normal-resolution screen per 56 mm of panel (706 px per 89 mm,
1,428 px per 180 mm), then capture at 2x using browser zoom or a high-density
display. Check final-size legibility; redraw as a schematic if needed.
Screenshots get no scale bar: remove the associated `bars-<x>` group.

Keep original unprocessed images. Apply adjustments only to the whole image.
Full-length unprocessed gels and blots belong in source data.

### Step 5. Schematics

Replace the schematic labels with the actual steps, tools and versions.
New boxes, arrows and labels follow the existing style: 0.5 pt black outlines,
no fill or white fill, 7 pt black labels, 0.25 pt keylines, no shadows.
If unused, remove the schematic and its associated labels and keyline.

### Step 6. Text

Panel titles are optional. Replace `ph-<x>-title` with a takeaway in at most six
words or delete it. Assign Symbol to Greek characters. Use the true minus sign
(−, U+2212). Italicise gene names, species and variables according to the field's
convention. Inspect mixed-font text after export.

### Step 7. Assemble, export and check

Save the editable master as `figures/FigureN.svg`. Hide the reference layers by
setting `style="display:none"` on the `<g>` elements with `id="layer-frames"`
and `id="layer-ref"` (replace any existing `style` attribute on them). Then
export from the `figures/` directory:

```text
inkscape FigureN.svg --export-type=pdf --export-area-page --export-dpi=450
```

This writes `FigureN.pdf` at the document's page size, with fonts embedded and
text kept as text; do not add `--export-text-to-path`. Keep vector plots and
text as vectors. To keep editing after export, remove `display:none` from the
two layers again.

Check manually in the master and exported PDF:

- Standard text is 5-7 pt with the specified roles; panel letters are 8 pt bold.
- Fonts are Arial/Helvetica, Symbol or Courier as appropriate.
- Text is not coloured; no placeholders or fake example data remain visible.
- Strokes are 0.25-1 pt with the specified role assignments.
- Images are embedded and meet the effective-DPI requirement.
- Page dimensions, panel order and alignment match the intended layout.

Inspect and render the PDF with external Poppler tools, for example:

```text
pdffonts figures/FigureN.pdf
pdfinfo figures/FigureN.pdf
pdftoppm -r 300 -png figures/FigureN.pdf figures/FigureN_preview
```

Verify that fonts are embedded, no Type 3 or unexpected substituted fonts appear,
and the PDF has one page at the intended dimensions. `pdfinfo` reports dimensions
in points; convert to mm by multiplying by 25.4/72. These commands do not provide
an automatic all-clear: inspect their output.

Look at the whole rendered page and each panel. Fix overlap, clipping, unreadable
text and indistinguishable marks. Run a deuteranopia simulation on the PNG with
a documented simulator and inspect every colour pair. Record the tool used;
if unavailable, report the check as pending.

Technical checks do not establish scientific accuracy, image-processing history,
or correct scale-bar calibration. Review these against the source material.

### Step 8. Legend and report

Write `figures/FigureN_legend.md`: a one-sentence title, then one sentence per
panel in order. Give n and the unit of replication, error-bar definition (s.d.,
s.e.m., or 95% CI), and any statistical test. For panels without these, say not
applicable; ask authors for missing facts rather than inventing them.

Report the paths made, font/page inspection output, manual and visual check
results, the entity mapping if set this run, and questions for the authors.
Identify pending checks explicitly; never claim a check that was not run.

## 4. Do not

- Edit original templates, rescale placed plot panels, or move data marks by hand.
- Outline text or rasterize vector content.
- Use fonts outside Arial/Helvetica, Symbol and Courier, text outside 5-7 pt
  (8 pt panel letters), or strokes outside 0.25-1 pt.
- Use gridlines, shadows, patterns, coloured text or red-green pairs.
- Change entity colours between figures of the same manuscript.
- Invent, smooth or retouch data. The fake panel-a example must not survive.

## 5. Revisions in Inkscape

Keep edits in the working master, not the original template. Record assembly
changes with the manuscript's figure sources. Changes to data marks must be
made in the source analysis and regenerated, not drawn over in Inkscape.
After every revision, repeat the export command and checks in step 7.
