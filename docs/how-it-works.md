# How It Works

Since RackRunner has no motors, it has to move the filament somehow. How? By using your printer's very-capable motion system.

## Rack and Pinion Mechanism

Each gate (this is the part that holds the filament) has a gear on the inside touching the filament and a gear on the outside, sharing a shaft.

To move the filament, the toolhead picks up the gate and runs the external gear over a rack, driving the shaft, the inner gear, and the filament. It's that simple! No electronics, just a rack and pinion.

## Gantry-Driven Swapping

Because the entire mechanism is driven by the gantry, RackRunner does not require additional motors, drivers, or wiring. It uses standard G-code commands to perform all operations:

* **Selection:** Picks up the tool's gate and loads filament.
* **Deselection:** Unloads filament and drops the gate back to its dock.
* **Loading / Unloading:** Moves filament precisely to and from the nozzle.
* **Cutting:** Uses macros to cut the filament tip with a mechanical cutter (`RR_CUT`).

## Sensor Feedback

RackRunner integrates directly with Klipper's filament sensors (extruder and/or toolhead). By measuring time deltas between sensor triggers and known rack movement speeds, the software precisely estimates filament position without direct encoders on the filament drive path.

!!! tip "Dual-Sensor Interpolation"
    When both an extruder sensor and a toolhead sensor are configured, RackRunner intelligently interpolates filament position based on the known distance between the two sensors (`extruder_to_toolhead_dist`).