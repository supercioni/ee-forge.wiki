# Map Editor

The **Map** view is where you place everything the scenario spawns. It is top-down and uses EmptyEpsilon's axes exactly: **x grows to the right, y grows downward**. Labels are in **U** (1 U = 1,000 game units). A rotation of **0° points right (east)**, not north.

![Map editor](https://raw.githubusercontent.com/supercioni/ee-forge/main/docs/screenshots/map.png)

## Layout

- **Scene** (left): the sector selector, groups and their objects, search and type filters, **+ Add** (the palette) and **Scatter…**.
- **Canvas** (centre).
- **Inspector** (right): the selected object's properties, grouped as **Identity**, **Position & shape**, **Behavior**, **Story**, **Appearance**, **More**.

Either side column can be collapsed when you need room.

## Mouse and keyboard

| Action | How |
|---|---|
| Pan | **Right-drag**, anywhere (also over objects) |
| Zoom | Mouse wheel, centred on the cursor |
| Select | Left-click an object or a Scene row |
| Add to selection | **Shift** on the map, **Ctrl/Cmd**-click in the Scene list |
| Rubber-band select | Left-drag on empty space. An object is caught by its **centre**, so sweeping a belt takes exactly the rocks you swept |
| Move | Left-drag a selected object (snap defaults to 0.1 U) |
| Delete | **Delete** key (check the selection first) |
| Stop placing / deselect | **Esc** (during a reference pick started in another view, Esc cancels the pick and returns you there) |

## Placing objects

Open **+ Add**, choose a type, click on the map. Placement stays armed until you press Esc. Each object arrives valid: with a stock template where one is needed and an automatic callsign.

**Placeable types:** CpuShip, PlayerSpaceship, SpaceStation, Planet, Nebula, Asteroid, VisualAsteroid, Mine, BlackHole, WormHole, WarpJammer, ScanProbe, SupplyDrop, Artifact, Zone. Missiles, beams and explosions are not authored: EE creates those during combat.

### Scatter brushes

**Scatter…** offers *belt*, *cluster* and *field*, each with a seed and a count. Arm the brush and the outline follows the cursor, so you can check that the belt clears the station before committing. One click drops one scatter and disarms the brush. Asteroid scatters also take a **size band**; the default 110–130 matches EE's own fields, but it is a default, not a limit.

Scatters are computed while you author and stored as literal coordinates: the generated Lua contains no random numbers, so the game loads exactly what you saw. All members of one scatter share a callsign.

## What the canvas shows

- **Faction colours**: ships, stations and warp jammers are drawn in their faction's GM colour from your install (a project's own factions override stock names).
- **EE's own radar icons**: ships and stations wear the radar sprite EE uses for their template, rotated with their heading.
- **Planet textures and atmospheres**: the planet's actual surface texture, cloud layer and atmosphere band, all at true radius.
- **Nebulae** with EE billboards and their 5 U interference circle.
- **True extents**: planet radii, nebula radius, warp-jammer range, mine trigger radius, asteroid size, so overlaps are visible before the game finds them.
- Zones as polygons, orbits as rings around their parent.

Images come from your scanned installation. Without a scan the map draws plain shapes.

## Identity: id and callsign

- The **id** (for example `relay_station`) is how the rest of the project refers to the object. It is editable: renaming it updates every reference (orbits, rules, orders, formations, zones). Forge refuses an empty, malformed or duplicate id and says why.
- The **callsign** (for example `ECHO RELAY`) is what the crew sees. Ids and callsigns do not need to match, and callsigns may repeat.

**Used by** lists every rule, dialogue and object that refers to the selection, with links to go there.

## Groups

Objects live in **groups**. A group appears either **At mission start** or **When a rule spawns it** (with a *Spawn group* action). This is the seam between the map and the story: enemy waves stay on the map, and the mission decides when they arrive.

The selected group is where new objects land. Per group you can:

- **Hide** it (not drawn, not clickable, not in rubber-band selections or *Fit*),
- **Isolate** it (show only that group; **Exit isolation** restores what was visible),
- **Lock** it (visible and inspectable, but no change by mouse, keyboard or inspector).

These are editor view settings only. They are remembered per project, never mark the project unsaved and **never change the game**: a hidden group still spawns.

## Markers

A **marker** (**⌖ Marker** in the palette) is a named place. Point rules, orders and travel at a marker instead of typing coordinates; move the marker and everything follows.

Markers can be used by: *Player near point*, the orders *roam around a point*, *defend a location*, *fly towards* (normal and ignoring hostiles), the CpuShip *Defend location* order, WormHole **Exit** and ScanProbe **Target**.

A marker is **not** an EmptyEpsilon object: nothing spawns, players never see it, and it costs nothing at runtime. Deleting a marker that is still used is reported, and the build refuses the project rather than aim a trigger at the wrong place.

## Ships: orders and combat AI

These are two different things, as in EmptyEpsilon:

| | Decides | Set it in |
|---|---|---|
| **Order** | *What* the ship is doing | Inspector → **Order**, or one of the 12 order actions |
| **Combat AI** | *How* it fights: `default`, `evasion`, `fighter`, `missilevolley` | Inspector → **Combat AI**, the template's default, or *Set combat AI* |

A ship with no order is **Idle** and does nothing, even when attacked. The inspector offers the four orders that need no target: **Idle**, **Roaming**, **Stand ground**, **Defend location** (which defaults to the ship's own position). A newly placed CpuShip defaults to **Roaming**.

## Other details

- **Orbits**: a planet can orbit another object. The period is in **seconds per full revolution**, so a smaller number orbits faster, and the inspector shows it as a clock reading. Zero is rejected.
- **Zones** are polygons of at least three points; *Player inside zone* uses EE's own `Zone:isInside`.
- **Scan probes** default to *owned by player*, because EE faults on an unowned probe.
- **Colours** are picked from a 1,024-swatch grid and written back in each field's own scale (0–255 or 0–1).
- **Number fields** let you finish typing (`-`, `1.`, `1e`), step with arrow keys (Shift ×10), and turn red when a value is out of range instead of blocking it.
- **Dialogues** are attached to a CpuShip, SpaceStation or Artifact in the Inspector's **Story** section. See [[Dialogues]].
- **Object variables** are declared on the object in the Inspector. See [[Mission Logic|Mission-Logic]].

To organise a large map into places, see [[Sectors and Change Sector|Sectors-and-Change-Sector]].
