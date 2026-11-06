# EE FORGE Wiki

**EE FORGE** is a visual scenario editor for [EmptyEpsilon](https://github.com/daid/EmptyEpsilon). You place ships, stations, planets and zones on a map, describe what happens (timed events, rules, dialogues, GM controls, sectors to travel between), and Forge **exports plain vanilla Lua** that runs in stock EmptyEpsilon **2024.12.08** and **2026.09.22PR**.

You do not need a server, a plugin or the editor to play the result. Forge creates scenarios; EmptyEpsilon runs them.

![The map editor](https://raw.githubusercontent.com/supercioni/ee-forge/main/docs/screenshots/map.png)

## Try the demo first

> **[⬇ Download the demo scenario — EE FORGE Community Pack 1.0 (ZIP)](https://github.com/supercioni/ee-forge/raw/main/community/EE-FORGE-Community-Pack-1.0.zip)**
>
> *The Lantern Route*: a short vanilla mission for both engines, ready to copy into EmptyEpsilon, plus the editable Forge project and the user guide (PDF/HTML).
> See **[[Demo Scenario: The Lantern Route|Demo-Scenario-The-Lantern-Route]]** for how to play it and how to open it in Forge.

## What Forge can do

| Area | What you get | Page |
|---|---|---|
| Map | Place 15 object types, scatter asteroid belts, groups, markers, faction colours, EE's own radar icons and planet textures | [[Map Editor|Map-Editor]] |
| Sectors | Split the map into places and move the crew between them during play | [[Sectors and Change Sector|Sectors-and-Change-Sector]] |
| Mission | Rules (*When / If / Then*), a timeline of timed events, GM buttons, variables, a connection diagram | [[Mission Logic|Mission-Logic]] |
| Dialogues | Comms conversations as a graph of nodes and replies, with conditions and actions | [[Dialogues]] |
| Fleet | Every stock ship from your install, copy-and-edit ship templates, firing arcs, deck plans | [[Fleet and Ship Templates|Fleet-and-Ship-Templates]] |
| Models | Real 3D preview of installed hulls, customise models, import OBJ + textures | [[Model Workshop|Model-Workshop]] |
| Campaigns | Frozen sectors, checkpoints in EE's own save file, resume after closing the game | [[Campaign Saves|Campaign-Saves]] |
| Testing | A logic simulation on a virtual clock, Verify and a Problems panel | [[Logic Simulation and Problems|Logic-Simulation-and-Problems]] |
| Output | Export for one or both engines, or install straight into an EmptyEpsilon folder with backup and rollback | [[Verify, Export and Install|Verify-Export-and-Install]] |
| Hardware | DMX lighting rig editor that writes `hardware.ini` | [[DMX Lighting|DMX-Lighting]] |
| Extensions | Optional EXODUS integration, off by default | [[EXODUS (optional)|EXODUS-optional]] |

## Start here

1. **[[Installation]]**: download and install the Windows app.
2. **[[Getting Started|Getting-Started]]**: register your EmptyEpsilon folder, create a project, tour the interface.
3. **[[Demo Scenario: The Lantern Route|Demo-Scenario-The-Lantern-Route]]**: play the example, then open it in Forge and change it.
4. **[[Verify, Export and Install|Verify-Export-and-Install]]**: put your own scenario into the game.

If something does not behave as expected, see **[[Troubleshooting and FAQ|Troubleshooting-and-FAQ]]**.

## Principles worth knowing

- **The project is the source; the Lua is a build output.** Edit `project.json` through Forge and rebuild. Hand edits to generated Lua are overwritten, and Forge never reads Lua back.
- **No invented API.** Every Lua call Forge emits is checked against the catalog of the target engine's own `script_reference.html`. A call that does not exist in that engine is a build error, not a crash during play.
- **No randomness at runtime.** Scatters and clusters are computed when you author them and written as literal coordinates, so what you see is what loads.
- **Honest about limits.** The simulator, the 3D preview and campaign saves each say what they do *not* cover instead of implying it.
- **No EmptyEpsilon files are distributed.** Images, ship models and templates are read from *your* EmptyEpsilon installation.

## Requirements

- Windows 10/11 x64 for the desktop app (or build from source; see [[Building from Source|Building-from-Source]]).
- Your own copy of EmptyEpsilon **2024.12.08** or **2026.09.22PR**. Forge does not include EmptyEpsilon.

## Links

- [Repository](https://github.com/supercioni/ee-forge) · [Releases](https://github.com/supercioni/ee-forge/releases/latest) · [Changelog](https://github.com/supercioni/ee-forge/blob/main/CHANGELOG.md)
- [User guide (PDF)](https://github.com/supercioni/ee-forge/blob/main/community/forge-community-pack-1.0/manual/Forge-User-Guide.pdf) · [Authoring reference](https://github.com/supercioni/ee-forge/blob/main/docs/authoring/ee-forge.md) · [Design decisions (ADR)](https://github.com/supercioni/ee-forge/tree/main/docs/adr)
- Licence: [GPL-3.0-only](https://github.com/supercioni/ee-forge/blob/main/LICENSE)
