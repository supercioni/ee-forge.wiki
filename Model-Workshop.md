# Model Workshop

Open **Fleet**, select a **project template**, then **Hull**. The **Model workshop** below the hull properties edits the ship's 3D appearance and attachment points. Changes are saved in the project and included in Verify, Export and Install scenario.

## Model source: where meshes are read from

The top of the workshop shows three separate things:

- **Project target**: the engine the project is built for. Original ships and name checks come from this engine.
- **Model source**: the installation the preview reads meshes and textures from. Any registered installation: EE 2024, EE 2026, or a second copy of either, shown with name, version and folder.
- **Install scenario goes to**: the installation chosen in the toolbar.

Changing the model source changes only the preview and the list of models offered. It does not change the target or the install destination, assigns nothing to any ship and does not mark the project unsaved. The choice is remembered per project on this computer, never in the project file.

Forge does not guess. With several installations of the project's engine, nothing is chosen until you choose. If the chosen installation is gone, the workshop says so and keeps it selected until you pick another.

Meshes and textures are read **live** from the installation's `resources/` folder and `packs/*.pack` archives. Nothing is extracted or copied, and a removed file is reported missing.

**Resource origin** (under the preview) lists each mesh and texture with its installation, archive or file and size, or what is wrong: *missing*, *format not supported*, *archive unreadable*. When something cannot be read, the preview stays empty and says why. There is no stand-in ship.

## Start from an installed model

1. Register and **rescan** your installation (older scans lack full model definitions).
2. If you are looking at an original ship, **Copy into project** first.
3. Under **3D model**, choose a model from the model source. If the project's engine defines it, its name is assigned to the template.
4. Press **Customise model**: Forge makes a separately named project model and assigns it to this template. The installed original is unchanged.
5. If other templates share the model, their names appear above the workshop; **Make separate copy** gives this template its own.

A model that the project's engine does **not** define (for example a 2026-only model in a 2024 project) is **previewed only**, never assigned. Customising it copies it into the project; Verify and Install then check that its files exist in the destination.

## Import your own model

**Import OBJ + textures…**: select **one OBJ and its PNG/JPG textures together**.

- Faces are triangulated, normals are supplied, indices are written the way EE's loaders expect.
- Use **one material with a shared UV atlas**. MTL files, GLB and glTF are not imported; convert to OBJ first.
- Limits: 8 MiB per OBJ, 20 MiB of resources per model, 32 resources per model; a project must fit the 30 MiB save limit.
- Textures travel **inside** `project.json`. Export writes real binary files to `resources/forge-models/<unique-id>/`, and only those are installed.

The first image becomes the main texture. **Mesh & texture resources** lets you choose main, specular, illumination (and, on 2026, normal map) textures.

## Parameters

| Parameter | Meaning |
|---|---|
| **Model scale** | Multiplies the mesh and attachment coordinates. Empty = EE default (1) |
| **Radius** | In game units, independent of scale; shown as the amber circle. Collisions and render bounds |
| **Rectangular collision box** | Full width/length; overrides the circular collider; shown in coral |
| **Render offset** | Moves the mesh before scaling. Beam and tube origins include it, engine origins do not (as in EE) |
| **Engine trails** | Origin X/Y/Z, RGB colour (0–1) and size. Legacy values above 1 are kept and flagged, never rescaled |
| **Beam / tube origins** | Ordered attachment points. Weapons themselves are configured under Weapons |
| **Normal map** | EE 2026 only. A 2024 export refuses it; clear it to stay portable |

## The viewport

EE coordinates with Z up; X red, Y green, Z blue. Drag to orbit, wheel to zoom, **Top / Front / Side / Perspective**, **Fit view**, **Wireframe**. Click a point (or its numbered button) to select it and edit its coordinates. Engine cones show origin, colour and size; they are guides, not EE's particle effect.

## Can this model load where I install it?

Verify, the install check and Install look at the **destination** installation:

- **Blocked**, naming the file, when a copied model's mesh or texture, or a stock model a template uses, does not exist there.
- **Warning** when a file with the same name has different contents in the model source and the destination (the ship will look like the destination's file).
- **Refused**: a normal map in a 2024 project.

Export has no destination, so its `INSTALL.txt` lists the needed files under **REQUIREMENTS NOT VERIFIED**.

## Use the ship in the game

1. Place a ship on the map with your project template.
2. Save and Verify.
3. **Install scenario** (or export and follow `INSTALL.txt`).
4. **Restart EmptyEpsilon completely**: models and templates load at launch.
5. For a player ship, start from a player-ship template such as Atlantis so energy and other player settings are complete.
