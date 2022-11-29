## gui-v2 ##

### Linux ###
```
~/git/victron$ git clone https://github.com/victronenergy/gui-v2.git
~/git/victron$ cd gui-v2/
~/git/victron/gui-v2$ mkdir build
~/git/victron/gui-v2$ cd build/
~/git/victron/gui-v2/build$ /opt/Qt/Tools/CMake/bin/cmake ../
~/git/victron/gui-v2/build$ /opt/Qt/Tools/CMake/bin/cmake --build .
```

## QtMqtt ##

Note that you have to build QtMqtt for your development environment manually, as there is no prebuilt available from the installer.
Some examples:

### Windows (msvc_2019) ###

```
git clone https://github.com/qt/qtmqtt.git
cd qtmqtt
git checkout 6.2.4
mkdir build && cd build
CALL "C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Auxiliary\Build\vcvarsall.bat" amd64
C:\Development\Qt\6.2.4\msvc2019_64\bin\qt-configure-module.bat ..
C:\Development\Qt\Tools\CMake_64\bin\cmake.exe --build .
C:\Development\Qt\Tools\CMake_64\bin\cmake.exe --install . --verbose
```

### WebAssembly (on Windows) ###

```
git clone https://github.com/qt/qtmqtt.git
cd qtmqtt
git checkout 6.2.4
mkdir build && cd build
CALL "C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvarsall.bat" amd64
C:\Development\emscripten\emsdk\emsdk_env.bat
set PATH=C:\Development\Qt\Tools\CMake_64\bin;%PATH%C:\Development\emscripten\emsdk\emsdk_env.bat
set PATH=C:\Development\Qt\Tools\CMake_64\bin;%PATH%
C:\Development\Qt\6.2.4\wasm_32\bin\qt-configure-module.bat ..
C:\Development\Qt\Tools\CMake_64\bin\cmake.exe --build .
C:\Development\Qt\Tools\CMake_64\bin\cmake.exe --install . --verbose
```
Note that the vcvarsall.bat path may differ depending on which version of VS you have installed, e.g.:
`CALL "C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvarsall.bat" amd64`

### Linux / Mac ###

After cloning qtmqtt.git as above, and assuming Qt6 installation in `~/Qt6/6.2.4/macos`:

```
cd ~/Qt6/build-qtmqtt
~/Qt6/6.2.4/macos/bin/qt-cmake /path/to/qtmqtt
cmake --build .
cmake --install . --prefix ~/Qt6/6.2.4/macos --verbose 
```

When building for WebAssembly on Mac, run `source /path/to/emsdk_env.sh` beforehand, and use the `qt-cmake` and `--prefix` for the Qt WASM build (e.g. `~/Qt6/6.2.4/wasm_32`) instead of the desktop build.