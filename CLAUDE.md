# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Klipper/Moonraker configuration for a Vz-BoT 330 (corexy) 3D printer: BTT Manta M8P + CM4 main board, BTT EBB36 CAN toolhead, Cartographer probe. Hardware list is in `README.md`. There is no build, lint or test tooling. Config is checked by Klipper itself when it restarts (`RESTART` / `FIRMWARE_RESTART` in the console, with errors in `klippy.log`). On the printer it lives in `/home/pi/printer_data/config`. MCU firmware build/flash settings (Katapult over CAN for the EBB36, DFU for the M8P) are in `flash_instructions.md`.

## How the config fits together

- `printer.cfg` is **gitignored**, because Klipper rewrites it (`SAVE_CONFIG` block) and it holds machine-specific values. `printer.cfg.template` is the tracked copy. It holds the `[include]`s, MCU CAN UUIDs, per-nozzle `[extruder]` values (nozzle_diameter / pressure_advance), and a snapshot of the auto-generated `#*#` SAVE_CONFIG block (PID, input shaper, Cartographer model, bed mesh). Never hand-edit the `#*#` block.
- The include order is `config.d/*` (hardware), then `macros.d/*` (gcode macros), then the rest of `printer.cfg`. `portable-input-shaper.cfg` (RP2040 ADXL, mcu `pis`) and `nozzle-input-shaper.cfg` (STM32F042 ADXL, mcu `nis`) are optional includes that are commented out by default. They redefine `[resonance_tester]`.
- **Section names are global across all included files.** If a section is repeated, Klipper merges its options and the later file wins silently. Commit daef9ff fixed exactly this (template `[printer]`/`[resonance_tester]` overriding `config.d`). Before you add a section or macro, grep for it across `config.d/`, `macros.d/`, the template and the input-shaper files.
- Pins: unprefixed pins belong to the main M8P MCU. That MCU acts as the USB-to-CAN bridge and uses the `m8p_1.1` aliases. Toolhead pins use the `can0:` prefix (EBB36, `ebb36_1.2` aliases in `config.d/board-pins.cfg`).
- Moonraker integrations used from macros: Spoolman (`SET_ACTIVE_SPOOL` / `CLEAR_ACTIVE_SPOOL` via `action_call_remote_method`) and host shutdown (`macros.d/host.cfg`).

## Macro conventions

- The slicer calls `START_PRINT BED_TEMP= EXTRUDER_TEMP=` and `END_PRINT` (`macros.d/print.cfg`). START_PRINT runs: heat bed → `G28` → `CLEAN_NOZZLE` → `G28 Z` → `BED_MESH_CALIBRATE ADAPTIVE=1` → `CARTOGRAPHER_TOUCH` at 148 °C → skew profile `CaliFlower` → `LINE_PURGE`.
- KAMP was removed. Adaptive meshing is native, and `LINE_PURGE` works out the print area from `printer.exclude_object` polygons, so the slicer must emit object labels.
- Tunables live in settings-only macros made of `variable_*` with an empty/no-op gcode body: `_FILAMENT_SETTINGS` (`macros.d/filament.cfg`) and `_CLEAN_VARS` (`macros.d/nozzle-clean.cfg`). Read them via `printer['gcode_macro _NAME'].var` and change them at runtime with `SET_GCODE_VARIABLE`. Prefer adding a variable over hard-coding values.
- Macros with a leading `_` are internal (hidden in UIs).
- All PAUSE/RESUME/CANCEL_PRINT, M600 and filament sensor/runout/load/unload logic is in `macros.d/filament.cfg` (the flow is described in its header). Sensor hardware is in `config.d/filament-sensor.cfg`.
- `SET_VELOCITY_LIMIT` is overridden (`rename_existing: SET_VELOCITY_LIMIT_BASE`) to scale accelerations by `factor × height_factor` (`macros.d/accel-factor.cfg`). `factor` is manual (`SET_ACCEL_FACTOR`). `height_factor` is interpolated from 1.0 at Z0 to an end factor at the print height (`START_PRINT PRINT_HEIGHT= HEIGHT_ACCEL_END=` or `SET_HEIGHT_ACCEL`), updated by the `_HEIGHT_ACCEL_LOOP` delayed_gcode while printing. When a factor changes, the current accel is rescaled by old/new ratio from `printer.toolhead.max_accel`. Internal code that must bypass the factors calls `SET_VELOCITY_LIMIT_BASE`.
- Use `PARK` (with `MOVE_TO_*_CORNER` built on it) for toolhead moves out of the way. It checks homing and clamps Z against `axis_maximum` after converting gcode coordinates to toolhead coordinates (gcode offset + mesh), which avoids "move out of range" errors. Wrap moves in `SAVE_GCODE_STATE`/`RESTORE_GCODE_STATE` and don't leave the printer in relative mode.
- Indent Jinja/gcode blocks with spaces, not tabs. Mixed tabs have broken macros before.
