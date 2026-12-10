# G-Code Reference

RackRunner registers several G-code commands for controlling tool selection, filament loading/unloading, and calibration.

## Tool Commands

| Command | Arguments | Description |
| :--- | :--- | :--- |
| `T<n>` | `<n>` = tool number (e.g. `T0`, `T1`) | Select the specified tool, unload any currently loaded tool, and load the new tool to the nozzle. |
| `TNONE` | | Deselect the current tool and unload its filament without selecting a new tool. |

## Core Commands

| Command | Arguments | Description |
| :--- | :--- | :--- |
| `RR_SELECT` | `T=<tool_number>` | Select a tool and rack-load its filament to the target sensor position (does not load to nozzle). |
| `RR_DESELECT` | | Rack-unload the current tool's filament and drop it off at its dock. |
| `RR_LOAD_NOZZLE` | | Load the currently selected tool's filament from its current position to the nozzle. |
| `RR_UNLOAD_NOZZLE` | | Unload the currently selected tool's filament from the nozzle using `nozzle_unload_dist`. |
| `RR_STATUS` | `PARAMS=<0\|1>`, `STATS=<0\|1>`, `TOOL=<n>` | Display current status (selected tool, loaded state, nozzle distance). Set `PARAMS=1` to also display parameters; `STATS=1` to display swap statistics (including average load/unload wait times when [`debug_stats`](config.md#debug-swap-statistics-debug_stats) is enabled). `TOOL=<n>` selects a specific tool's parameters (use `TOOL=-1` for global parameters). |

## State & Parameter Commands

| Command | Arguments | Description |
| :--- | :--- | :--- |
| `RR_SET_STATE` | `TOOL=<n>`, `LOADED=<0\|1>`, `NOZZLE_DIST=<mm>` | Manually set persistent state variables. Use `TOOL=-1` to deselect. |
| `RR_SET_PARAM` | `TOOL=<n>` (optional), `PARAM=<name>`, `VALUE=<value>` | Set an editable parameter at runtime. If `TOOL` is omitted, sets the global parameter. |
| `RR_LOG_TEST` | | Emit debug, info, and error log messages to test logging functionality. |

## Calibration Commands

| Command | Arguments | Description |
| :--- | :--- | :--- |
| `RR_ESTIMATE_DIST_TO_SENSOR` | `SENSOR=<extruder\|toolhead>`, `LOAD=<0\|1>` | Estimate the distance from the nozzle to the specified sensor by performing a rack move. |
| `RR_ESTIMATE_EXT_TH_SENSOR_DIST` | | Estimate the distance between the extruder and toolhead sensors (requires both sensors and a selected tool). |

## Macro Commands (in `motion.cfg` / `cut.cfg`)

| Command | Description |
| :--- | :--- |
| `RR_CUT` | Automated filament cutting and tip forming macro sequence (in `cut.cfg`). |
| `RR_MOVE_TO_RACK_LOAD` / `RR_MOVE_TO_RACK_UNLOAD` | Internal gantry macros to position the toolhead at the rack (in `motion.cfg`). |
| `RR_RACK_LEAVE` | Internal macro to move the gantry away from the rack after a move (in `motion.cfg`). |
| `RR_PICK_UP` / `RR_DROP_OFF` | Internal macros for gate pickup and docking (in `motion.cfg`). |
