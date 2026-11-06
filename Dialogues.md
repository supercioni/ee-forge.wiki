# Dialogues

A **dialogue** is what an object says when the crew hails it. In the **Dialogues** view you build it as a **graph of nodes**: each node is a line of text and a set of replies, and each reply leads to another node. It is a graph rather than a tree so that a branch can come back to the main menu without copying it.

![A dialogue and its conditional replies](https://raw.githubusercontent.com/supercioni/ee-forge/main/community/forge-community-pack-1.0/manual/images/dialogue.png)

## Building one

1. Create a dialogue with a clear id and label.
2. Write the **entry node**, the first thing the object says.
3. Add replies and the nodes they lead to. Add a *Back* reply where the crew should be able to return.
4. Attach the dialogue to an object (below).
5. Verify, then hail the object in EmptyEpsilon.

**A node with no replies is the end of that branch.** There is no "hang up" reply: the crew reads the line and closes comms, as in EmptyEpsilon's own scripts.

## What a reply can do

- **Lead somewhere**: to another node.
- **Run actions**: the same actions as a rule (set a variable, spawn a group, change sector, save a checkpoint, award victory…).
- **Be conditional**: the same conditions as a rule. A reply whose condition is false is **not shown at all**; EmptyEpsilon has no greyed-out buttons. Tell the crew in the node text what they must do first, so a missing reply does not look like a bug.
- **Hand off**: to the GM (the GM takes over comms) or to **EE's station services**.

## Attaching a dialogue

| Where | Effect |
|---|---|
| Inspector → **Dialogue** on a CpuShip, SpaceStation or Artifact | The object answers with it from the moment it spawns, including groups spawned later |
| Action **Set dialogue** | Changes the dialogue during the mission; clearing it restores EmptyEpsilon's default menu |
| Action **Hail the player** | The object calls the ship instead of waiting to be called |

A dialogue that exists but is not attached to anything cannot be reached in the game.

## Stations and their service menu

Attaching a dialogue to a station **replaces EmptyEpsilon's service menu** (missile restocking, repairs, supply drops, reinforcements). To keep it, add a reply whose target is **EE's station services**. The crew can reach the stock menu from your conversation; to come back to your story, they close comms and hail again. The build warns if that hand-off is used on anything but a station.

## Checks

The build refuses a dialogue whose entry node does not exist, a reply that leads nowhere, and an object that uses a dialogue nobody defined. It warns about nodes that nothing reaches.

The [[logic simulation|Logic-Simulation-and-Problems]] does **not** model dialogues (there is nobody to choose a reply) and says so.

## After travel

If a reply uses **Change sector**, tell the crew in the text to close comms and hail the station at the destination. The old station has been unloaded.
