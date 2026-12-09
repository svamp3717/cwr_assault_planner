# CWR Assault Planner v203

Randomized cooperative mission generator for **ArmA: Cold War Assault / Operation Flashpoint (CWA/OFP)**. Plan an operation in-game, choose the opposition, objectives, insertion and support options, and play a dynamically generated mission.

The original mission template is set on **Everon** and uses WW4 Extended. The World Config Generator can create complete mission folders for other terrains and three different asset presets, without maintaining separate gameplay scripts for each mod.

## Downloads

- [GitHub Releases](https://github.com/svamp3717/cwr_assault_planner/releases) — download `generate_world_config_gui.exe` from the Assets section of a published release when available.
- [Windows build artifacts](https://github.com/svamp3717/cwr_assault_planner/actions/workflows/build-world-config-exe.yml) — development builds from successful workflow runs (GitHub sign-in is required to download Actions artifacts; artifacts are retained for 30 days).
- [Source code](https://github.com/svamp3717/cwr_assault_planner/archive/refs/heads/main.zip) — the Everon mission template, Python tools and tests.

The Windows x64 executable is a standalone application with the GUI, supporting Python modules and the mission template bundled inside. It does not require a separate Python installation or repository download. It is unsigned, so Windows may display a SmartScreen warning. CWA/OFP, terrain addons and gameplay mods are not included.

## Supported asset presets

Choose an asset preset when generating a **complete mission folder**. The exporter updates the mission's editor slots, addon metadata, runtime assets, factions, arsenal and other profile-specific settings.

| Preset | Game requirements | Medical and respawn behavior |
| --- | --- | --- |
| **Vanilla CWA** (generator default) | Stock CWA assets; no WW4 or WGL required | Optional FRevive; INSTANT respawn |
| **WW4 + WW4 Extended** | `WW4_EXT`, `WW4_EXT_VEH`, `WW4EXT_CW` | Optional FRevive; INSTANT respawn |
| **WGL 5.12** | Complete WGL 5.1 installation and 5.12 update | WGL medical system; GROUP respawn; FRevive disabled |

The source Everon template defaults to WW4 so it can still be opened directly with the original mods. For WW4, use the following mod-folder string:

```text
WW4_EXT;WW4_EXT_VEH;WW4EXT_CW
```

**Additional addons:** `editorupdate102` is used by the static artillery objective and remains a requirement. Terrain-specific addons may also be necessary. Vanilla means no WW4/WGL dependency, not necessarily a completely addon-free mission. All multiplayer clients and the server must have the appropriate terrain and selected mods installed.

WGL missions use surviving squad members for group respawn rather than creating new soldiers. Dead AI do not respawn, and extraction only requires surviving original squad members. See [WORLD_PORTING.md](WORLD_PORTING.md#frevive-policy-by-asset-preset) for details and compatibility limitations.

## Quick start

### Play the original Everon mission

1. Download the source ZIP or clone the repository.
2. Copy the included `cwr_assault_planner_v203.eden` folder into your CWA/OFP user `missions` directory for editor/single-player use.
3. For multiplayer, use the editor's multiplayer export or package the mission as a PBO and place it in the appropriate `MPMissions` directory.
4. Launch the game with the WW4 requirements above and load the mission on Everon.
5. Configure the operation using the in-game assault planner.

### Generate a mission for another terrain or asset preset

1. Download and run `generate_world_config_gui.exe` from a successful build or release. Alternatively, launch the Python GUI as described below.
2. Select an unpacked terrain folder containing its `config.cpp`. The generator imports named locations and attempts to infer the world class, base point and map bounds.
3. Review the world class name, locations, base position and usable bounds. Use the **Map editor** tab to adjust or add locations.
4. Enable **Create a complete new mission folder (copy all mission files)**.
5. Select the destination folder, mission template, mission name and desired asset preset. The bundled or repository template is preselected when available.
6. Leave **Use editor site_* markers** unchecked for the normal portable workflow. Click **Create mission folder**.
7. Open the generated mission in the CWA/OFP editor, verify the terrain and unit placement, and save or export it for multiplayer.

The result is a complete mission directory named `<mission name>.<world class>/`, for example `cwr_assault_planner_v203.Abel/` for Malden. Existing mission directories are never overwritten.

To use another asset preset on Everon, follow the same procedure with Everon's terrain config. Generating only `worldConfig.sqs` does not change the asset preset.

## Mission features

- **Randomized operations:** locations, objectives, enemy composition, friendly support and insertion are generated when the mission starts.
- **Co-op / multiplayer:** a WEST player squad, configurable AI squad strength and synchronized mission setup.
- **1–5 objectives:** select from all objective types or enable a custom subset.
- **10 objective types:** Clear Area, Destroy Strategic Target, Collect Intel, Destroy Ammo Box, Destroy Communications, Neutralize Mortar Position, Destroy Fuel Depot, Save Civilians, Steal a Vehicle and Recover Downed Pilot.
- **Insertion methods:** on foot, truck, APC, direct paradrop or helicopter.
- **Configurable opposition:** random, EAST or Resistance, with profile-specific factions and equipment.
- **Enemy force controls:** infantry and vehicle strength, AI skill, fortified defenses, patrol density, aircraft frequency and reinforcement strength.
- **Dynamic opposition:** objective and building defenders, streamed route patrols, ground and airborne reinforcements, attack aircraft, armed vehicles and scripted mortar/artillery fire.
- **Friendly support:** up to four additional allied WEST squads, optional armored support and radio-called air support.
- **Radio Charlie logistics:** one operation-level request for a Jeep, HMMWV, arsenal ammunition box or 5-ton transport truck, with profile-specific equivalents where applicable.
- **Radio Bravo extraction:** call a transport helicopter to the squad leader's selected pickup point; early calls can wait for operation completion.
- **Civilian activity:** ambient civilians, streamed traffic and parked vehicles, persistent vehicle damage/fuel and nearby vehicle availability for escort objectives.
- **Rescue and recovery:** escort civilians or a downed pilot to a safe settlement, or recover a designated enemy vehicle. Improved destination selection and fallback objectives support smaller/custom terrains.
- **Arsenal:** profile-specific weapons, magazines and player models, with support for player and squad AI loadouts.
- **Medical system:** optional FRevive for Vanilla and WW4, with automatic corpse-to-shore relocation disabled by default; WGL uses its own medical system and group respawn.
- **Mission settings:** arsenal, revival where supported, music, start time, weather and optional debug diagnostics.

## World Config Generator

The generator supports:

- Automatic import of `class Names` locations from a terrain's `config.cpp`.
- Editable world class, base position and usable map bounds.
- A coordinate-based map editor for adding, moving, renaming and deleting locations.
- Automatic scaling of placement distances for smaller maps, with manual overrides.
- Standalone `worldConfig.sqs` generation or complete mission-folder export.
- Relocation of editor units, markers and triggers relative to the selected base, with optional playable-unit elevation.
- Asset preset selection with shared gameplay scripts.

The map editor displays coordinates, not terrain imagery. It cannot determine whether a location is underwater, on a steep slope or obstructed. Review the generated mission in the game editor and test the selected terrain and asset preset before distributing it.

See **[WORLD_PORTING.md](WORLD_PORTING.md)** for the detailed GUI, command-line and manual workflows, terrain placement settings, asset profiles and in-game validation checklist.

### Run from Python source

Python 3.11 is used in CI. The tools use the Python standard library, including Tkinter for the GUI (on some Linux distributions Tkinter is a separate system package).

```bash
python tools/generate_world_config_gui.py
```

For config-only generation from the command line:

```bash
python tools/generate_world_config.py /path/to/config.cpp -o worldConfig.sqs
```

The generated configuration must be used with the current portable mission scripts, not an unmodified older mission build.

## Repository layout

| Path | Purpose |
| --- | --- |
| `cwr_assault_planner_v203.eden/` | Complete Everon mission template |
| `cwr_assault_planner_v203.eden/worldConfig.sqs` | World-specific location data, base and bounds |
| `cwr_assault_planner_v203.eden/worldPlacementFunctions.sqf` | Shared world placement helpers |
| `cwr_assault_planner_v203.eden/assets/` | Vanilla, WW4 and WGL profiles and profile selection |
| `tools/generate_world_config_gui.py` | Desktop GUI entry point |
| `tools/generate_world_config.py` | Terrain config parser and generator |
| `tools/world_map.py` | Interactive location editor |
| `tools/mission_package.py` | Complete mission-folder export |
| `tools/asset_packs.py` | Asset preset selection and editor metadata |
| `tests/` | Automated Python tests |
| `.github/workflows/` | CI, Windows builds and release automation |

## Development and releases

### Run tests

```bash
python -m unittest discover -s tests -v
```

The full suite includes Tkinter GUI tests that require a working display. On headless Linux, install Xvfb and xauth and run:

```bash
xvfb-run -a python -m unittest discover -s tests -v
```

Automated tests cover the generator, map editor, static mission references, profiles and exported mission folders. They do not replace in-game testing, especially on custom terrains and hosted/dedicated multiplayer.

### Build a Windows EXE

The [Build World Config Generator EXE](https://github.com/svamp3717/cwr_assault_planner/actions/workflows/build-world-config-exe.yml) workflow runs automatically for relevant changes on `main` and can also be started manually. It runs the full Python test suite on Linux with Xvfb, then packages the GUI on Windows x64 using PyInstaller.

After a successful run, download the **world-config-generator-windows-x64** artifact and extract `generate_world_config_gui.exe`.

To build locally on Windows from the repository root:

```powershell
python -m pip install "pyinstaller>=6.11,<7"
python -m PyInstaller --noconfirm --clean --onefile --windowed --name generate_world_config_gui --paths tools --add-data "cwr_assault_planner_v203.eden:cwr_assault_planner_v203.eden" tools/generate_world_config_gui.py
```

The executable is written to `dist/generate_world_config_gui.exe`.

### Publish a GitHub Release

Maintainers can use the separate [Build and Release World Config Generator EXE](https://github.com/svamp3717/cwr_assault_planner/actions/workflows/release-world-config-exe.yml) workflow:

1. Click **Run workflow** and select `main`.
2. Enter a new version tag (for example, `v2.0.4`).
3. Start the workflow. It validates the tag, runs the shared test/build workflow, creates a release with generated release notes and attaches the EXE.

Releases are published only after the build succeeds. Existing tags are not intentionally overwritten. Release assets remain available on the [Releases page](https://github.com/svamp3717/cwr_assault_planner/releases) until removed, unlike the temporary Actions artifacts.

## Further documentation

- [World porting and asset profile guide](WORLD_PORTING.md)
- [Build workflow](.github/workflows/build-world-config-exe.yml)
- [Release workflow](.github/workflows/release-world-config-exe.yml)
