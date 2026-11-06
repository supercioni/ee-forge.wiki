# Building from Source

Needs **Node 22+** and **pnpm** (`corepack enable`).

```bash
git clone https://github.com/supercioni/ee-forge.git
cd ee-forge
pnpm install
pnpm build        # libraries, the editor and the desktop app
pnpm test         # unit tests of every package
pnpm start        # runs the desktop app from the checkout
pnpm installer    # builds packages/forge-desktop/release/EE-FORGE-Setup-<version>-x64.exe
```

`pnpm installer` builds the Windows installer. On Windows it runs as is; on Linux/WSL it needs **wine with 32-bit support** (for example `sudo dpkg --add-architecture i386 && sudo apt install wine32:i386`). After packaging it checks the contents (no developer paths, no EmptyEpsilon files, licence notices present) and writes `SHA256SUMS.txt` and `build-info.json`.

Some tests scan a real EmptyEpsilon install (set `EE_DIR`); without one they are skipped.

## Packages

| Package | Role |
|---|---|
| `forge-contracts` | The project document and its schemas (zod) |
| `forge-core` | API catalog, install scanner, code generation, simulator, editor logic; also the CLI |
| `forge-app` | Local services: projects, installations, libraries, assets, model source |
| `web-forge` | The editor UI (React) |
| `forge-desktop` | The Electron shell and the installer |

## Command line

```bash
# Index an install: templates, models, factions, resources
pnpm --filter @forge/core ee:scan --ee-install "$EE_DIR"

# New project
pnpm --filter @forge/core forge:new "Ghost Fleet"

# Dry-run the mission logic
pnpm --filter @forge/core forge:simulate projects/<id> --until 240 --events events.json

# Build (optionally straight into an install)
pnpm --filter @forge/core forge:build projects/<id> --library <library.json> --install "$EE_DIR" --patch-shiptemplates

# Regenerate the API catalog from an install (on an engine upgrade)
pnpm --filter @forge/core ee:catalog --ee-install "$EE_DIR"
```

## Releases

Pushing a tag such as `v0.9.4` runs `.github/workflows/release.yml`, which builds the installer on a clean Windows runner and attaches it, with its SHA-256, to a GitHub Release.

## Design records

Every significant decision is written down in [`docs/adr/`](https://github.com/supercioni/ee-forge/tree/main/docs/adr); the detailed authoring reference is [`docs/authoring/ee-forge.md`](https://github.com/supercioni/ee-forge/blob/main/docs/authoring/ee-forge.md).
