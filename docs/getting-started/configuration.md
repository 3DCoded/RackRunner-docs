# Configuration

RackRunner is configured via the `[rackrunner]` section in your `printer.cfg`. Each tool gate is configured in its own `[rackrunner <n>]` section.

## Sample Config

The following is a complete sample configuration. Copy it into your `printer.cfg` and adjust the values for your machine. Parameters shown without a leading `#` are required (or required under the conditions noted); commented parameters show their default value and may be omitted.

```cfg
# RackRunner main section. One per printer.
[rackrunner]
#log_level: 0
#   Logging level (0 = log everything, higher values log less).
#   The default is 0.
#debug_stats: False
#   Track time spent waiting (sensor dwells, sensor retries, and waiting
#   for queued motion) during swaps, broken up by load and unload.
#   Results are shown in the swap stats output and RR_STATUS STATS=1.
#   The default is False.
extruder_sensor: filament_switch_sensor extruder
#   Name of the Klipper filament sensor object at the extruder.
#   Set to an empty value to disable the extruder sensor.
toolhead_sensor: filament_switch_sensor toolhead
#   Name of the Klipper filament sensor object at the toolhead.
#   Set to an empty value to disable the toolhead sensor.
extruder_to_toolhead_dist: 0
#   Distance in mm between the extruder and toolhead sensors.
#   Required if both sensors are used.
extruder_sensor_to_nozzle: 0
#   Distance in mm from the extruder sensor to the nozzle.
toolhead_sensor_to_nozzle: 0
#   Distance in mm from the toolhead sensor to the nozzle.
#load_expr: t + 20
#   Sensor-relative positioning expression used when loading.
#   Format: '<sensor> + <offset>' where <sensor> is 'e' (extruder) or 't' (toolhead).
#   Required. Example: 't + 20' or 'e + 33'.
#unload_expr: e + 33
#   Sensor-relative positioning expression used when unloading.
#   Format: '<sensor> + <offset>' where <sensor> is 'e' (extruder) or 't' (toolhead).
#   Required. Example: 'e + 33' or 't + 20'.
#travel_speed: 100
#   Gantry travel speed in mm/s. The default is 100.
#rack_speed: 80
#   Speed of the rack movement in mm/s. The default is 80.
#pickup_speed: 10
#   Speed for picking up a tool gate in mm/s. The default is 10.
#drop_approach_speed: 10
#   Speed for approaching the dock in mm/s. The default is 10.
#drop_release_speed: 10
#   Speed for releasing a tool gate in mm/s. The default is 10.
#nozzle_load_speed: 30
#   Speed to load filament to the nozzle in mm/s. The default is 30.
#nozzle_unload_speed: 30
#   Speed to unload filament from the nozzle in mm/s. The default is 30.
#nozzle_unload_dist: 0
#   Distance in mm to retract filament from the nozzle during unload.
#   This is usually 0.
#   The default is 0.
#pre_unload_macro: RR_CUT
#   G-code macro to run before unloading. The default is empty (no macro).
#residual_filament: 0
#   Residual filament length in mm after cutting (used to adjust load distance).
#   The default is 0.
rack_y: 0
#   Y coordinate of the rack.
safe_y: 0
#   Safe Y coordinate for gantry travel.
#safe_z: 0
#   Safe Z height to lift to before moving. Optional; defaults to None (no lift).
rack_load_x: 0
#   X coordinate of the load end of the rack.
rack_unload_x: 0
#   X coordinate of the unload end of the rack.
#in_rot_dist: 22
#   Inner gear rotation distance per revolution in mm. The default is 22.
#out_gear_dim: 12
#   Outer gear diameter in mm. The default is 12.
#sensor_delay: 500
#   Dwell time in milliseconds to allow sensors to stabilize.
#   The default is 500.
#rack_load_buffer_x: 5
#   Extra distance in mm to load past the sensor. The default is 5.
#rack_unload_buffer_x: 5
#   Extra distance in mm to unload past the sensor. The default is 5.

# One section per tool gate. Inherits and may override any parameter
# from the [rackrunner] section above.
[rackrunner 0]
dock_x: 0
#   X coordinate of the tool's dock.
dock_y: 0
#   Y coordinate of the tool's dock.
#dock_x_move: 0
#   X offset to move when picking up or dropping off.
#skip_safe_y_between_rack_dock: False
#   Set to True to skip the Y-safe move between rack and dock.
#   After picking up a gate, the gantry is left at the greater of
#   dock_y and rack_y instead of safe_y.
#spoolman_id: 1
#   Optional Spoolman ID for this tool.

[rackrunner 1]
dock_x: 0
dock_y: 0
#spoolman_id: 2
```

See [Calibration](calibration.md) for instructions on how to determine `load_expr`, `unload_expr`, and `extruder_to_toolhead_dist` .

## Figuring Out Coordinates

!!! tip "Pictures coming soon"

Begin by homing your printer.

### Rack coordinates

Put the first gate (T0) on the toolhead and using KlipperScreen or another interface, move the toolhead until the gate's gear moves to positions 1 and 2, shown in the image.

![](/assets/img/rackcoords.png)

Position 1 is the unload position. Set `rack_unload_x` to the X coordinate and `rack_y` to the Y coordinate of the toolhead. Position 2 is the load position. Set `rack_load_x` to the X coordinate of the toolhead.

### Safe coordinates

Keep the first gate (T0) on the toolhead and move the toolhead behind the gate of T1 as close to it in Y as possible. Move it 5mm further and set `safe_y` to the current Y coordinate. This sets the minimum Y coordinate for safe travel between the rack and the tool docks.

If there is any obstruction on or near the bed (like a nozzle brush) that may collide in during a tool swap, set `safe_z` to the Z coordinate of the nozzle when it is clear of the obstruction. This sets the minimum Z height for all tool swap operations.

### Dock coordinates

Set these coordinates in each `[rackrunner <n>]` section for every tool gate.

Keeping T0 on the toolhead, move the toolhead to the dock of T0. Ensure the the magnets are attracting each other and that the toolhead cannot go any further into the dock. Set `dock_x` and `dock_y` for the current tool to the current X and Y coordinates of the toolhead. 

Repeat for each gate, moving the toolhead to the dock of each gate and setting the coordinates in the corresponding `[rackrunner <n>]` section.



Now you can move on to setting up [KlipperScreen](../klipperscreen.md) and [Tip Cutting](tip-cutting.md).