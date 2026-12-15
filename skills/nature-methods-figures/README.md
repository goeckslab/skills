# Nature Methods figure templates

Inkscape SVG templates and manuscript figure guidance. This is an authoring aid,
not journal certification.

## Files

- [SKILL.md](SKILL.md): figure workflow, fixed style and journal-source limitations.
- [One-column template](templates/NatureMethods_template_1col_89x120mm.svg): 89 x 120 mm.
- [Two-column template](templates/NatureMethods_template_2col_180x170mm.svg): 180 x 170 mm.

## Using the templates

1. Copy the appropriate SVG; never overwrite the original. Edit the copy as
   SVG/XML text.
2. Replace the fake example data and placeholders with your figure content.
   Calibrate any scale bar or remove it. Keep text editable and retain source data.
3. Use the template's Arial typography, printed dimensions and reference guidance.
4. Hide `layer-frames` (slot frames and notes) and `layer-ref` (reference card)
   by setting `style="display:none"` on those layer groups.
5. Export from the command line:

   ```text
   inkscape FigureN.svg --export-type=pdf --export-area-page --export-dpi=450
   ```

   Do not convert text to paths or rasterize vector plots.

## Checking figures

Inspect the exported PDF at final size for overlapping or clipped content,
unreadable text and indistinguishable colours. Check embedded fonts and page size
with Poppler's `pdffonts` and `pdfinfo`, and render with `pdftoppm` for visual
review and a deuteranopia simulation. These tools are not bundled.

Visual and technical checks do not establish scientific accuracy or correct
scale-bar calibration. Confirm current journal-specific requirements, especially
Extended Data submission formats, before submitting.
