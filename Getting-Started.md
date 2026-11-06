# Getting Started

This page takes you from a fresh install to your first scenario running in EmptyEpsilon.

## 1. Register your EmptyEpsilon installation

Open **Installations… → Add EmptyEpsilon folder…** and choose the folder that contains `EmptyEpsilon.exe`.

- Forge identifies the engine version from the installation's own `script_reference.html`, not from the folder name. A recognised folder is marked **verified**.
- A folder Forge cannot identify can be registered only if you declare its version; it then stays marked *not verified*.
- Right after registering, Forge **scans** the installation: ship templates, models, factions, radar traces, planet textures and nebula images. Repeat with **Rescan** after you add or change content in EmptyEpsilon.

You can register several installations, for example one 2024 and one 2026, or two copies of the same version. More in [[Installations and Scanning|Installations-and-Scanning]].

## 2. Create or import a project

- **+ New** asks only for a name. A new project starts with one group and one player ship, so it builds immediately.
- **Import…** brings in an existing project folder (or its `project.json`). Forge stores a **copy** under a free id; the original is never written. Older project formats are migrated on import.

To start from a working example, import the [[demo scenario|Demo-Scenario-The-Lantern-Route]].

## 3. Tour the interface

| Part | What it is |
|---|---|
| **Header** | Project picker, **+ New**, **Import…**, **Save**, **Verify**, **Export…**, **Settings** |
| **View bar** | **Map**, **Mission**, **Fleet**, **Dialogues**, **DMX**; on the right, the EmptyEpsilon installation used for scans and installs, **Installations…** and **Install scenario** |
| **Problems** (bottom) | Everything wrong with the document, always current, plus the result of the last Verify. Click a problem to go to its source |
| **Status line** (bottom) | The result of the last operation (save, rescan, export…) |

Side columns can be resized by dragging their handle, or with the arrow keys (Shift for big steps, Home or double-click to reset). Widths are remembered per view.

### The commands, and what they really do

| Command | Result | Changes EmptyEpsilon? |
|---|---|---|
| **Save** | Stores the project document | No |
| **Verify** | Generates the scenario and checks it; reports problems | No |
| **Export…** | Writes ready-to-copy bundles for the engine(s) you choose | No |
| **Install scenario** | Previews, then copies the scenario into the selected EmptyEpsilon folder | **Yes** |
| **Save rig** (DMX view) | Stores the DMX lighting rig, a separate document | No |

Unsaved changes have a marker. Closing the window, switching project, importing or changing the projects folder with unsaved changes asks **Save / Don't save / Cancel**.

## 4. Build something small

1. On **Map**, open **+ Add**, choose a *SpaceStation* and click on the map. Press **Esc** to stop placing.
2. Select the station and look at the **Inspector**: id, callsign, faction, template.
3. Open **Mission → Rules**, add a rule *When: Player near object → the station*, with the action *Global message* "Welcome!".
4. **Save**, then **Verify**. The Problems panel should be empty.

## 5. Play it

1. Choose your installation in the view bar, press **Install scenario**, review the check and press **Install**.
2. Start EmptyEpsilon, host a game and pick your scenario from the list.

If your project defines its own ship templates or models, EmptyEpsilon must be **restarted completely** after installing, because it loads them only at launch. Forge tells you when this is needed. Details in [[Verify, Export and Install|Verify-Export-and-Install]].

## Concepts in one minute

- **Object**: one ship, station, planet, nebula, zone… on the map.
- **Group**: a set of objects that appear together, either *At mission start* or *When a rule spawns it*.
- **Sector**: a place in your scenario, such as a star system. Groups belong to a sector, or to **Shared**.
- **Marker**: a named point on the map used by rules and travel. It is never spawned in the game.
- **Rule**: *When* something becomes true *and* conditions hold, *then* run actions.
- **Timed event**: actions that run at a set time.
- **Variable**: a value the mission remembers, global or per object.
- **Dialogue**: what an object says when the crew hails it.
- **Template**: a ship class (hull, engines, weapons, interior), either stock from your install or defined in the project.
