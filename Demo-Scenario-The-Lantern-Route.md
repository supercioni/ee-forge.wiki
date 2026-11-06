# Demo Scenario: The Lantern Route

**The Lantern Route** is a short English mission built entirely in Forge, for **EmptyEpsilon 2024.12.08** and **2026.09.22PR**. It is both a playable scenario and an editable teaching example. It needs no ship-template patch, custom asset, EXODUS, server or GM.

> ## [⬇ Download EE FORGE Community Pack 1.0 (ZIP)](https://github.com/supercioni/ee-forge/raw/main/community/EE-FORGE-Community-Pack-1.0.zip)
>
> Checksum: [`EE-FORGE-Community-Pack-1.0.zip.sha256`](https://github.com/supercioni/ee-forge/blob/main/community/EE-FORGE-Community-Pack-1.0.zip.sha256) · Browse the files: [`community/`](https://github.com/supercioni/ee-forge/tree/main/community)

## What is in the pack

| Folder or file | Use |
|---|---|
| `play/2024/`, `play/2026/` | Ready-to-copy vanilla Lua for each engine |
| `projects/2024/`, `projects/2026/` | The editable Forge projects (`project.json`) |
| `manual/` | The EE FORGE user guide: [PDF](https://github.com/supercioni/ee-forge/blob/main/community/forge-community-pack-1.0/manual/Forge-User-Guide.pdf), HTML, [Markdown](https://github.com/supercioni/ee-forge/blob/main/community/forge-community-pack-1.0/manual/Forge-User-Guide.md) |
| `START-HERE.md` | Quick start |
| `PLAYERS.md` | Crew briefing |
| `WALKTHROUGH.md` | Full solution and authoring notes (spoilers) |
| `verification/TEST-REPORT.md` | What was tested in both engines, and what was not |
| `SHA256SUMS.txt` | Checksums of the files |

## Play it in five steps

1. Find your EmptyEpsilon folder (the one with `EmptyEpsilon.exe`).
2. Copy **all three** Lua files from `play/2024/scripts/` **or** `play/2026/scripts/` into its `scripts` folder. Keep the names; do not mix versions.
3. Start EmptyEpsilon, host a game and select **The Lantern Route**. For a first deliberate playthrough set **Campaign = New** (or **Off** for no checkpoints).
4. Select the player ship **LANTERN-1** and your crew stations. Relay hails **PORT LANTERN** and selects **Read mission orders**.
5. Follow the station conversation. `PLAYERS.md` has the crew instructions.

Checkpoints are written to the **host's** `scriptstorage.json`. Choose **Resume** later to continue. See [[Campaign Saves|Campaign-Saves]] for what a resume restores.

## Open it in Forge

1. **Import…** → `projects/2024/lantern_route/project.json` or `projects/2026/lantern_route/project.json` (as a copy). Both have the id `lantern_route`; keep them in separate workspaces if you import both.
2. Open **Map** and choose **Lantern Anchorage** in the sector selector.
3. Press **Verify**.

The two sectors deliberately use overlapping coordinates: choose one sector to see it clearly; **All sectors** overlays them.

## How it is built

| Element | Where in Forge | Purpose |
|---|---|---|
| `crew` (Shared) | Map | The one player ship kept between sectors |
| `home`, `home_scenery` | Map → Lantern Anchorage | The port and scenery |
| `relay`, `echo_scenery` | Map → Echo Reach | The relay and scenery |
| `raiders` | Map → Echo Reach, spawned by a rule | Two stock enemy ships |
| `lantern_arrival`, `echo_arrival` | Map markers | Arrival points for Change sector |
| `enter_echo` | Mission → Rules | One-time spawn and defensive orders |
| `clear_raiders` | Mission → Rules | Combat objective |
| `win`, `lose_*` | Mission → Rules | Explicit endings |
| `echo_reminder` | Mission → Timeline | Reminder after 90 *active* seconds in Echo Reach |
| `port_comms`, `relay_comms` | Dialogues | Briefing, travel, download and delivery |
| Four numeric variables | Mission → Variables | Visible mission progress |
| Campaign saves on | Mission → Campaign | Frozen sectors and checkpoint/resume |

![The victory rule](https://raw.githubusercontent.com/supercioni/ee-forge/main/community/forge-community-pack-1.0/manual/images/mission-victory.png)

## Exercises

Do them on an imported copy, and test after each one.

1. **A clearer briefing**: edit the port's welcome node; Save, Verify, export, and hail the station in EE.
2. **A third raider**: add a stock enemy to the `raiders` group. *Group wiped out* covers it automatically; retest the balance.
3. **A flag-controlled destination**: add a numeric variable `access_granted = 0`, a reply that sets it to 1, and a Change sector reply that requires it.
4. **A local reminder**: leave Echo Reach before 90 seconds, spend time at home, return; compare with a global timed event.
5. **An alternate ending**: add a different final objective and winning-faction action, and make sure the delivery victory cannot fire first.

Start a **New** campaign after structural edits: an old checkpoint may be incompatible.

## Sharing

Share the ZIP intact so players get matching scripts and instructions. It contains no EmptyEpsilon executables, saved games or game assets.
