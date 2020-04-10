# Build and Test latest libinput-tools

```sh
git clone https://gitlab.freedesktop.org/libinput/libinput
cd libinput
sudo apt install ninja-build meson
sudo apt install libudev-dev
sudo apt install libmtdev-dev
meson --prefix=/usr builddir/ -Dlibwacom=false -Ddebug-gui=false -Dtests=false -Ddocumentation=false
ninja -C builddir/
builddir/libinput-debug-events # execute libinput-debug-events
```