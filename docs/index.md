# RackRunner

### The MMU with no electronics.

![RackRunner](assets/logo/logo.png){width="250"}

RackRunner is an entirely mechanical filament changer / tool changer hybrid design. It requires zero electronics and drives the filament entirely with gantry motions. The design is deliberately simple for ease of assembly and use. RackRunner is primarily designed for Voron printers but can be adapted to most DIY Klipper 3D printers.

[![Discord Shield](https://discord.com/api/guilds/1307104511663411210/widget.png?style=banner2&)](https://discord.gg/ekqxDhdGCg)

<div style="padding-bottom: 56.25%; position: relative;"><iframe width="100%" height="100%" src="https://www.youtube.com/embed/ANuIQvOej6g" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture; fullscreen" title="Media Embed" style="position: absolute; top: 0px; left: 0px; width: 100%; height: 100%; border: 0px;"></iframe></div>

## Why RackRunner?

Practically every MMU up to this point has used motors to drive filament. This adds a minimum complexity and cost to any MMU design. The goal of RackRunner is to swap filaments with no electronics, making an incredibly simple and easy-to-build system, costing around \$20-\$30 in parts.

## Who Is This For?

RackRunner is designed primarily for those wanting a 2 or 3-filament MMU and are ok with losing some print area off the front of their printer. It's designed around a Voron Trident but can be adapted to the Voron 2.4 or other printers (full CAD is provided).

## Features

- **Closed-loop filament positioning**: Uses Klipper filament switch sensors to estimate and verify filament position without dedicated encoders. Dual-sensor interpolation with `extruder_to_toolhead_dist` provides position feedback during load/unload.
- **Zero-electronics mechanical design**: Rack-and-pinion filament drive powered entirely by gantry motions. No motors, drivers, or wiring required — \$20-\$30 in parts.
- **KlipperScreen panel**: Touchscreen interface for tool selection, rack load/unload, nozzle load/unload, fix state, and sensor status display.
- **Spoolman integration** (optional): Per-tool `spoolman_id` config notifies Spoolman of active spool on tool select/clear on deselect.
- **Flexible Sensor Configuration**: Support for extruder sensor, toolhead sensor, or both. Sensor-relative positioning expressions (`load_expr`, `unload_expr`) for precise filament placement.
- **No need for rewinder or buffer**: RackRunner minimizes the required filament load/unload length to the point where rewinders or filament buffers aren't necessary. You can use your existing spool holders just fine!

## Quick Links

- [How It Works](how-it-works.md)
- [Hardware Assembly](getting-started/hardware-assembly.md)
- [Software Installation](getting-started/software-installation.md)
- [Configuration Guide](getting-started/configuration.md)
- [Extruder Mounts](getting-started/extruder-mounts.md)
- [Tip Cutting](getting-started/tip-cutting.md)
- [KlipperScreen](klipperscreen.md)
- [G-Code Commands](reference/gcode.md)
- [Detailed Configuration Reference](reference/config.md)
- [Future Plans](future-plans.md)

## Credits

This project was partially inspired by the [StealthChanger](https://stealthchanger.com) toolchanger and its passive mechanism and active filament changers like the [3MS](https://3ms.3dcoded.xyz). While this project is completely designed from scratch, both of these projects served as inspiration for the hybrid MMU-toolchanger concept that became RackRunner.

## License

RackRunner software and this documentation are licensed under the GNU GPLv3 License. See [here](https://www.gnu.org/licenses/gpl-3.0.txt) for details.

RackRunner hardware design is licensed under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License. See [here](https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode.txt) for details.
