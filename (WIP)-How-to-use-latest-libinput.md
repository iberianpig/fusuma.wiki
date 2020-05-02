# Build and Test latest libinput-tools

ref: https://wayland.freedesktop.org/libinput/doc/latest/building.html


# Install dependencies

```sh
sudo apt install ninja-build meson
sudo apt install libudev-dev
sudo apt install libmtdev-dev
```

# Clone sources
```sh
git clone https://gitlab.freedesktop.org/libinput/libinput
cd libinput
```

# Build and run libinput-debug-events
```sh
git checkout 1.14.1 # specify version you want to test
meson --prefix=/usr builddir/ -Dlibwacom=false -Ddebug-gui=false -Dtests=false -Ddocumentation=false --reconfigure
ninja -C builddir/
builddir/libinput-list-devices --version # check version
builddir/libinput-debug-events # execute libinput-debug-events
```

# TODO
* switch fusuma source to built `libinput debug-events`