# tbSkiaSVGInterop --- Working Notes

This file is the contract: what a session needs before touching anything here. `CLAUDE.md` is a
gitignored forwarder to it (`@WIP.md`), never committed; it also imports the gitignored
`LOCAL.md` (see [Local checkouts and git](#local-checkouts-and-git)).

## Which file to open

Notes that only one kind of work needs are in `topics/`, one file per topic. **None of them is
loaded automatically**: open the one covering what you are about to change.

| About to | Read first |
|---|---|
| call tbSkia, or decide what the recorder carries | [topics/tbSkia.md](topics/tbSkia.md) --- what is known of the package, and what a raster-only build lacks |
| write or run a build or test job | [modules/PicoLanes/AGENTS.md](modules/PicoLanes/AGENTS.md) --- the rules for a project that uses Lanes, and the order to read its `spec/` in |

**Where a note belongs: this file holds what every session must follow.** A rule or a fact that
only one kind of work needs goes in the `topics/` file that work opens first, with a row in the
table above. The reason for a rule goes with the rule. History goes nowhere: git keeps it.

## What this repository is

The bridge from drawing recorded with tbSkia to SVG, in twinBASIC. Wayne Phillips is moving the
twinBASIC IDE onto a UI framework of his own, drawn with Skia through tbSkia. The tbIDEAutomation
protocol ([tbIDEAutomation](https://github.com/Sunderland-Ober-Consulting/tbIDEAutomation)) asks that IDE for vector pictures, as SVG with text kept as
text. **This bridge is ours to write, so that Wayne does not have to** (owner, 2026-12-25).

- `spec/SPEC.md` --- what goes in (a display list recorded above Skia; optionally an `SkPicture`
  where `SkSVGCanvas` exists) and what comes out (the SVG and its font list). Draft 0, seeded from
  tbIDEAutomation's design.
- To come: the recorder class, the SVG writer, and tests.

## Decisions (owner, 2026-12-25)

- **A separate small project, in a repository of its own.**
- **Vector pictures from the IDE are SVG**, and this bridge writes them from the recorded drawing.
- **The input is a display list recorded above Skia** (tbIDEAutomation's `spec/DESIGN.md` section
  8, taken with every other recommendation there): an `.skp` is private to a Skia version, and
  playing back an `SkPicture` needs an `SkCanvas` subclass that twinBASIC cannot make.

## Decisions (owner, 2026-12-26)

- **Build and test jobs run under PicoLanes** (Drover and Warden). It is the submodule
  `modules/PicoLanes`, pinned at a release tag: now `spec-0.29.0`, release 0.29.0. A fresh clone
  needs `git submodule update --init`. Moving the submodule to another tag is the owner's to do.

## The repositories around this one

| Repository | What it has to do with this one |
|---|---|
| [tbIDEAutomation](https://github.com/Sunderland-Ober-Consulting/tbIDEAutomation) | the protocol whose `capture.vector` this serves; its `spec/SPEC.md` section 8.2 is the SVG's contract and section 8.3 the IDE's obligation, to draw a subtree into the recorder it is handed |
| [twinBASIC documentation](https://github.com/twinbasic/documentation) | the first consumer of the SVG pictures, and the tbSkia reference pages |
| [PicoLanes](https://github.com/Sunderland-Ober-Consulting/PicoLanes) | Drover and Warden, which run this repository's build and test jobs; the submodule `modules/PicoLanes`. A fault in it is reported to the owner, never edited from here |

## Local checkouts and git

- **Repositories are named by their origins.** Where they are checked out on the owner's machine
  is in `LOCAL.md`, which git ignores and `CLAUDE.md` also imports. A checkout's path never goes
  into a committed file.
- **This repository uses SHA-1 object names**, as tbLauncher, tbIDEAutomation and the
  documentation repository do, so history can be fetched from them directly. A SHA-256
  repository cannot be fetched from: carry its history across with `git fast-export` in the
  source piped into `git fast-import` here, which writes every object anew.

## Rules

- **The owner decides.** A decision marked (owner) is changed only on the owner's word.
- **Running twinBASIC.** The documentation repository's rules hold here too, and its `WIP.md` and
  `WIP.Harness.md` have the reasons: BETA 1007 is the oldest build anything runs (tbSkia itself
  needs 1064); every IDE gets `--no-save-ide-settings --no-update-recent-files`, and never
  `--reset-ide-settings`; an IDE or any twinBASIC program runs on a private desktop, never the
  user's; desktops, slots and ports come from `tbbroker`; an IDE is ended by its pid, never by
  image name. No install path is written into any file, because it contains a user name.
- **Nothing writes outside this repository and the temp folder.**
- **A user name never reaches a committed file**, a commit message included.
- **Wayne Phillips' own sources are never used**: not fetched, not looked for, not kept.
- **Skia's text**: Skia's headers are BSD-3-Clause and may be adapted with the notice kept; the
  rendered skia.org pages are not a source.
- **Commits**: concise one-line messages; no `Co-Authored-By:` or "Generated with" trailer.
- **A session works only locally; the owner manages the pushes.** A session never pushes, and
  never offers to. `gh` is read-only; anything that writes to GitHub is the owner's.
- **Prose** is plain English for an international audience: active voice, present tense, one idea
  per sentence, no imported metaphors, no vague compliments.
