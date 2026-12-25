# tbSkiaSVGInterop
An interoperability layer between SkPicture and SVG.

Written in twinBASIC, for drawing done with tbSkia. A program draws into the bridge's recorder
instead of a Skia surface, and the bridge writes the drawing as SVG: text kept as text with its
fonts named, images embedded, clips, transforms and gradients as SVG's own. Where a Skia build
carries `SkSVGCanvas`, an `SkPicture` can be played back through it instead.

Its first user is the tbIDEAutomation protocol's vector capture of the twinBASIC IDE.

- [spec/SPEC.md](spec/SPEC.md) --- what goes in and what comes out (draft).

**Status: draft.** Nothing is built yet.
