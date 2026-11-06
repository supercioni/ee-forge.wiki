# DMX Lighting

The **DMX** view edits a lighting rig for EmptyEpsilon's hardware integration and writes **`hardware.ini`**. It is optional: normal scenarios do not need it, and the demo has no rig.

## Why it is separate from the scenario

- DMX has **no Lua API** in EmptyEpsilon; it is configured only by `hardware.ini` (beside `EmptyEpsilon.exe` on Windows).
- Every trigger it offers is **ship telemetry**: hull, shields, alert level, systems, tubes. There is no "story moment" cue.

So a rig describes *your room's lights*, not a mission. It is its own document, saved with **Save rig**, beside the projects. Saving a scenario does not save the rig, and the other way round.

## Getting started

- **Import its hardware.ini**: read the file of a registered installation. Anything the reader does not understand is reported, never silently dropped.
- **Start a blank rig**.

## What you edit

- **Devices**: the six output devices EmptyEpsilon supports (serial DMX512, network ones, `VirtualOutputDevice` and others), each with exactly the settings that device reads (port, channels, universe, IP, multicast, resend delay…). A setting a device would ignore cannot be entered.
- **Fixtures and channels**: named fixtures, channel roles, presets, and colour pickers that set a fixture's red, green and blue channels together.
- **States**: a condition on a trigger (for example `Hull < 30`) and an effect: **Hold a value**, **Glow**, **Blink**, **Follow a value** (with input and output ranges), **Flicker**, noise.
- **Events**: effects that fire on a change.

Values keep the format you wrote (`0.5`, `$af`, `[255]`), so an imported file is not rewritten on the first save.

## Preview

The preview shows live channel bars for a ship state, computed the way EmptyEpsilon computes them. Two limits are stated, not hidden:

- Some triggers cannot be read by scripts in this engine (for example current impulse/warp request, jumped, in nebula, jammed, self-destruct, tube loading/firing). They are listed as **unreadable**, not shown as zero.
- **Events are not previewed**: they fire on a change over time, and the preview is a snapshot.

EmptyEpsilon's condition parser compares `==` and `!=` against 0 whatever you wrote. Forge keeps your number, warns beside the field and previews what you meant.

A software preview is not evidence that the physical lights work. Check against your fixture's real channel layout.

## Build and install

- **Build** writes `hardware.ini` to the rig's build folder.
- **Build & install** copies it into the selected installation, **backing up** any file already there.
- EmptyEpsilon reads `hardware.ini` **at launch**: restart it after installing.
