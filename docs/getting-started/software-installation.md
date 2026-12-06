# Software Installation

Now that you're done with the hardware side of RackRunner, it's time to install the software.

??? tip "Coming soon: Automated Installer"
    Work-in-progress...

    Run the automated installer script in SSH

    ```sh
    curl -fsSL https://swap.3dc.dev/install.sh | bash
    ```

???+ note "Manual Installation"

    ```sh
    # Clone the repository
    git clone https://github.com/3DCoded/RackRunner
    # Install extras module and configuration
    cd RackRunner
    ln -sf "$(realpath extras/rackrunner.py)" ~/klipper/klippy/extras/rackrunner.py
    ln -sf "$(realpath config)" ~/printer_data/config/RackRunner
    # Restart Klipper
    sudo service klipper restart
    ```

Include RackRunner configuration in your printer's `printer.cfg`.

```ini
[include RackRunner/main.cfg]
```

This includes `main.cfg`, which in turn includes `motion.cfg` and `cut.cfg`.

## Configuring Filament Sensors

You must have at least one filament sensor configured in Klipper. For example:

```ini
[filament_switch_sensor extruder]
switch_pin: ^PA0
pause_on_runout: False

[filament_switch_sensor toolhead]
switch_pin: ^PA1
pause_on_runout: False
```

!!! warning "Sensor Names"
    The `[filament_switch_sensor ...]` section names (e.g., `extruder`, `toolhead`) must match what you specify in `[rackrunner]` via `extruder_sensor` and `toolhead_sensor`.

## Next Steps

Once installed, proceed to [Configuration](configuration.md) to tune parameters for your specific setup.