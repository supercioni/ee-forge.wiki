# Logic Simulation and Problems

## Logic simulation

The **Logic simulation** panel (right side of the Mission view) runs your mission logic on a **virtual clock**, with no EmptyEpsilon needed. It re-runs on every change.

- You inject the events only a live game produces, for example *object destroyed at T+150* or *player at x, y at T+90*.
- Zone containment and proximity are computed geometrically, so they need no mocking.
- The output is a timeline: which timed events and rules fired, and what each action did (groups spawned, variables set, victory…).
- It ends with a **"not simulated"** list: what it cannot model, such as AI orders and combat, said explicitly instead of implied.

Use it to catch premature victories, loss rules that never fire, and timer order. It does **not** fly ships, balance weapons, render EmptyEpsilon or pick dialogue replies. A clean simulation is not proof that the crew can reach the enemy or find the right reply; play the mission in the real engine.

A test inside Forge checks that the generated Lua fires events in the same order as the simulator, so the two do not drift apart.

The same simulator is available on the command line:

```bash
pnpm --filter @forge/core forge:simulate projects/<id> --until 240 --events my-events.json
```

```json
[
  { "at": 90,  "kind": "player_position", "x": 12000, "y": 3000 },
  { "at": 150, "kind": "destroy_object", "objectId": "corsair_a" }
]
```

## Problems

The **Problems** panel at the bottom lists what is wrong with the document. It is found offline and is always current, independent of Verify. Click a problem to go to the field or object it concerns. Examples:

| Problem | Why it matters |
|---|---|
| A ship spawns a template that does not exist | In EE 2026 it stops the map from being built; in 2024 the ship is missing |
| Marker referenced but not defined | A trigger would point at the wrong place |
| Duplicate or dangling sector | Ambiguous map organisation |
| Arrival marker outside the destination sector | The jump could not place the ship |
| A rule in sector X spawns a group of sector Y | The spawn is refused at runtime |
| Unknown faction or template name | Often a missing or wrong install scan (see [[Installations and Scanning|Installations-and-Scanning]]) |

## Verify

**Verify** generates the scenario for the project's engine and checks it against that engine's API catalog and your installation scan. Its result is shown in the Problems panel and marked **out of date** as soon as you change the project. Verify again before you export or install.

Every Lua call Forge emits must exist in the target engine's `script_reference.html`. A call that does not is a build error, for example:

```
CodegenError: SpaceStation:setSystemHealth does not exist in EE-2024.12.08
```
