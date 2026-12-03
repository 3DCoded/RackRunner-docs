# KlipperScreen

RackRunner provides a KlipperScreen panel for controlling filament swapping from the touchscreen.

![](/assets/ks/main.png)
![](/assets/ks/calibration.png)
![](/assets/ks/fix.png)

## Installation

This assumes you have a _working_ KlipperScreen installation. If you do not, please refer to the [KlipperScreen documentation](https://KlipperScreen.readthedocs.io/en/latest/).

Back up the previous installation:

```sh
cd ~
mv KlipperScreen KlipperScreen-bak # Back up the previous installation
```

Clone RackRunner fork of KlipperScreen:

```sh
cd ~
git clone https://github.com/3DCoded/KlipperScreen-RackRunner.git KlipperScreen
```

Restart KlipperScreen:

```sh
sudo service KlipperScreen restart
```