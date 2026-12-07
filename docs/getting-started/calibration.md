# Calibration

## Sensor Distance Measurement

RackRunner comes with two calibration commands to help measure sensor distances.

### RR_ESTIMATE_DIST_TO_SENSOR

Measures the distance from the filament tip to the sensor. Examples:

To measure the distance from the unloaded filament position to the extruder sensor, move the filament tip in the gate so that none is sticking out the bottom. Then, turn the outer gear to retract the filament about 10mm and run: { #unload-to-extruder }

```
RR_ESTIMATE_DIST_TO_SENSOR SENSOR=extruder LOAD=1
```

The output distance can be used in your `unload_expr` configuration. If it output a distance of 30mm, you can set `unload_expr: e + 30`

### RR_ESTIMATE_EXT_TH_SENSOR_DIST

If you configured both an extruder and toolhead sensor, you can measure the distance between them by unloading the filament tip a few mm before the extruder sensor then running:

```
RR_ESTIMATE_EX_TH_SENSOR_DIST
```
