# va-logo

The VA logo, ready to drop into web pages and single-file offline tools.

| File | What it is |
|------|------------|
| `va-logo.svg` | Sharp vector version. Scales to any size without blurring. Four solid colours, transparent background, no embedded images (about 27 KB). |
| `va-logo-transparent.png` | Raster version, 1809 × 1257 px, transparent background. |

Colours: black `#000000`, red `#F51A2B`, blue `#037DD0`, white `#FFFFFF`.

## Using it in a single-file tool

Paste the SVG markup straight into the HTML so the tool works offline:

```html
<!-- inline: copy the contents of va-logo.svg here, then size it with CSS -->
<svg viewBox="0 0 1809 1257" style="width:96px;height:auto">…</svg>
```

Or reference the file when the tool sits next to it:

```html
<img src="va-logo.svg" alt="VA logo" width="96">
```

The SVG was traced from the transparent PNG, which was cut from a low-resolution copy of the logo, so the outline is a close redraw rather than the original artwork.
