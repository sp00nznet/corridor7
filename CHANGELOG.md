# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added
- CD music: the disc's Red Book tracks from your BIN/CUE (`--cue`, else a
  `.cue` in the data folder or above it), through pcrecomp's `runtime/cdda`
  (pcrecomp#237). The game calls the CD driver's strategy and interrupt
  entries itself, so the runtime has a device header for them, and SETUP's
  "CD Music" switch in `CONFIG.DAT` reads as on when there is a CD image.
- `--fm-music`: the AdLib score even with a CD image.
- `C7_SOLO=opl|sb|cd` (tests): only that source in the output, to measure it.
- `--keys` names `P`, `S` and `F` (the CD hot keys are Alt+P, Alt+F, Alt+S).

### Changed
- The AdLib model takes a key moved twice in one timer interrupt, as the recomps
  that share it now do. No note was lost to it here: the two scripted runs measured (menus, a
  mission, firing) key 1,281 and 1,045 notes, and all sounded before too.
- EMS is pcrecomp's `runtime/recomp16/ems.h` (pcrecomp#238), the same driver
  with Space Quest I's fix: a page mapped into two windows is no longer read
  back stale. Checked on netlab: 27,360 EMS calls in a 75 s run, none failed.

### Checked
- Sound, measured on netlab in 75 s headless runs (menu, a new mission,
  firing): the CD score -18 to -20 dB RMS, in stereo; the AdLib score
  -21 to -29 dB; the Sound Blaster only while the weapon fires, -27 dB.

## [0.1.0] - 2026-11-20

### Added
- `Setup.cmd` (`tools/setup.ps1`): checks and offers to install the tools,
  copies the game from your CD, an .iso or a folder copy, lifts, builds, runs
  the self-test and makes a shortcut.
- `launcher/launcher.json` and an `installer` workflow (run by hand) for
  recomp-launcher; a netlab recipe, `corridor7`, whose QA is the self-test.

- `NOTICE.md` (was `NOTICE`), `CONTRIBUTING.md`, `CONTRIBUTORS.md`,
  `docs/building.md` and `docs/testing.md`.
- `setup.sh`, which says there is no Linux or macOS build yet.

### Changed
- README in the house order (Getting Started, Status, Screenshots,
  Documentation); the step-by-step build and the flags moved to
  `docs/building.md`.
- Setup names the pcrecomp branch it clones (`main`), and has been run from a
  fresh clone against a copy of the CD.

## [0.1.0] - 2026-11-08

### Added
- First playable: `CORR7CD.EXE` (CD release) lifted to C (869 functions) and
  built as a native Windows program. It boots, finds its CD, plays the
  Capstone logo, title and intro movie, and goes through the menus to the
  first floor, where you can walk, turn, fire and die, then to the high
  scores and the attract loop.
- Runtime, from the Blake Stone recomp's: a fake MSCDEX with one CD drive at
  D:, an EMS 4.0 driver (the movie player needs it), DOS allocation
  strategies (first and last fit), set handle count, the current drive, and
  Borland's `int86()` stubs.
- An interpreter for the compiled scalers the game writes at run time,
  including their transparency test and lighting call.
- `docs/lifting.md`: what Corridor 7 needed beyond Blake Stone.
