# Sectors and Change Sector

A scenario that visits several places, such as two star systems or somewhere reached by a jump, organises its map as **Sector → Group → Object**. **Shared** holds what several sectors have in common, typically the player ship.

![A sector shown on its own](https://raw.githubusercontent.com/supercioni/ee-forge/main/community/forge-community-pack-1.0/manual/images/map-echo.png)

## Sectors as organisation

By default a sector is **only a way to organise your work**. It adds no game rule and generates no Lua.

- **Sector selector** (top of Scene): *All sectors* or one sector. A sector shows its own groups and markers plus Shared ones. Two places built on the same coordinates overlap in *All sectors*, which is why the per-sector view exists.
- **+ Sector** creates one; **Rename** and **×** are on each sector header.
- **Moving a group** (*Sector of group …* menu) keeps its id, coordinates, properties, rules, dialogues and spawn mode. Markers have the same menu in the Inspector.
- A new group or marker goes to the open sector; with *All sectors* you must choose where.
- **Deleting a sector never deletes its contents.** A non-empty sector asks where its groups and markers should go.
- *Used by*, *Go to it* and dialogue links open the right sector and select the item.

## Sectors in play: Change sector

A sector becomes a game concept when you use it:

1. **Choose the starting sector** with the flag button beside a sector in Scene (*Start the game in …*). With a starting sector, only that sector's *At mission start* groups and Shared groups appear when the game starts.
2. **Put the player ship in Shared.**
3. **Add an arrival marker** to each destination sector.
4. **Add a Change sector action** to a rule, timed event, GM control or dialogue reply: destination sector, arrival marker (it must be in that sector) and an optional arrival heading (empty keeps the ship's own).

**Current sector is …** limits a rule to the sector where it makes sense. It does not move anything.

A project that uses neither a starting sector nor Change sector generates exactly the Lua it always did.

### What a jump does, in order

1. Refuses before touching anything if the destination or marker is invalid.
2. Does nothing if the destination is already the current sector.
3. Unloads the previous sector's groups.
4. Makes the destination current.
5. Creates the destination's *At mission start* groups. *When a rule spawns it* groups keep waiting for their rules.
6. Installs dialogues.
7. Moves **the same player ship** to the arrival marker.
8. Counts the transition.

Shared groups and the player ship are never unloaded.

### Unloaded is not destroyed

An unloaded object does **not** count for *Object destroyed* or *Group wiped out*, so leaving a sector never triggers a victory or a reward. An explicit **Destroy** action still counts. Never imitate travel with *Destroy*.

### Inside the rule loop

Actions after Change sector in the same list still run, in the new sector. The remaining rules of that update are skipped and resume on the next update, in the new world. Global variables, object variables, rules that already fired, timed events and the clock are not reset.

### The crew's mines, probes and missiles

They do not follow a jump. Every two seconds a small registry notes those fired by the player ship, a Shared object or an object of the current sector, and a jump removes them silently (no explosion, no damage) before unloading. Ammunition is not refunded. Things whose owner is unknown (for example a mine placed by the GM) and visual effects are left in place.

### Returning to a sector

- **Without campaign saves**, a revisited sector is rebuilt from its initial settings: damage, kills and progress there are not kept.
- **With campaign saves**, sectors are **frozen** while you are away and come back as you left them. See [[Campaign Saves|Campaign-Saves]].

## Safety checks

- A sector that is the start sector, or that a rule uses, cannot be deleted; the editor names the rule.
- *Spawn group* for a group in an inactive sector is refused at runtime (logged), and the build warns when a rule scoped to sector X spawns a group of sector Y.
- An unknown start sector, destination or arrival marker, or a marker outside its destination, blocks the build.

## Tips

- Tell the crew in the dialogue text to close comms after a travel reply and hail the station at the destination.
- The ship's own jump drive only moves it within the current game world; it does not change the Forge sector. Use Change sector for that.
