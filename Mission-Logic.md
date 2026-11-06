# Mission Logic

The **Mission** view is where the story happens. It has six sections: **Rules**, **Timeline**, **GM controls**, **Variables**, **Diagram** and **Campaign**, plus the **Logic simulation** panel on the right ([[Logic Simulation and Problems|Logic-Simulation-and-Problems]]).

![Rules](https://raw.githubusercontent.com/supercioni/ee-forge/main/docs/screenshots/mission-rules.png)

## Rules: When / If / Then

A rule reads: **When** this happens, **if** these extra conditions are true, **then** run these actions, in order.

- Rules are **edge-triggered**: they fire when the combined condition *becomes* true, not on every update while it stays true.
- **Run once** (on by default) makes a rule fire a single time. With it off, the condition must go false and then true again before the rule fires again.
- *Object destroyed* is false for something that has never spawned, so a rule watching a *When a rule spawns it* group does not fire at the start.

### Triggers and conditions

| Trigger / condition | True when |
|---|---|
| Always | Immediately (useful with conditions) |
| Scenario time reaches | The mission clock passes N seconds |
| Object destroyed | An object that has spawned is destroyed (not merely unloaded) |
| Group wiped out | Every member of a group that has spawned is destroyed |
| Player inside zone | The player ship is inside a Zone (EE's own `isInside`) |
| Player near object / Player near point | The player ship is within a distance of an object, a point or a marker |
| Player hull below | Player hull under a value |
| Player system below | A player ship system's health under a value |
| Object scanned | The crew has scanned an object (optionally a full scan) |
| Variable equals / Variable at least | A global variable has a value |
| Object variable equals / at least | An object's own variable has a value |
| Current sector is | The game is in a given sector |

### Actions

| Group | Actions |
|---|---|
| Messages | Global message, Ship log entry, GM message, Banner (cinematic / top-down view only), Play sound |
| World | Spawn group, Destroy, Set hull, Damage hull, Set system health, Set system heat, Set alert level |
| Orders (one per EE order) | Order: idle, roam, roam around a point, stand ground, defend a location, fly towards, fly towards (ignore hostiles), attack, dock, escort, fly formation, retreat and repair |
| Combat AI | Set combat AI |
| Variables | Set variable, Add to variable, Set object variable, Add to object variable |
| Comms | Set dialogue, Hail the player |
| Travel and saves | Change sector, Save checkpoint |
| Ending | Victory (winning faction), Pause game |

Every action is type-checked against the objects it targets: *Set system health* aimed at a group that contains a station is a build error, because stations have no systems.

**References are picked, not typed.** Every field that points at the map (object, group, zone, point) has a **⌖** button: Forge switches to the map, waits for your click and writes the answer back.

## Timeline: timed events

Timed events run their actions at a set time. They appear on a lane that is linear in seconds: drag an event to move it, double-click the lane to add one where you clicked. If the game skips time (a long frame or an unpause), every missed event still runs, in order.

With [[campaign saves|Campaign-Saves]] on, a timed event or rule can **belong to** a sector (Inspector → *Belongs to*): it then runs only while that sector is active, on that sector's own clock. Adding a *Current sector is* condition does **not** give a rule a local clock; choose the scope explicitly.

## GM controls

Buttons on EmptyEpsilon's GM console that run a list of actions when pressed. Useful for manual control of the scenario. If your mission needs a GM, say so in the players' instructions.

## Variables

A variable remembers a fact, for example `archive = 0` (not aboard) or `archive = 1` (aboard).

- **Global variables** belong to the mission; declare them with an initial value in **Variables**.
- **Object variables** belong to one object; declare them in that object's Inspector. A write aimed at a group sets every member at once. They outlive the object, so a rule can ask whether a ship *had been* alerted when it died.
- Types matter: the number `1`, the text `"1"` and `true` are different values. **Declare** creates a missing declaration from use; check the inferred type and value.

The Variables section lists, for each variable, what sets it and what reads it.

## Diagram

A picture of how the parts connect: which rules spawn which groups, what waits for what, and how variables and dialogues tie in.

![Diagram](https://raw.githubusercontent.com/supercioni/ee-forge/main/docs/screenshots/mission-diagram.png)

## Campaign

Turns campaign saves and frozen sectors on or off for this project. See [[Campaign Saves|Campaign-Saves]].

## Recipes

**Victory after a delivery**: *When: Variable equals `delivered` = 1*, run once; actions: *Ship log entry*, *Global message*, *Victory → Human Navy*.

**Defeat if something is destroyed**: *When: Object destroyed → the player ship (or the station you protect)*; actions: a failure message, *Victory → the enemy faction*. Giving victory to the other side ends the mission as a loss.

**An ambush**: a group of enemies set to *When a rule spawns it*; a rule *When: Player inside zone*, action *Spawn group*, then *Order: attack* the player.

Test every ending, not only the win, and avoid win and loss conditions that can both become true in the same update.

## Messages that players actually see

Use **Ship log entry** for instructions the crew can re-read, and **Global message** for short announcements (long text is clipped on station screens). **Banner** shows only on the cinematic and top-down views, not on crew stations.
