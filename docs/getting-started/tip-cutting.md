# Tip Cutting

RackRunner supports a `pre_unload_macro` that lets you use any macro to cut filament before unloading. You can also use a tip forming macro here but it isn't recommended.

## RR_CUT

RackRunner comes with a tip cutting macro `RR_CUT` loosely based on Happy Hare's [`MMU_CUT_TIP`](https://github.com/moggieuk/Happy-Hare/blob/main/config/macros/mmu_cut_tip.cfg) macro. It is a simplified version and you can use any cut macro you want to. If you wish to use this macro, continue, otherwise skip to [other macros](#other-macros).

Configure `rackrunner` to use the `RR_CUT` macro for tip cutting by adding the following to your `printer.cfg`:

``` ini
[rackrunner]
...
pre_unload_macro: RR_CUT
residual_filament: 20 # mm, filament left after cut to prevent oozing on load
```

Declare a macro `RR_CUT_VARS`. Sample values are provided but you'll need to adjust them for your printer and cutting mechanism.

``` ini
[gcode_macro RR_CUT_VARS]
variable_cut_lift_z: 2 # Amount to lift Z before cutting to give clearance from the print
# Coordinates to move to before cut, uses rackrunner.travel_speed
variable_cut_safe_x:
variable_cut_safe_y:
# Coordinates to move to actually depress the cut lever
variable_cut_active_x:
variable_cut_active_y:
variable_cut_speed: 20 # Speed to move to cut position
# Simple Tip Forming
variable_form_dist: 10
variable_form_speed: 30
variable_form_retract_speed: 30
variable_form_times: 1
# Pre-cut retraction
variable_retract_dist: 20
variable_retract_speed: 50
# Release the blade after cutting
variable_post_cut_retract_dist: 3
variable_post_cut_retract_speed: 5
# Push the tip back into the hotend after cutting
variable_pushback_dist: 20
variable_pushback_speed: 30
gcode: RESPOND MSG=""
```

## Other Macros

If you have a different cutting or tip forming macro you want to use, you can configure it as follows:

``` ini
[rackrunner]
...
pre_unload_macro: YOUR_MACRO_NAME
residual_filament: 20 # mm, filament left after cut to prevent oozing on load
```

At the end of your macro, it is recommended to update RackRunner's state to reflect the new filament position with the `RR_SET_STATE` command. This will make unloads more accurate and less likely to overshoot or need automatic correction. Note that this should reflect the distance from the ACTIVE filament tip (the one driven by the extruder), NOT the cut tip left in the nozzle (`residual_filament` is for that).

```
RR_SET_STATE NOZZLE_DIST=xxx
```
