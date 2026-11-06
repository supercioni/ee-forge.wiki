# Verify, Export and Install

## What Forge generates

| File | Contents | Where it goes |
|---|---|---|
| `scenario_<id>.lua` | The scenario EmptyEpsilon lists: header, `init()`, `update()` | `scripts/` |
| `<id>_map.lua` | Spawning of map groups | `scripts/` |
| `<id>_content.lua` | Factions and other content | `scripts/` |
| `<id>_templates.lua` | **Only if** the project defines ship templates or models | `scripts/shiptemplates/` + one `require` line in `shipTemplates.lua` |
| `resources/forge-models/<id>/…` | **Only if** the project imports model files | `resources/` |

A project without its own templates or models is three drop-in files and needs **no restart**. With templates or models, EmptyEpsilon must be **restarted completely**, because it loads them only at launch.

## Before every release

1. **Save**.
2. **Verify** and read the Problems panel. Fix errors; read warnings.
3. Verify again after changes, so the result is current.

## Export

**Export…** writes ready-to-copy bundles. It never touches an EmptyEpsilon folder.

- **Engine**: this project's engine, **2024**, **2026** or **both**. *Both* gives two independent bundles, each built against its own engine's catalog, in `EE-2024.12.08/` and `EE-2026.09.22PR/`.
- **Mode**: **Vanilla** (plain EmptyEpsilon) or *With EXODUS* (see [[EXODUS (optional)|EXODUS-optional]]).
- Each bundle is laid out like an install (`scripts/…`) with an `export-report.json` and an **`INSTALL.txt`** with the exact steps: which files to copy and, with templates, the extra file and the `require` line to add. Model files the destination must have are listed under *REQUIREMENTS NOT VERIFIED*.

A successful export does not test the mission inside the engine. Play it.

## Install scenario

Choose an installation in the view bar (it must be the **project's engine**) and press **Install scenario**. Forge first shows a **check**, then installs on your confirmation. The install is **all-or-nothing**:

1. **Preflight**: the engine must match; a file held open by another program, or a file with the same name that Forge did not install (or that you edited by hand), stops the install before anything is written.
2. **Backup** of every file about to be replaced (and of `shipTemplates.lua`) into Forge's own folder (`%APPDATA%\EE FORGE\state\backups\…`).
3. **Write** through a temporary file, read back and compare.
4. **Any failure restores everything.**

| Result | Meaning |
|---|---|
| **Installed N file(s)** | Everything is in place |
| **Files copied but NOT active** | Something is missing, for example the `require` line for templates |
| **NOT installed — … not installed by EE FORGE** | A file with the same name belongs to someone else. Look at it; tick **Replace the N file(s) EE FORGE did not install** in the install check to replace it after a backup |
| **HELD OPEN by another program** | Close that program and check again. A running EmptyEpsilon normally does **not** hold scenario files open |
| **NOT installed … the install is as it was** | A write failed and everything was rolled back |
| Rollback failed | Rare: the message lists the files to restore by hand from the backup |

After installing, the result says **Restart EmptyEpsilon: Yes** when templates or models changed. Installing again with nothing changed writes nothing.

## Copying by hand

Copy **all** files of the matching engine's bundle into EmptyEpsilon's `scripts/` folder, keeping the names. The scenario list reads `scenario_<id>.lua`; the other files must be beside it. For templates or models, follow `INSTALL.txt`. Do not mix 2024 and 2026 files.

## Playtest checklist

- Start a new game in each target engine.
- Can the crew understand the objective without the author explaining it?
- Do enemies appear only when intended, and can the ship reach them?
- Does every victory and defeat really end the game?
- Can the crew return early without earning rewards they did not deserve?
- With campaign saves: does a checkpoint survive a real restart of the host?
