# Detailed Configuration Reference

## Main Section (`[rackrunner]`)

| Parameter | Type | Default | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `log_level` | int | `0` | No | Logging level (`0` = log everything, higher values log less). |
| `debug_stats` | bool | `False` | No | Enable extra swap timing that breaks down time spent waiting, split by load and unload. See [Debug Swap Statistics](#debug-swap-statistics-debug_stats). Requires a restart to take effect. |
| `extruder_sensor` | str | `None` | Yes* | Name of the Klipper filament sensor object at the extruder (e.g. `filament_switch_sensor extruder`). |
| `toolhead_sensor` | str | `None` | Yes* | Name of the Klipper filament sensor object at the toolhead. |
| `extruder_to_toolhead_dist` | float | `None` | Yes** | Distance in mm between the extruder and toolhead sensors (required if both sensors are used). |
| `extruder_sensor_to_nozzle` | float | `None` | No | Distance in mm from the extruder sensor to the nozzle. |
| `toolhead_sensor_to_nozzle` | float | `None` | No | Distance in mm from the toolhead sensor to the nozzle. |
| `load_expr` | str | `None` | Yes | Sensor-relative positioning expression for loading (e.g. `t + 20` or `e + 33`). |
| `unload_expr` | str | `None` | Yes | Sensor-relative positioning expression for unloading (e.g. `e + 33` or `t + 20`). |
| `travel_speed` | float | `100` | No | Gantry travel speed in mm/s. |
| `rack_speed` | float | `80` | No | Speed of the rack movement in mm/s. |
| `pickup_speed` | float | `10` | No | Speed for picking up a tool gate in mm/s. |
| `drop_approach_speed` | float | `10` | No | Speed for approaching the dock in mm/s. |
| `drop_release_speed` | float | `10` | No | Speed for releasing a tool gate in mm/s. |
| `nozzle_load_speed` | float | `30` | No | Speed to load filament to the nozzle in mm/s. |
| `nozzle_unload_speed` | float | `30` | No | Speed to unload filament from the nozzle in mm/s. |
| `nozzle_unload_dist` | float | `0` | No | Distance in mm to retract filament from the nozzle during unload. Usually set to 0 since tip cutting already retracts the tip. |
| `pre_unload_macro` | str | `None` | No | G-code macro to run before unloading (e.g. `RR_CUT`). |
| `residual_filament` | float | `0` | No | Residual filament length in mm after cutting (used to adjust load distance). |
| `rack_y` | float | `None` | Yes | Y coordinate of the rack. |
| `safe_y` | float | `None` | Yes | Safe Y coordinate for gantry travel. |
| `safe_z` | float | `None` | No | Safe Z height to lift to before moving. |
| `rack_load_x` | float | `None` | Yes | X coordinate of the load end of the rack. |
| `rack_unload_x` | float | `None` | Yes | X coordinate of the unload end of the rack. |
| `in_rot_dist` | float | `22` | No | Inner gear rotation distance per revolution in mm. |
| `out_gear_dim` | float | `12` | No | Outer gear diameter in mm. |
| `sensor_delay` | float | `500` | No | Dwell time in milliseconds to allow sensors to stabilize. |
| `rack_load_buffer_x` | float | `5` | No | Extra distance in mm to load past the sensor. |
| `rack_unload_buffer_x` | float | `5` | No | Extra distance in mm to unload past the sensor. |

\* At least one of `extruder_sensor` or `toolhead_sensor` must be specified.  
\** Required when both sensors are specified.

## Debug Swap Statistics (`debug_stats`)

Set `debug_stats: True` in `[rackrunner]` (requires a restart) to additionally track how long a swap spends *waiting*, broken up by load and unload. This is mainly useful for tuning `sensor_delay` and seeing where swap time goes. When disabled (the default) there is no timing overhead and no change to the statistics output.

Each load/unload phase reports three wait categories:

| Category | Meaning |
| :--- | :--- |
| `sensor dwell` | Time in `sensor_delay` dwells given to sensors to stabilize (`query_sensor` / `get_distance_past`). |
| `sensor retry` | Time in the short 0.1 s dwells used to re-check a sensor that did not report the expected state (sensor noise filtering). |
| `wait moves` | Time blocked in `wait_moves()` waiting for queued rack/extruder motion to finish. This is mostly motion time, not idle time. |

Categories include a count of how many waits occurred (e.g. `sensor dwell 1.50s (x3)`) plus a total. Values appear:

- In the swap statistics printed when a swap completes (latest and running average, per phase).
- In `RR_STATUS STATS=1` as average load/unload wait lines.
- In the `stats` object returned by `get_status` (`averages`, per-swap `history` entries, and the in-progress `current_waits` snapshot), persisted alongside the existing swap stats.

For operations run outside a full swap (e.g. `RR_SELECT`, `RR_DESELECT`, `TNONE`, and the calibration estimates), the waits for that load/unload operation are logged as a `Debug waits (load|unload): ...` line when the operation finishes instead of being added to swap history.

## Tool Sections (`[rackrunner <n>]`)

Each tool (e.g., `[rackrunner 0]`, `[rackrunner 1]`) inherits parameters from `[rackrunner]` but can override them or specify tool-specific settings:

| Parameter | Type | Default | Required | Description |
| :--- | :--- | :--- | :--- | :--- |
| `dock_x` | float | `None` | Yes | X coordinate of the tool's dock. |
| `dock_y` | float | `None` | Yes | Y coordinate of the tool's dock. |
| `dock_x_move` | float | `None` | Yes | X offset to move when picking up or dropping off. |
| `skip_safe_y_between_rack_dock` | bool | `False` | No | If `True`, skip the Y-safe move between rack and dock. After picking up a gate, the gantry is left at the greater of `dock_y` and `rack_y` instead of `safe_y`. Drop-off is unaffected. |
| `spoolman_id` | int | `None` | No | Optional Spoolman ID for this tool. |

## Sensor expressions (`load_expr` / `unload_expr`)

Expressions take the form `<sensor> + <offset>`, where `<sensor>` is `e` (extruder) or `t` (toolhead), and `<offset>` is a float in mm.

Examples:

- `t + 20` — load until filament is 20 mm past the toolhead sensor.
- `e + 33` — unload until filament is 33 mm past the extruder sensor.

The referenced sensor must be configured, otherwise a config error is raised.

## Runtime Parameter Tuning

You can adjust editable parameters at runtime using `RR_SET_PARAM`:

```gcode
RR_SET_PARAM PARAM=rack_speed VALUE=40
RR_SET_PARAM TOOL=0 PARAM=spoolman_id VALUE=12
```

The following parameters are editable at runtime:

- `extruder_sensor`
- `toolhead_sensor`
- `extruder_to_toolhead_dist`
- `travel_speed`
- `rack_speed`
- `pickup_speed`
- `drop_approach_speed`
- `drop_release_speed`
- `nozzle_load_speed`
- `pre_unload_macro`
- `residual_filament`
- `nozzle_unload_speed`
- `nozzle_unload_dist`
- `extruder_sensor_to_nozzle`
- `toolhead_sensor_to_nozzle`
- `rack_y`
- `safe_y`
- `safe_z`
- `rack_load_x`
- `rack_unload_x`
- `rack_length`
- `in_rot_dist`
- `out_gear_dim`
- `e_dist`
- `sensor_delay`
- `dock_x`
- `dock_y`
- `dock_x_move`
- `spoolman_id`
- `skip_safe_y_between_rack_dock`
