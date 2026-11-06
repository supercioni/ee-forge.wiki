# Campaign Saves

Off by default, per project: **Mission → Campaign → "Save the campaign (checkpoints) and keep every sector as it was left"**. It needs a starting sector ([[Sectors and Change Sector|Sectors-and-Change-Sector]]). A project with it off generates exactly the Lua it always did.

![Campaign settings](https://raw.githubusercontent.com/supercioni/ee-forge/main/community/forge-community-pack-1.0/manual/images/campaign.png)

## What changes when it is on

**Frozen sectors.** A sector the ship is not in does not run: nothing moves, repairs or fights, and its clock stops. When the ship comes back, the sector is as it was left: destroyed enemies stay destroyed (so nothing they would have triggered runs again), damaged stations keep their damage, moved objects are where they were, groups nobody spawned stay absent.

**Time.** The **campaign clock** is global and continues across restarts. Each sector also has its **own clock** that runs only while it is active. A timed event or rule can be **scoped** to a sector (Inspector → *Belongs to*): it then runs only there, on that sector's clock, and its progress is saved with the sector.

**Checkpoints.** The running game writes the whole campaign state as one entry in EmptyEpsilon's own **`scriptstorage.json`**, in the EmptyEpsilon folder (one file per installation). Forge does not need to be open, and EXODUS is not involved. A checkpoint is written:

- when a new campaign starts,
- before and after every Change sector,
- when a **Save checkpoint** action runs (a story moment),
- when the crew presses **Save checkpoint** on the Engineering station, or the GM on the GM console.

The state includes every visited sector, Shared objects, the player ship, global and object variables, rule and timed-event progress, the last order and dialogue given by Forge actions, which groups have appeared, and the clocks.

## Starting and resuming in EmptyEpsilon

Before the scenario starts, EmptyEpsilon shows the **Campaign** setting:

| Setting | Meaning |
|---|---|
| **Resume** (default) | Continue the latest saved campaign of this project. With none saved, the first one starts and the crew is told |
| **New** | A new campaign beside the old ones. A saved campaign is **never overwritten** |
| **Off** | Play without saving |

After closing EmptyEpsilon, starting again with *Resume* continues from the last checkpoint; time played after it is lost.

### What the save message means

*"Checkpoint 3 sent to the save file. The game cannot confirm it reached the disk."* EmptyEpsilon does not tell scripts whether a disk write succeeded, so Forge never claims "saved" as a fact. The proof is the next restart.

## What comes back, and what does not

This is a checkpoint of the campaign, **not** a full save of the ship or the world. Measured on both engines:

| State | After resume / revisit |
|---|---|
| Destroyed objects of the map | Stay destroyed |
| Surviving objects | Supported properties restored |
| Variables, rule and timer progress | Restored |
| Inactive sector timers | Frozen until the sector is active |
| Player ship position and heading | Restored, **at rest** (velocity is not kept) |
| Engineer's power and coolant sliders | Restored |
| Missile stock | Restored; a missile **loaded in a tube is lost** and tubes come back empty |
| Probe stock | Restored; launched mines, probes and missiles are gone |
| Docking | The ship comes back **undocked** |
| Scans | Objects come back **unscanned** (also when revisiting a sector) |
| Alert level, shields up/down, beam frequency, selected target | Engine defaults after a restart (kept within one run, also across a jump) |
| Objects created outside the map (by a GM or another script) | Not kept |
| EXODUS state | Not part of the checkpoint |

After a restart the player ship is necessarily a **new** ship that receives the saved state.

## When Resume cannot continue

A save that cannot be resumed is **never replaced silently**. Forge first tries to recover: the current checkpoint, else the previous one (the message names what was recovered and what was lost). If nothing can be recovered, the game does not start the campaign: no campaign object, rule or timer runs and nothing is written. The only ship is a holding ship named **NO CAMPAIGN**. Select it, read the reason in its ship's log (*damaged* or *incompatible*: another format, another EE build, or a project whose structure changed), then on its Engineering station (or the GM console) choose:

- **Start a NEW campaign** (the old save stays as it is), or
- **Play without saving**,

or end the game, pick the scenario again, set *Campaign = New* and start.

## Limits of EmptyEpsilon (not of Forge)

- A script cannot read the save file or know whether a write reached the disk.
- If the **whole** `scriptstorage.json` is damaged, EE presents it as **empty**, which looks like a first start; the next write replaces the file together with every other key in it.
- The two checkpoint slots live in the same file. They protect against an interrupted write, not against a damaged file.
- Do not move a save between the 2024 and 2026 engines. Start a **New** campaign after structural changes to the project.

## Backing up saves

Beside EE FORGE, in the **Save backup tool** folder, there is `forge-save-backup.ps1`, a PowerShell utility. It is optional, not a service, and works with EmptyEpsilon **closed**.

```powershell
# Make a dated copy (never overwrites an older one; accepted only if it is valid JSON)
.\forge-save-backup.ps1 backup -Source "C:\EmptyEpsilon\scriptstorage.json" -BackupDir "D:\EE-backups"

# List copies / check a file
.\forge-save-backup.ps1 list -BackupDir "D:\EE-backups"
.\forge-save-backup.ps1 check -Source "C:\EmptyEpsilon\scriptstorage.json"

# Restore (you must type RESTORE; the replaced file is kept first)
.\forge-save-backup.ps1 restore -Backup "D:\EE-backups\scriptstorage-....json" -Destination "C:\EmptyEpsilon\scriptstorage.json"
```

Valid JSON does not guarantee a resumable campaign, a backup does not protect progress made after it, and restoring also restores other tools' keys in that file. Never include your personal save in a shared scenario ZIP.
