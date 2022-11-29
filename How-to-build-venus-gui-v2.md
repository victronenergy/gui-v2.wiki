Linux:
```
~/git/victron$ git clone https://github.com/victronenergy/gui-v2.git
~/git/victron$ cd gui-v2/
~/git/victron/gui-v2$ mkdir build
~/git/victron/gui-v2$ cd build/
~/git/victron/gui-v2/build$ /opt/Qt/Tools/CMake/bin/cmake ../
~/git/victron/gui-v2/build$ /opt/Qt/Tools/CMake/bin/cmake --build .
```

Note that you have to build QtMqtt for your development environment manually, as there is no prebuilt available from the installer.
Some examples:

Windows (msvc_2019)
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

WebAssembly (on Windows)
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

On Mac, pass the Qt installation dir when installing the library. E.g.
```
cmake --install . --prefix=/path/to/Qt/6.2.4/macos --verbose
```