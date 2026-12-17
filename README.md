# VetorStudioGS

**A free, private design app for laser cutters and vinyl cutters, made for students.**

Vector Studio GS runs entirely in the web browser. There is nothing to install, no account to make and no sign-in, and it works on school Chromebooks. Students draw, trace and prepare designs, then save SVG, DXF or PDF files for the laser or cutter.

---

## Which file do I open?

| File | Use it when |
|---|---|
| [`index.html`](index.html) | You want the normal web version, for example on GitHub Pages. It loads its drawing tools and fonts from public code libraries (cdnjs, jsDelivr, Google Fonts) when it opens. |
| [`vector-studio-gs.html`](vector-studio-gs.html) | You want a copy that **never connects to the internet**. Everything is built into this one file. Download it, put it on a shared drive or USB stick, and open it in Chrome or Edge. |

`kerf-studio.html` is a development copy. `src.html` is the source that the other files are built from (see [Building](#building)).

---

## Privacy

Vector Studio GS **does not collect any student information**.

- No accounts, sign-in, names, emails, tracking, ads or analytics.
- Designs and pictures **never leave the device**. Drawing, tracing and exporting all happen inside the browser.
- Work in progress, plus the assignment name and initials used for file names, is kept only in that browser's storage on that device.
- Saved files go to the student's Downloads folder, or wherever they choose.
- The single-file version (`vector-studio-gs.html`) has a built-in security rule that blocks the browser from contacting any website, so it cannot upload anything, even by accident.

---

## What it can do

**Drawing**
- Rectangles, circles, polygons, stars, straight lines, pen, curve pen and freehand pencil
- Text in a dozen fonts, converted to cuttable outlines
- Number boxes that accept sums, such as `+2` or `*3.5/4`

**Editing shapes**
- Union, difference, intersect, exclude, divide, combine and break apart
- Outset and inset, flip, rotate and align
- Node editing:
  - copy and paste points as a new shape
  - smooth, reduce-points, thicken and thin brushes
  - **Outline → cut**, which makes a red cut line around a drawing
- **Weld brush:** paint to join shapes, close gaps, or extend and draw lines; Ctrl-paint cuts instead

**Pictures**
- **Trace bitmap:**
  - smooth curves, or one line down the middle for line drawings and photos of cut patterns
  - tips for small internet pictures
  - checkerboard-background removal
- Crop, adjust levels, crop to the drawing
- Paint-bucket fill for colouring-book style art

**Making things**
- Tabs, notches and slots for parts that fit together
- Box maker
- Nest parts to save material
- Hanging holes
- Wall preview and a one-piece check for wall art
- Layers for multi-layer art:
  - stacked preview
  - alignment pins
  - saving each layer separately
  - turning a picture into layers

**Getting it to the machine**
- **Check design** looks for problems before cutting
- Colours mean actions: **red** = cut, **blue** = score, **black fill** = engrave
- Export to SVG, DXF (for cutters like Silhouette Studio Basic) and PDF (for lasers that print through a driver, like the Epilog Zing)
- Undo and redo, plus auto-save on the device

Open **Help ▾ → Keyboard shortcuts** in the app for the full list of shortcuts.

---

## For teachers

- **Browser:** works best in Chrome or Edge, including on Chromebooks. PDF export needs a recent version of either.
- **Hosting:** to host it yourself, turn on GitHub Pages for this repository, or copy `index.html` to any web server.
- **No internet:** share `vector-studio-gs.html` on a shared drive or USB stick.
- **File names:** saved files are named *Assignment-Initials* automatically. The initials are remembered on that device only, for the student's next assignment.

---

## Building

Edit only `src.html`, then rebuild the other files with Python 3:

```powershell
python build.py
```

This writes `index.html` (web version) and `kerf-studio.html`.

```powershell
python build_single.py
```

This writes `vector-studio-gs.html`, with the libraries from `vendor/` and the fonts from `fonts/` built in.

---

## Credits and licence

Designed and developed by **Greg Styles** using Claude Code.

Released under Creative Commons: share it freely, but don't charge for it.

Built with:

| Library or asset | Licence |
|---|---|
| [paper.js](http://paperjs.org/) | MIT |
| [opentype.js](https://opentype.js.org/) | MIT |
| [paperjs-offset](https://github.com/glenzli/paperjs-offset) | MIT |
| [imagetracerjs](https://github.com/jankovicsandras/imagetracerjs) | public domain |
| Fonts from Google Fonts | SIL Open Font License or Apache License 2.0 |
