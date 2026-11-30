# Roadmap

## Next
- CD audio: the in-game CD controls (Adjust Audio, Alt+P/F/S) and the track
  changes per floor are not checked yet; only the first play is.
- `Setup.cmd` takes bin/cue images and copies the CUE beside the game.
- A conformance harness (REPO_RULES section 9): a `--keys` route through the
  menus to the first floor, walk, fire, as milestones with a pass count and a
  baseline, like Blake Stone's `tools/conformance.py`. Without the game it
  prints a SKIP line for netlab's `QA_SKIP`. Today netlab's QA is the
  self-test only.
- Save and load.
- A whole floor, then a whole playthrough. Bonus levels, the boss elevators.
- Network and modem modes are in the menu; untested and probably not useful.

## Then
- Run `Setup.cmd` on a clean VM (it has been run from a fresh clone on the
  workstation), and publish the installer (the `installer` workflow, run by
  hand while the repo is private).
- A real `setup.sh` for Linux and macOS (today it says there is none).
- Linux and macOS: the SDL2 host came over from Blake Stone; build and test it.
- Hi-res and widescreen 3D view: Blake Stone's renderer hooks look for Blake
  Stone's variables and switch off here. Corridor 7's raycaster needs its own.

## Toolkit
- Upstream to pcrecomp what is not Corridor 7-specific: DOS allocation
  strategies, the `int86()` stub. (The CD audio is pcrecomp's `runtime/cdda`,
  EMS its `recomp16/ems.h`.) They live in this repo's `dos.c`
  and `machine.c`, as Blake Stone's do.
- Blake Stone's `tools/lift.py` still reads the relocation table at 1Ch.

## Nintendo 3DS
- Likely a good fit: 16-bit real-mode code, a 320x200 raycaster and about 32 MB
  of data, well within an Old 3DS; the CD music would be the BIN/CUE tracks
  (about 280 MB) streamed from the SD card. Not started.

## Out of scope
- Shipping any game file or generated source.
