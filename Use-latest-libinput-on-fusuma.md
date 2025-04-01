# Build and Test latest libinput-tools

ref: https://wayland.freedesktop.org/libinput/doc/latest/building.html

Refer to the official docs:  
https://wayland.freedesktop.org/libinput/doc/latest/building.html

## Install Dependencies

Install the required packages:

```bash
sudo apt install ninja-build meson libudev-dev libevdev-dev libmtdev-dev
```

## Clone Sources

Clone the libinput repository and navigate into it:

```bash
git clone https://gitlab.freedesktop.org/libinput/libinput
cd libinput
```

# How to Build libinput from Source at a Specific Version

With the new feature for the libinput-command option, you can build a specific version (for example, v1.28.1) of libinput from source. Follow the steps below:

```bash
version=1.28.1

git clone https://gitlab.freedesktop.org/libinput/libinput
cd libinput
git checkout $version
mkdir builddir/$version

meson --prefix=/usr builddir/$version/ -Dlibwacom=false -Ddebug-gui=false -Dtests=false -Ddocumentation=false --reconfigure

ninja -C builddir/$version/

builddir/$version/libinput --version
# 1.28.1
```

# Configure Input Plugin to Use the Built libinput Command

Once you have built the libinput binary with the new libinput-command option, update your configuration file (for example, ~/.config/fusuma/config.yml) to use the new binary.

Add the following setting:

```
plugin:
  inputs:
    libinput_command_input:
      libinput-command: /path/to/libinput/builddir/1.28.1/libinput
```

Remember to replace `/path/to/libinput/builddir/1.28.1/libinput` with the actual path of the built binary.
