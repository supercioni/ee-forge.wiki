# Troubleshooting and FAQ

## Installing Forge

| Symptom | What to do |
|---|---|
| SmartScreen blocks the installer | It is not code-signed. Check the SHA-256 against the one shown on the release page, then **More info → Run anyway** |
| An antivirus flags the program | A common false positive for unsigned Electron apps; check the hash |
| The window will not close | Probably the *Save / Don't save / Cancel* question about unsaved changes |
| Where are the logs? | `%APPDATA%\EE FORGE\logs\forge.log` |

## Editor

| Symptom | Check first |
|---|---|
| Map without icons or planet textures | Register your EmptyEpsilon installation; if you already did, press **Rescan** |
| A texture is missing with a 2026 install | Some textures exist only in EE 2024 (`sun.png`, `Planet-green*.png`, `ice-planet.png`) |
| Ship template list wrong or empty / "No usable install scan" | Installation selected in the view bar, and scanned. **Installations… → Rescan** after engine changes |
| Two maps overlap | *All sectors* is selected: choose one sector |
| A selected object cannot be edited | Its group is hidden or locked: show or unlock it |
| 3D preview says the model cannot be shown | Read the reason: no model set, model not in the model source, or an old scan (rescan the installation) |
| "Verification out of date" | You changed the project since the last Verify: Verify again |

## In EmptyEpsilon

| Symptom | Check first |
|---|---|
| Scenario missing from the list | Right `scripts` folder, matching engine, **all** files copied, `scenario_<id>.lua` present |
| Station shows only stock services | The dialogue is attached to the station object (Inspector → Story), not only created in Dialogues |
| A reply is missing | Its conditions are false: replies are hidden, not greyed out |
| Enemies never appear | Group set to *When a rule spawns it*, the rule is reached, the group's sector is active |
| Victory happens too early | The ending condition, the variable's initial value and **type** (`1` vs `"1"`), genuine Destroy actions |
| Hidden objects still appear | Editor visibility does not affect the game |
| Ships sit still | They have no order (Idle). Give them an order in the Inspector |
| Travel moves the ship but not the "place" | The ship's jump drive was used. Use a **Change sector** action |
| The old conversation remains after travel | Close comms and hail the destination station |
| Templates or models do not show up | They load at launch: restart EmptyEpsilon completely; check that `shipTemplates.lua` has `require("shiptemplates/<id>_templates.lua")` |
| Resume shows **NO CAMPAIGN** | Read the ship's log; choose *Start a NEW campaign* or *Play without saving*. See [[Campaign Saves|Campaign-Saves]] |
| Loaded missiles or scans lost after a restart | Documented limits of campaign saves |

## Installing a scenario

| Message | Meaning |
|---|---|
| **HELD OPEN by another program** | Close that program and check again |
| **NOT installed — … were not installed by EE FORGE** | A file with the same name belongs to someone else; inspect it, then tick **Replace the N file(s) EE FORGE did not install** if you want (a backup is made first) |
| **Files copied but NOT active** | A step is missing, typically the `require` line for templates |
| The engine does not match | The project targets the other engine: choose the matching installation |

## FAQ

**Do I need Forge open to play?** No. Forge writes plain Lua; EmptyEpsilon runs it.

**Do I need EXODUS?** No. It is optional and off. Vanilla exports never need it.

**Can I edit the generated Lua?** You can, but the next build overwrites it and Forge never reads Lua back. Edit the project instead.

**Can one project target both engines?** A project has one target engine, but **Export… → both** builds a separate bundle for 2024 and for 2026 from the same project.

**Why are there no EmptyEpsilon ship models or images in the installer?** Their licences do not allow redistribution (or are not established). Forge reads them from your installation.

**Where are my projects?** `Documents\EE FORGE\Projects`, one folder per project with a `project.json`.

**Is my project safe when I import it?** Import always makes a copy; the original is never written.
