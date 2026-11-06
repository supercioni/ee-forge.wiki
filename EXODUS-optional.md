# EXODUS (optional)

EXODUS is an external system for physical bridge props, puzzles and lore. In Forge it is **off by default and never required**: every scenario exported as **vanilla** is complete and runs on plain EmptyEpsilon.

## Turning it on

**Settings → EXODUS (optional) → Choose module…** (an extension module file you have), then **Turn on**.

## EXODUS actions and steps

A project that opts in can use: *Bridge event*, *Request puzzle*, *Request critical action*, *Lore drop*, *Encrypted comms*, *Set campaign state*, *Complete chapter*.

Each such action points at a **step**, which records:

- **Essential**: whether the mission cannot continue without it.
- **Without EXODUS** (the alternative): *not decided* (a vanilla export refuses it), *none* (flavour only), *immediate* plain-EE actions, the same actions after *N seconds*, or *GM* (the GM gets a button).
- **On success**: what the mission gains once the step settles, through EXODUS or through the alternative. It runs once.

Forge never invents what a missing puzzle "should" do: you write the alternative.

## Export modes

| Mode | The files contain | Needs |
|---|---|---|
| **Vanilla** | Each EXODUS action replaced by its alternative | Nothing |
| **With EXODUS** (integrated) | The extension's code behind a gate, with the alternatives as fallback | The EXODUS extension in the host; works with or without the service at run time |

At run time the integrated export trusts only a live heartbeat from the service. If EXODUS is absent, incompatible or lost, each step falls back to its alternative, once, and nothing is paid twice.

## Compatibility

**Settings → Compatibility** and the Export dialog say what has really been run, per engine:

- Vanilla export: run in real EE 2024.12.08 and EE 2026.09.22PR.
- EXODUS with EE 2026: run with the real bridge.
- EXODUS with EE 2024: **known incompatible**. An integrated export is still produced with a warning; vanilla is never affected.

The [[logic simulation|Logic-Simulation-and-Problems]] can play both worlds: EXODUS running, not running, stale, incompatible, lost, or vanilla.
