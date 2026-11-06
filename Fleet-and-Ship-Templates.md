# Fleet and Ship Templates

The **Fleet** view edits ship classes (EmptyEpsilon's `ShipTemplate`, all of its authoring setters) and shows the stock ones from your installation.

![Fleet](https://raw.githubusercontent.com/supercioni/ee-forge/main/docs/screenshots/fleet.png)

## Original ships and project templates

- **Original ships** come from the installation you scanned: about 168 on a stock install, grouped by type and filterable by name or class, with hidden ones behind a checkbox as in EE's own picker. They are **read-only**.
- **Project templates** belong to your project and are fully editable.
- A ship on the map is an *instance* that names a template. **Used by** lists those instances.

Each template has the sections **Identity**, **Hull**, **Movement**, **Weapons** and **Interior**. **Search properties** finds a field and opens its section.

## Copy into project

Select an original and press **Copy into project**. Forge writes the **whole definition** into your project under a new name, because EmptyEpsilon offers no way to chain a copy off a stock template from a scenario file.

Two things to know:

- **Map ships keep using the original.** A banner offers to *Move these N to "…"*. Copying and reassigning are separate decisions. The offer follows your copy even if you rename it first.
- **Naming the copy exactly like the stock ship redefines it** for every scenario. EmptyEpsilon accepts this (the last definition wins) and logs *Duplicate ship template definition* at launch. The inspector tells you.

**+ Template** creates one from nothing; it starts with a stock mesh so it always loads. **⎘** makes a **variant** of a project template, written the way EE writes its own (`base:copy("Name")` plus only what differs). A variant cannot change its deck plan (EE can only add rooms); a variant that drops a beam emits the zeroed beam EE itself uses.

## Diagrams

- **Firing arcs** beside the weapon settings: forward is up, beam direction is relative to the hull. Turret coverage is the dashed wedge behind the solid one; tube directions are dashed spokes; the outer ring is the longest beam.
- **Deck plan** under Interior: drag on empty cells to add a room, click a room to give it a system, click a cell edge to toggle a door. Overlaps and gaps that are invisible in a table of numbers are obvious here.

## Resources: model and radar trace

Under **Hull**, each resource the template needs is checked against your scan and labelled:

| Label | Meaning |
|---|---|
| **Found** | Defined by the project, or by the scanned install (with the file that declared it) |
| **Not found** | Looked for in a scan that ran, and absent |
| **Not checked** | No scan to look in |
| **Other source** | Listed for a ship the selected engine does not declare |

A name that cannot be found is reported, never silently replaced.

**3D preview of original ships** (Forge 0.9.4 and later): the preview shows the game's **own mesh and textures**, read live from the *model source* installation, in the same viewer as the [[Model Workshop|Model-Workshop]]. If the model cannot be shown, the panel says why (no model set, model not in the installation, old scan without full model definitions). It never draws a generic ship that looks like the hull without being it.

For project templates, the **Model workshop** below the Hull section edits the model itself.

## A template must have a model

EmptyEpsilon quits at launch, without a log line, if a template never sets a model. Forge refuses to build such a template.

## Templates load only at launch

EmptyEpsilon refuses to create ship templates from a scenario. Project templates (and project models) are therefore written to a **fourth file**, `<project>_templates.lua`, that goes into `scripts/shiptemplates/` with one `require` line added to `shipTemplates.lua`. **Install scenario** does both and tells you to **restart EmptyEpsilon completely**.

## From a new ship to a ship in the game

1. **Fleet → Original ships**, pick a hull, **Copy into project**. Rename it and change Hull, Movement, Weapons.
2. Put it on the map: accept *Move these N to "…"*, or select a ship and choose the template in the Inspector. The Template box must not say *(not in this list)*.
3. **Save**, then **Verify**. A ship that spawns a template nobody defines is a **blocking error** (in the game it would be a ship with no hull and no engines).
4. Choose the installation of the project's engine in the view bar and press **Install scenario → Check the install → Install**. The result lists the files, the backup, the `require` line and *Restart EmptyEpsilon: Yes*.
5. Close EmptyEpsilon completely and start it again. Choose the scenario; the ship exists.

Installing again with nothing changed writes nothing and asks for no restart.

## Do not trust EE's getters here

Several `ShipTemplate` setters have no faithful readback on a spawned ship (for example `getTubeSize` reports "medium" even for mixed tubes). Check behaviour in play, not with getters.
