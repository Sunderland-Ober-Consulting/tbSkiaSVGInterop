# tbSkiaSVGInterop --- specification, draft 0

The bridge from drawing recorded with tbSkia to SVG. It exists so that an IDE implementing the
tbIDEAutomation protocol can answer `capture.vector` without writing an SVG writer of its own
(owner, 2026-12-25). This draft seeds the repository from the tbIDEAutomation design; the
reasons are in tbIDEAutomation's `spec/DESIGN.md`, section 8, "Vector".

**Status: draft 0, 2026-12-25.** Nothing here is built yet.

## 1. What goes in

**The primary input is a display list recorded above Skia**, not Skia's own recording:

- A serialised `SkPicture` (`.skp`) is not an input. Its format is private to the Skia version
  that wrote it, and the raster-only Skia that tbSkia links may not carry the serialiser.
- An `SkPicture` played back needs an `SkCanvas` subclass to catch the calls, which twinBASIC
  cannot make and the raster-only build does not ship.
- A display list recorded by the framework is independent of Skia's version, needs no change to
  Skia, and keeps text as text by construction.

**The recorder** is a twinBASIC class of this repository with the drawing calls of tbSkia's
`SkCanvas`: a class rather than tbSkia's UDT, since a UDT's methods cannot be swapped under a
caller. A framework draws a widget subtree into it instead of the screen's surface, with the same
calls, clips and transforms; the recorder's record is the display list.

**The display list is also a format of its own, `tbdl`**, one JSON object per record, for an
implementation that records on its own (draft; the records follow `SkCanvas`):

```
{op: "save"} | {op: "restore"} | {op: "saveLayer", bounds?, paint}
{op: "concat", matrix: number[6]} | {op: "clipRect", rect, antiAlias} | {op: "clipRRect", rrect} | {op: "clipPath", path}
{op: "drawRect", rect, paint} | {op: "drawRRect", rrect, paint} | {op: "drawOval", rect, paint}
{op: "drawPath", path: string /* SVG path data */, paint}
{op: "drawLine", from, to, paint} | {op: "drawPoints", mode, points, paint}
{op: "drawImage", image: {id, width, height, png: base64}, dst: Rect, src?: Rect, sampling, paint}
{op: "drawText", font: {family, file, size, weight, style, hinting}, glyphs: int[], positions: Point[], text: string, clusters?: int[], paint}
{op: "drawPicture", records: [...]}
paint = {color: "#rrggbbaa", style: "fill" | "stroke" | "strokeAndFill", strokeWidth, cap, join, antiAlias, blendMode, shader?: {kind: "linear" | "radial" | "sweep" | "image", ...}, maskFilter?, colorFilter?, imageFilter?}
```

A record set is the whole capture.

**An optional second input: an in-memory `SkPicture`**, where the caller's Skia carries
`SkSVGCanvas` (Skia's `svg` module, which a raster-only build lacks). The bridge plays it back
onto one and brings the result to the conventions of section 2. That path is the bridge's
option, never a requirement on the caller.

## 2. What comes out

An SVG document and, beside it, the list of fonts used. These are the requirements
tbIDEAutomation's `spec/SPEC.md` section 8.2 places on a vector capture; the two must stay in step.

- `width`, `height` and `viewBox` equal to the capture's bounds at scale 1, so that the SVG can be
  laid over a raster of the same target.
- Every text run is a `<text>` (or `<tspan>`) with `font-family`, `font-weight`, `font-style` and
  `font-size`, the glyphs' `x` positions one by one, and the text as characters; never text as
  paths. Where a glyph has no character (a ligature, an icon font), `data-glyphs` carries the
  glyph ids.
- Fills, strokes, gradients, clips, transforms, opacity and blend modes as SVG's own. An effect
  SVG has no construct for (a blur, a colour matrix on a group) is drawn as an `<image>` of its
  box and named in `unsupported`.
- Images as `<image>` with a `data:` URI of their own pixels, PNG.
- No `<script>`, no external reference, no `<foreignObject>`.
- The `fonts` list names each font file drawn with, with the glyph ids used, so that the caller
  can subset the fonts.

## 3. Open

- The exact record set: which `SkCanvas` calls of tbSkia the recorder carries, and their
  parameters (from tbSkia's `Skia.twin`).
- How a font is identified across the recorder, the record and the `fonts` list (family, file
  path, or both), and how hinting is carried, since the documentation's SVG pictures keep it.
- Whether the bridge is a library only, or also a command-line tool that turns a `tbdl` file
  into SVG, for tests.
