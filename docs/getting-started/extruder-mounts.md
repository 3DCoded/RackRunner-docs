# Extruder Mounts

RackRunner requires you modify one part of your printer: the top piece of your extruder. This will be the interface between your extruder and the RackRunner gate.

## Directory

Already-designed extruder mounts are available.

| Extruder | Link                                                                              | Notes               |
| -------- | --------------------------------------------------------------------------------- | ------------------- |
| WWBMG    | [Link](https://github.com/3DCoded/RackRunner-3D/tree/main/UserMods/3DCoded/WWBMG) | Dual-sensor version |

## Designing Your Own

If your extruder isn't in the directory, you can design your own. The general process is:

1. Obtain CAD files for your extruder
2. Import `Minimal Toolhead.step` (from [Printables](https://www.printables.com/model/1938027-rackrunner-the-mmu-with-no-electronics)) into your CAD software
3. Merge the two bodies, ensuring the filament holes line up between the minimal toolhead and your extruder.
4. Add some material below the magnet hole in the minimal toolhead
5. Deepen the magnet hole to 3-3.5mm

Please consider uploading your modified extruder mount to [UserMods](https://github.com/3DCoded/RackRunner-3D/tree/main/UserMods) so others can use it. When you submit a PR and it is merged it will be added to the above directory.
