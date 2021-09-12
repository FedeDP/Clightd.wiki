## Build time switches:
* ENABLE_GAMMA=1 (to enable gamma support)
* ENABLE_DPMS=1 (to enable dpms support)
* ENABLE_DDC=1 (to enable [ddcutil](https://github.com/FedeDP/Clightd/wiki/Ddcutil) support)
* ENABLE_SCREEN=1 (to enable screen emitted backlight computation support, X only)
* ENABLE_YOCTOLIGHT=1 (to enable [YoctoLight](https://github.com/FedeDP/Clightd/wiki/Sensors#yoctolight) ALS devices support)

## Build instructions:

Install needed dependencies;  
**On Debian based distros:**

    $ sudo apt install build-essential pkg-config cmake libsystemd-dev libxrandr-dev libxext-dev policykit-1 libpolkit-gobject-1-dev libjpeg-dev libusb-dev libwayland-dev libdrm-dev libddcutil-dev

If `libddcutil-dev` is missing, you need to manually build and install it from source to support external monitors.

**On Fedora:**

    $ sudo dnf install @development-tools cmake systemd-devel libXrandr-devel libXext-devel polkit libjpeg-turbo-devel libusb-devel wayland-devel libdrm-devel ddcutil-lib

On **OpenSuse**:

    $ sudo zypper install --type pattern devel_basis
    $ sudo zypper install cmake systemd-devel libXrandr-devel libXext-devel polkit libjpeg-turbo-devel libusb-1_0-devel wayland-devel libdrm-devel libddcutil3

If `ddcutil-lib` is missing, you need to manually build and install it from source to support external monitors.

-------

Plus, you have to manually install [libmodule](https://github.com/FedeDP/libmodule) and, where missing [ddcutil](https://github.com/rockowitz/ddcutil) from sources.

Then, to build clightd, you just need to issue a:

    $ mkdir build
    $ cd build
    $ cmake \
        -G "Unix Makefiles" \
        -DCMAKE_INSTALL_PREFIX=/usr \
        -DCMAKE_INSTALL_LIBDIR=lib \
        -DCMAKE_BUILD_TYPE="Release" \
        -DENABLE_DDC=1 -DENABLE_GAMMA=1 -DENABLE_DPMS=1 -DENABLE_SCREEN=1 -DENABLE_YOCTOLIGHT=1 \
        ..
    $ make

Installation - Generic OS
-------------------------

    # make install

Installation - Red Hat
----------------------

    $ cpack -G RPM

And finally install generated RPM package.

Installation - Debian / Ubuntu
------------------------------

    $ cpack -G DEB

And finally install generated DEB package.
