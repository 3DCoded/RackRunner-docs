# Hardware Assembly

This guide covers sourcing and assembling RackRunner hardware.

## Overview

Each gate holds a length of filament and has two gears sharing a shaft:

- **Inner gear**: Contacts the filament directly and drives it back and forth.
- **Outer gear**: Runs along a fixed rack mounted to the printer frame. As the toolhead moves the gate along the rack, the outer gear turns the shaft, which turns the inner gear and moves the filament.

To swap filaments, the toolhead picks up a gate, runs its outer gear over the rack to drive filament into or out of the path, then drops the gate back at its dock.

For your build you'll need:

- n gates (one per filament)
- n docks (one per gate)
- 1 rack (mounted to the printer frame)
- 1 toolhead mount (to join the toolhead and gate)

## Bill of Materials

Per gate/dock combo:

| Part                  | Quantity | Link                                                               | Notes                                                                                                    |
| --------------------- | -------- | ------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| 5x50mm D-shaft        | 1        | [Aliexpress](https://www.aliexpress.us/item/3256803859811767.html) | Make sure it's a D-shaft "grind flat"                                                                    |
| MR115-2RS bearing     | 2        | [Amazon](https://a.co/d/046eoqHU)                                  |                                                                                                          |
| Inner gear            | 1        | [Aliexpress](https://www.aliexpress.us/item/2255800969967302.html) |                                                                                                          |
| ECAS04                | 1        | [Amazon](https://a.co/d/0e7IgPSi)                                  | You might have these already. The link is a 50-pack because that's what I've tested but you only need 1. |
| Heat Set Insert       | 3        | [Amazon](https://a.co/d/03fKs8TA)                                  | Voron spec (3x5x4). You probably already have these.                                                     |
| M3x8 Set screw        | 1        | [Aliexpress](https://www.aliexpress.us/item/3256806539802800.html) | Secures the outer gear to the shaft                                                                      |
| Zip tie               | 2+       |                                                                    | No wires! This is the tensioning mechanism. Yes this holds up for longer than you may think.             |
| M5x8mm BHCS           | 2        |                                                                    | Mounts the dock to the printer frame                                                                     |
| M5 roll-in nut 2020   | 2        |                                                                    |                                                                                                          |
| M3x8mm SHCS           | 2        |                                                                    | Dock assembly                                                                                            |
| 6x3mm cylinder magnet | 3        | [Amazon](https://a.co/d/0dm2lIQx)                                  | Holds the gate in the dock and to the toolhead                                                           |

That's it per gate — roughly \$20-\$30 in parts you don't already have on hand for a 2- or 3-filament setup.

Rack and Toolhead BOM:

| Part                  | Quantity | Link                              | Notes                                                |
| --------------------- | -------- | --------------------------------- | ---------------------------------------------------- |
| M3x6mm SHCS           | 4        |                                   | These may be longer if you use rack mount extenders  |
| Heat Set Insert       | 4        | [Amazon](https://a.co/d/03fKs8TA) | Voron spec (3x5x4). You probably already have these. |
| M5x8 BHCS             | 2        |                                   | Mounts the rack mount to the printer frame           |
| M5 roll-in nut 2020   | 2        |                                   |                                                      |
| 6x3mm cylinder magnet | 1        | https://a.co/d/0dm2lIQx           | Holds the gate to the toolhead                       |

## Printed Parts

[Printables](https://www.printables.com/model/1938027-rackrunner-the-mmu-with-no-electronics)

Per-gate:

- 1x Gate
- 1x Gate Gear
- 1x Dock
- 1x Dock Mount

Rack:

- 1x Rack
- 1x Rack Mount
- Optional: 1x Rack Mount Extender (moves the rack further in to the build volume for printers that can't reach)

## Assembly Steps

Pictures coming soon:tm:

!!! tip

    For all magnets use superglue if necessary

### Toolhead

1. Replace the top part of the toolhead following your toolhead's instructions
2. Install a 6x3mm cylinder magnet to the toolhead mount

### Rack

1. Install the rack mount to the printer frame using 2x M5x8mm BHCS.
2. Install 4x heat set inserts into the rack.
3. Install the rack to the rack mount using 4x M3x6mm SHCS.

### Gate

1. Install the ECAS04 fitting onto the gate.
2. Install 2x cylinder magnets to the side (facing the same direction).
3. Install 1x cylinder magnet on the bottom of the gate so that it attracts the toolhead magnet.
4. Thread the 5mm shaft through the gate with the inner gear in the middle with the two MR115-2RS bearings on the sides.

    !!! warning "Make sure the inner gear is oriented so that the indented teeth are aligned with the filament path."

    ![](/assets/img/gateshaftcad.png)
5. Install a heat set insert into the outer gear and secure it to the shaft with an M3x8 set screw.
6. Route two zip ties through the gate around the bearings to tension the shaft. For now these should be very loose, just enough to keep the shaft from falling out.
7. Insert a scrap of filament through the gate and evenly tension the zip ties, checking that the shaft spins with only a little resistance, while keeping a firm grip on the filament. When you're satisfied, trim the end of the zip ties.

    ![](/assets/img/ziptie.jpg)

Repeat for each gate (one per filament).

### Dock

1. Install 2x heat set inserts into the dock.
2. Install 2x cylinder magnets to the dock so that they attract the gate magnets.
3. Install 2x M3x8mm SHCS to secure the dock to the dock mount.
4. Use 2x M5x8mm BHCS to secure the dock mount to the printer frame.

## Finishing Touches

1. Install a PTFE tube from your filament spool to the ECAS04 fitting for the gate.
2. Place the gates in their docks and ensure the magnets hold them firmly.

## Manual Tests

!!! warning "This section is a work in progress"

### Pickup and Dropoff

TODO pictures

1. Disable motors (`M84`)
1. Manually move the toolhead to behind the T0 and pick it up using the motions shown below. By the end, the gate should be held firmly by the toolhead and the magnet should be aligning their filament holes together.
    ![](/assets/img/pickupdiagram.png)
1. Manually move the toolhead to drop off the gate into its dock using the motions shown below. The magnets should hold it firmly in place.
    ![](/assets/img/dropoffdiagram.png)
1. Repeat for each gate, ensuring that the toolhead can pick up and drop off each gate without issue.

### Rack Loading and Unloading

1. Disable motors (`M84`)
1. Manually move the toolhead to pick up the T0.
1. Manually move the toolhead to the right side of the rack. Then, move the toolhead along the rack to the left. The filament should be pulled in to the gate and you should see the extruder sensor trigger (if configured).
1. Move the toolhead away from the rack.
1. Manually move the toolhead to the left side of the rack. Then, move the toolhead along the rack to the right. The filament should be pushed out of the gate and you should see the extruder sensor un-trigger (if configured).
1. Repeat for each gate, ensuring that the toolhead can load and unload filament from each gate without issue.
