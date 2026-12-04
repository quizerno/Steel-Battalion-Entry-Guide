
### Building Xemu Yourself (TBD)
"If you are knowledgeable on C++ or have coding experience, you can clone either the main branch of xemu or the USB Pass-Through branch. You can edit the files and build Xemu for yourself [here](https://xemu.app/docs/dev/building-from-source/#__tabbed_1_2).


apt-get update && apt-get install curl

#### Clone and build
git clone https://github.com/xemu-project/xemu
docker run --rm -v $PWD/xemu:/xemu -w /xemu \
    -e CCACHE_DIR=/xemu/ccache \
    ghcr.io/xemu-project/xemu-win64-toolchain:latest \
    ./build.sh -p win64-cross
#### Run
./xemu/dist/xemu.exe

docker run --rm -v $PWD/usbpass:/usbpass -w /usbpass \
    -e CCACHE_DIR=/usbpass/ccache \
    ghcr.io/xemu-project/xemu-win64-toolchain:latest \
    ./build.sh -p win64-cross







#### Building PenguinBox (TBD)

Dependencies that might have to be installed
```

pip install -U sphinx --break-system-packages

pip install sphinx-rtd-theme --break-system-package

sudo apt-get install libglib2.0-dev

sudo apt-get install build-essential git make \
pkg-config cmake ninja-build gnome-desktop-testing libasound2-dev libpulse-dev \
libaudio-dev libfribidi-dev libjack-dev libsndio-dev libx11-dev libxext-dev \
libxrandr-dev libxcursor-dev libxfixes-dev libxi-dev libxss-dev libxtst-dev \
libxkbcommon-dev libdrm-dev libgbm-dev libgl1-mesa-dev libgles2-mesa-dev \
libegl1-mesa-dev libdbus-1-dev libibus-1.0-dev libudev-dev libthai-dev libusb-1.0-0-dev

sudo apt-get install libvulkan-dev
 sudo apt-get install build-essential git make libpipewire-0.3-dev libwayland-dev libdecor-0-dev liburing-dev

sudo apt-get install libepoxy-dev
 sudo add-apt-repository ppa:kisak/kisak-mesa && sudo dpkg --add-architecture i386 && sudo apt update && sudo apt upgrade && sudo apt install libgl1-mesa-dri:i386 mesa-vulkan-drivers mesa-vulkan-drivers:i386


sudo apt-get install python3-sphinx

sudo apt-get install python3-sphinx-rtd-theme

#if needing to remove some dependencies

pip uninstall sphinx --break-system-packages
pip uninstall sphinx-rtd-theme --break-system-packages

```
