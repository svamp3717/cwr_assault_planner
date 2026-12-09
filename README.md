# CWR Assault Planner v203

Randomized cooperative mission for **ArmA: Cold War Assault / Operation Flashpoint (CWA/OFP)**, supporting **Vanilla CWA**, **WW4 + WW4 Extended**, and **WarGames League (WGL) 5.12**. Configure and play randomized operations with one to five objectives, selectable opposition, friendly support and multiple insertion and extraction options.

Originally developed for Everon, the mission can now be exported to custom terrains using the standalone Windows **World Config Generator**. Select your preferred asset preset when creating a complete mission folder. Vanilla CWA is the default for new exports and does not require WW4; `editorupdate102` and terrain-specific addons may still be required. The included Everon source template defaults to WW4.

See [Supported asset presets and requirements](#supported-asset-presets-and-requirements) for mod installation requirements and profile-specific gameplay differences.

[![Build World Config Generator EXE](https://github.com/svamp3717/cwr_assault_planner/actions/workflows/build-world-config-exe.yml/badge.svg?branch=main)](https://github.com/svamp3717/cwr_assault_planner/actions/workflows/build-world-config-exe.yml)

**[Downloads / Releases](https://github.com/svamp3717/cwr_assault_planner/releases)** · **[Latest build artifacts](https://github.com/svamp3717/cwr_assault_planner/actions/workflows/build-world-config-exe.yml)** · **[Terrain porting guide](WORLD_PORTING.md)**

## Getting started

### Option 1: Generate a mission with the Windows application

Download `generate_world_config_gui.exe` from [Releases](https://github.com/svamp3717/cwr_assault_planner/releases), when a release is available. Alternatively, open the latest successful [Windows build](https://github.com/svamp3717/cwr_assault_planner/actions/workflows/build-world-config-exe.yml) and download the `world-config-generator-windows-x64` artifact (GitHub sign-in may be required); extract the artifact ZIP before running the EXE.

The standalone 64-bit Windows application bundles Python, Tkinter, the generator's supporting modules, and the complete mission template. No separate Python installation or repository download is required. The executable is unsigned, so Windows may display a SmartScreen warning.

1. Launch the application and browse to a terrain folder containing its unpacked `config.cpp`.
2. Review the imported locations, exact world class name, base position and usable map bounds. To choose the base from the location list, see [Select a world location as the base](#select-a-world-location-as-the-base). Edit locations in the **Map editor** tab if needed.
3. Enable **Create a complete new mission folder (copy all mission files)**.
4. Keep the bundled mission template selected or browse to another compatible template. Under **Output**, use the destination folder picker to select your CWA/OFP **`MPMissions` folder** for multiplayer use. Select the parent `MPMissions` directory itself, not an existing mission subfolder.
5. Select an asset pack, set the mission name and review the placement settings. Normally leave **Use editor site_* markers** unchecked.
6. Click **Create mission folder**. The output is named `<mission name>.<world class>/`.
7. The generated mission folder is now inside `MPMissions`. Launch CWA/OFP with the selected mods, open the multiplayer mission editor on the target terrain and verify the mission before hosting or exporting it as a PBO.

For example, if the selected destination is `MPMissions` and the mission name is `cwr_assault_planner_v203` on Malden, the generator creates `MPMissions/cwr_assault_planner_v203.Abel/`. The exact `MPMissions` directory depends on your CWA/OFP installation and user profile. For single-player editor use only, you can select the user `missions` directory instead.

The generator creates mission folders, not packed PBO files. It does not install terrain addons or game mods.

### Option 2: Run the original Everon mission

1. Download the repository source ZIP (Code → Download ZIP) or clone the repository.
2. Copy the included [`cwr_assault_planner_v203.eden`](cwr_assault_planner_v203.eden/) folder into your CWA/OFP `MPMissions` directory for multiplayer use. For single-player editor use, the user `missions` directory can be used instead.
3. Start CWA/OFP with the WW4 Extended requirements listed below.
4. Load the mission on Everon and configure the operation in the in-game planner.

The source mission folder is already unpacked and defaults to the WW4 profile. To use Vanilla CWA or WGL, generate a new mission folder with the appropriate preset rather than editing only the runtime profile name.

### Option 3: Run the generator from source

With Python 3.11 and Tkinter installed, run from the repository root:

```bash
python tools/generate_world_config_gui.py
```

The Python tools use the standard library. The command-line generator is also available for config-only exports:

```bash
python tools/generate_world_config.py /path/to/config.cpp -o worldConfig.sqs
```

See [WORLD_PORTING.md](WORLD_PORTING.md) for detailed GUI, CLI and manual workflows.

## Supported asset presets and requirements

| Preset | Game requirements | Medical and respawn behavior |
| --- | --- | --- |
| **Vanilla CWA** (default for new GUI exports) | Stock CWA assets; additional editor/terrain dependencies may remain | FRevive enabled by default, optional; instant respawn |
| **WW4 + WW4 Extended** (source template default) | `WW4_EXT`, `WW4_EXT_VEH`, `WW4EXT_CW` | FRevive enabled by default, optional; instant respawn |
| **WGL 5.12** | Full WarGames League 5.1 installation and 5.12 update | WGL medical system, FRevive disabled; GROUP respawn |

Example WW4 mod string:

```text
WW4_EXT;WW4_EXT_VEH;WW4EXT_CW
```

**Additional dependencies:** `editorupdate102` is used by the static artillery objective. The Vanilla CWA preset removes the WW4 dependency, but is not a guarantee of an entirely addon-free mission. Custom terrains may require their own addons. Multiplayer clients and the server must have the selected mods and terrain installed.

WGL exports use GROUP respawn (`respawn=4`): dead AI squad members are not replaced, and human players can take over surviving AI group members where available. Extraction requires only surviving original squad members to board. WGL compatibility is based on historical class catalogs and requires in-game validation.

The selected profile controls units, factions, vehicles, weapons, magazines, arsenal/model catalogs, editor slots and displayed asset names. The gameplay scripts are shared between the presets. Asset selection is applied only during full mission exports.

## Mission features

- **Randomized operations:** generate locations, objectives, opposition, support and insertion after mission start.
- **Co-op / multiplayer:** configurable WEST squad strength and synchronized mission setup.
- **One to five objectives:** choose randomly from all ten types or enable a custom subset.
- **Multiple insertion methods:** foot, truck, APC, direct paradrop or helicopter insertion.
- **Configurable opposition:** EAST, Resistance or random opposition, with faction options determined by the selected asset pack.
- **Enemy settings:** infantry and vehicle strength, AI skill, fortified defenses, patrol density, aircraft and reinforcement strength.
- **Dynamic enemy activity:** objective and building defenders, streamed route patrols, ground and airborne reinforcements, attack aircraft and scripted mortar/artillery effects.
- **Friendly support:** up to four additional allied WEST squads, optional armored support and radio-called air support.
- **Radio Charlie logistics:** one operation-level delivery request for a Jeep, HMMWV, ammunition/arsenal box or 5-ton transport truck, with profile-specific vehicles and names.
- **Radio Bravo extraction:** transport helicopter pickup at the squad leader's selected location.
- **Civilian simulation:** ambient civilians, streamed traffic and persistent parked vehicles, including nearby civilian vehicle availability for escort objectives.
- **Escort and recovery:** civilian rescue, pilot recovery and vehicle theft use portable settlement selection with fallback objectives if no valid destination can be found.
- **Arsenal:** optional profile-specific weapon, magazine and player-model selection for the player and squad AI.
- **FRevive:** optional revival and spectator system in Vanilla and WW4; automatic corpse shore recovery is off by default.
- **Mission settings:** configurable arsenal, revival (where supported), music, start time, weather and debug diagnostics.

### Objective types

| | |
| --- | --- |
| Clear Area | Destroy Strategic Target |
| Collect Intel | Destroy Ammo Box |
| Destroy Communications | Neutralize Mortar Position |
| Destroy Fuel Depot | Save Civilians |
| Steal a Vehicle | Recover Downed Pilot |

## World Config Generator

The generator imports named locations from a terrain's `config.cpp` and creates a CWA-compatible `worldConfig.sqs`. It can also package a complete mission for that world.

Features include:

- Automatic import of `class Names` location names and coordinates.
- Editable world class name, setup/base position and playable map bounds.
- Interactive coordinate map for adding, moving, renaming and deleting locations, with zoom and pan.
- Automatic scaling of placement distances and map-edge margins for smaller terrains, with manual overrides.
- Complete mission export with editor units, markers and triggers re-centered relative to the selected base.
- Optional playable-unit elevation override.
- Selection of Vanilla CWA, WW4 + WW4 Extended or WGL 5.12 asset profiles.
- Protection against overwriting existing mission folders.
- Config-only generation for existing compatible mission templates.

### Select a world location as the base

The base is the mission's initial setup area, not the dynamically selected insertion or extraction point. You can set it directly from the locations imported from the terrain's `config.cpp`:

1. Load the terrain folder containing `config.cpp` in the World Config Generator.
2. Open the **Locations** tab.
3. Click a location in the table to select it, preferably one with plenty of open, flat ground nearby.
4. Click **Use selected location as base** in the world settings above the table.
5. Check that **Base X** and **Base Y** have updated to the selected location's coordinates. The status message confirms the selected location.

For example, selecting an airport and clicking **Use selected location as base** copies that airport's imported X/Y coordinates into the base fields. You can adjust the coordinates manually if the named location is unsuitable for the setup area.

When exporting a complete mission folder, the generator relocates the editor-placed units, markers and triggers relative to the selected base, preserving their horizontal offsets. The base selection does not remove the location from the imported location pool. Choose a flat inland area with enough room for the staging layout (approximately 640 × 850 m on ordinary maps), and verify the resulting placement in the CWA mission editor.

The map editor displays coordinates rather than terrain imagery. It cannot determine water, terrain height, roads or obstacles from the named locations alone. Keep at least six locations and choose a flat, inland base with adequate space. Always check generated missions in the CWA editor and test them in-game, especially on custom terrain and in hosted/dedicated multiplayer.

For implementation details, compatibility notes and troubleshooting, see [WORLD_PORTING.md](WORLD_PORTING.md).

## Repository layout

| Path | Purpose |
| --- | --- |
| `cwr_assault_planner_v203.eden/` | Complete Everon mission and export template |
| `cwr_assault_planner_v203.eden/worldConfig.sqs` | World locations, base, bounds and placement settings |
| `cwr_assault_planner_v203.eden/worldPlacementFunctions.sqf` | Shared world placement helpers |
| `cwr_assault_planner_v203.eden/assets/` | Vanilla, WW4 and WGL profiles and profile selection |
| `tools/generate_world_config_gui.py` | Tkinter desktop generator |
| `tools/generate_world_config.py` | Config parser and command-line generator |
| `tools/world_map.py` | Interactive location map |
| `tools/mission_package.py` | Full mission folder packaging and relocation |
| `tools/asset_packs.py` | Asset preset selection and editor metadata |
| `tests/` | Python regression tests |
| `WORLD_PORTING.md` | Detailed porting and compatibility guide |

## Building and releasing the Windows EXE

Two separate workflows are available under [Actions](https://github.com/svamp3717/cwr_assault_planner/actions).

| Workflow | Trigger | Output |
| --- | --- | --- |
| [Build World Config Generator EXE](https://github.com/svamp3717/cwr_assault_planner/actions/workflows/build-world-config-exe.yml) | Relevant changes pushed to `main`, or manual dispatch | Windows x64 EXE as an Actions artifact (30-day retention) |
| [Build and Release World Config Generator EXE](https://github.com/svamp3717/cwr_assault_planner/actions/workflows/release-world-config-exe.yml) | Manual dispatch on `main` with a new version tag | GitHub Release containing the standalone EXE and generated release notes |

Both workflows use the same build process: run the full Python test suite on Linux with a virtual display, then package the GUI and mission template on Windows using PyInstaller. A failed test or build prevents publication.

### Publish a new version (maintainers)

1. Open the **Build and Release World Config Generator EXE** workflow.
2. Click **Run workflow**, select `main`, and enter a new version tag (for example, `v2.0.4`).
3. Start the workflow. When tests and packaging succeed, it creates the tag at the built commit and publishes `generate_world_config_gui.exe` to [Releases](https://github.com/svamp3717/cwr_assault_planner/releases).

Existing tags are rejected to avoid replacing published releases.

### Build locally on Windows

From the repository root with 64-bit Python 3.11:

```powershell
python -m pip install "pyinstaller>=6.11,<7"
python -m PyInstaller --noconfirm --clean --onefile --windowed --name generate_world_config_gui --paths tools --add-data "cwr_assault_planner_v203.eden:cwr_assault_planner_v203.eden" tools/generate_world_config_gui.py
```

The executable is written to `dist/generate_world_config_gui.exe`.

## Development and testing

Run the Python tests in an environment with a working graphical display:

```bash
python -m unittest discover -s tests -v
```

On headless Linux with Xvfb and xauth installed:

```bash
xvfb-run -a python -m unittest discover -s tests -v
```

The tests cover parser and placement logic, map editing, mission folder exports, asset profile consistency and mission-script regressions. They do not execute the CWA/OFP engine or establish that every mod/terrain combination works in-game. Test mission startup, objectives, insertion, logistics, revival/respawn and extraction before distributing new ports.
