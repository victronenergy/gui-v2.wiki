### THIS DOC IS ONLY FOR Qt 6.5.2 / 6.5.3 - (TO FIX THE KEYBOARD IN WASM)

This document explains how to patch and build the Qt 6.5.2 or Qt 6.5.3 sources, fixing a bug on the WASM builds related to the keyboard.

In February 2024 we'll switch to Qt 6.6.something, which already has this fix: this document is then obsolete.


If you are just building gui-v2 yourself, these instructions are not required.
These instructions are only required if you are creating an SDK with a patched/modified Qt.

### Host build

You need to build qt for the host first i.e. configure, make, make install. 
   - I checked out the qt source with git, following the instructions at: https://wiki.qt.io/Building_Qt_6_from_Git.
   - There were a bunch of packages missing from my build pc that are needed to build qt. 
   - I had to do this:

```
sudo apt install gperf libcups2-dev libxkbcommon-dev libnss3-dev libdrm-dev
cd ~/src/
git clone git://code.qt.io/qt/qt5.git qt6
cd qt6
git checkout v6.5.3
perl init-repository
mkdir qt6-build
cd qt6-build/
../configure
cmake --build . --parallel
sudo /opt/cmake-3.27.4-linux-x86_64/bin/cmake --install .
```

On ubuntu, this installs qt to: /usr/local/Qt-6.5.3/, which is handy as it doesn't clash with the qt MaintenanceTool's installations, which go to /opt/Qt/6.5.3.

### Patch

To fix the keyboard issue, apply this patch: https://code.qt.io/cgit/qt/qtbase.git/commit/?h=6.5&id=110286341a0a745aa505a10cd39eb56148e53d9f

### wasm build

Then, build the Qt For WebAssembly

```
cd ~/src/qt6/
mkdir qt6-wasm-build
cd qt6-wasm-build
CMAKE_PREFIX_PATH=/usr/local/Qt-6.5.3/lib/ QT_HOST_PATH=/usr/local/Qt-6.5.3/ ../configure -platform wasm-emscripten
cmake --build . --parallel
sudo /opt/cmake-3.27.4-linux-x86_64/bin/cmake --install .
```

