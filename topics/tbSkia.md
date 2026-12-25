# tbSkia --- what is known of the package

The twinBASIC documentation repository documents the package (`docs/Reference/Contributed/tbSkiaPackage/`,
published at `/tB/Packages/Contributed/tbSkiaPackage/`), and its `WIP.tbSkiaPackage.md` keeps the
notes behind those pages. In brief, for tbSkiaPackage 0.0.2.0 (WaynePhillipsEA, published
2026-12-22), on BETA 1064:

- **A binding to a cut-down, raster-only Skia**, linked in as `Miscellaneous/tb_skia_x64.lib`
  (`Import Library ... As TBSKIA`). Its build paths say `tb-skia-raster-kit\dist-cut`; nothing in
  it names the Skia version it was cut from.
- **What a raster-only build lacks, for this bridge:** Skia's `svg` module, so no `SkSVGCanvas`;
  possibly the `SkPicture` serialiser. `SkPictureRecorder` and `SkPicture` playback are there.
  That is why the bridge's main input is a display list recorded above Skia
  ([spec/SPEC.md](../spec/SPEC.md), section 1).
- **BETA 1064 or newer, win64 only.** `Skia.twin` refuses an older build and a 32-bit one with
  `#Error`.
- **Every type is a UDT with methods** inside `Module Skia`; the encoders and SkImages are modules
  of their own files, and `SkHelper.SkPresent` copies a surface to an hDC with `StretchDIBits`.
  A UDT's methods cannot be swapped under a caller, so the recorder is a class.
- **Every failure is run-time error 5**, Source `"Skia"`.
- **Licence**: the package's settings say BSD-3-Clause, and it ships Skia's own licence.
