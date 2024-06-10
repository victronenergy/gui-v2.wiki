## gui-v2 ##

There are two targets / build types:

1. [Building to run on a GX device](#building-for-gx-device) itself, and displaying on the local display. So Ekrano GX and/or Cerbo with GX Touch 50 and GX Touch 70.
2. [Building the WebAssembly](#building-for-webassembly) build, which might be hosted on the GX device, but in the end runs in a browser and gets data over MQTT.

### Building for GX Device ###

This chapter instructs how to build the guiv2 with a GX device as the target to run it on.

Requirements:

1. Your host must have the Venus OS SDK installed. Note that that SDK is only available for hosts (= laptops) running linux, either bare metal or as VM. And requires an intel processor. So for example using a Apple M2 for building it is not going to work. To install that SDK, [see the Venus OS SDK instructions](https://github.com/victronenergy/venus/wiki/howto-install-and-use-the-sdk). Make sure to use a recent one, ie v3.20~29 or later, due to Qt 6.5.2 support.
2. SSH access onto GX device.
3. Install Qt6 libraries onto the GX device, [instructions here](https://github.com/victronenergy/gui-v2/wiki/Updating-the-firmware-on-the-CerboGX).

Instructions for first building and then running the gui:
```
# create venus dir for sdk:
$ cd /opt
$ sudo mkdir venus

# extract the sdk
$ cd ~ # or wherever you downloaded the sdk .sh
$ ./venus-dunfell-x86_64-arm-cortexa7hf-neon-vfpv4-toolchain-qte-v3.20~29.sh

# source the sdk env and build
$ . /opt/venus/dunfell-arm-cortexa7hf-neon-vfpv4/environment-setup-cortexa7hf-neon-vfpv4-ve-linux-gnueabi
$ cd ~/gui-v2 # or wherever your code repository is
~/gui-v2$ git checkout -b main origin/main
~/gui-v2$ git submodule update --init
~/gui-v2$ mkdir build
~/gui-v2$ cd build
~/gui-v2/build$ cmake -DCMAKE_BUILD_TYPE=MinSizeRel ../
~/gui-v2/build$ cmake --build . --config MinSizeRel

# now, you choose whether you want to install a bundled build on your cerbo (best performance, can't edit qml sources)
# or a file system build (slightly slower, can edit qml sources)
```
#### Bundled builds (best performance, can't edit qml sources on the cerbo) ####
Choose this option if you don't want / need to change qml source code on the device
```
~/gui-v2/build$ scp bin/venus-gui-v2 root@cerbogx:~/
~/gui-v2/build$ ssh root@cerbogx

Run with:
root@einstein:~# ./venus-gui-v2 
or with:
root@einstein:~# ./venus-gui-v2 --mqtt 127.0.0.1
for DBus vs MQTT backend, respectively.
```

#### Filesystem builds (slightly slower, can edit qml source files directly on the cerbo) ####
Choose this option if you want to be able to edit qml source files on the cerbo, and restart the app to see the result of your changes

```
# the following creates an 'install' directory containing the binary, and all of the qml source files to load at runtime
~/gui-v2/build$ cmake --install .

# scp the install directory to device and run.
~/gui-v2/build$ scp -r install root@cerbogx:~/
~/gui-v2/build$ ssh root@cerbogx
root@einstein:~# cd install

Run with:
root@einstein:~/install# ./venus-gui-v2 
or with:
root@einstein:~/install# ./venus-gui-v2 --mqtt 127.0.0.1
for DBus vs MQTT backend, respectively.

# If you like, can also stop the built-in gui app
svc -d /service/gui
# Or start it again (or -t to restart without stopping first)
svc -u /service/gui
```

### Linux ###
Build using Qt 6.5.2.  You need to build and install QtMqtt into the Qt directory yourself, prior to building gui-v2.  Instructions for building QtMqtt are in a later section.
```
~/git/victron$ git clone https://github.com/victronenergy/gui-v2.git
~/git/victron$ cd gui-v2/
~/git/victron/gui-v2$ git submodule update --init
~/git/victron/gui-v2$ mkdir build
~/git/victron/gui-v2$ cd build/
~/git/victron/gui-v2/build$ /opt/Qt/Tools/CMake/bin/cmake -DCMAKE_BUILD_TYPE=MinSizeRel ../
~/git/victron/gui-v2/build$ /opt/Qt/Tools/CMake/bin/cmake --build .
```

During development you may want to disable QML pre-compilation with parameter `-DNO_CACHEGEN=True` to speed up the build times from minutes to seconds:

```
~/git/victron/gui-v2/build$ /opt/Qt/Tools/CMake/bin/cmake -DCMAKE_BUILD_TYPE=MinSizeRel -DNO_CACHEGEN=True ../
~/git/victron/gui-v2/build$ /opt/Qt/Tools/CMake/bin/cmake --build .
```

### Building for WebAssembly

First of all note that this build is also done via the Github Action script: [`build-wasm.yml`](https://github.com/victronenergy/gui-v2/blob/main/.github/workflows/build-wasm.yml). 

Installation instructions are using [aqt](https://aqtinstall.readthedocs.io/en/latest/getting_started.html) for installing Qt. Of course it is also possible to install all using the normal Maintenance tool, `aqt` is used because it is more suitable for automated installs. 

#### Installing dependencies

Starting with a recent Ubuntu linux distribution:
```
sudo apt-get install -y  g++ build-essential mesa-common-dev libssl-dev \
                                wget lsb libgl1-mesa-dev libxkbcommon-x11-0 libpulse-dev p7zip-full \
                                ninja-build dos2unix
```

As mentioned `aqt` is needed in order to follow the rest of the instructions:
```
pip install aqtinstall
```

The command `yq` is needed for running the later mentioned `qt-fixes.sh` script:
```
sudo snap install yq
```

#### Setting variables
Notice that the versions and install directory are set using environment variables. Make sure to source these first before copy/pasting the rest of the instructions:

```
export QT_VERSION=6.6.1
export EMSCRIPTEN=3.1.37
export OUTPUTDIR=/opt/hostedtoolcache
```

#### Install Qt for desktop
```
aqt install-qt linux desktop ${QT_VERSION} gcc_64 -m qtwebsockets qt5compat qtshadertools --outputdir ${OUTPUTDIR}/Qt
````
This install is needed for building QtMQTT later on.

####  Install Qt for webassembly
```
aqt install-qt linux desktop ${QT_VERSION} wasm_singlethread -m qtwebsockets qt5compat qtshadertools --outputdir ${OUTPUTDIR}/Qt
````

####  Install Qt tools
```
aqt install-tool linux desktop tools_cmake --outputdir ${OUTPUTDIR}/Qt
```

####  Patching
If you've used the Maintenance tool for installation so far, this might not be needed. The aqt install however does miss some needed settings. It lacks some executable bits and has some paths wrong. On the Github Action side, the `qt-fixes.sh` shell script takes
care of this. _If_ you have used the same `OUTPUTDIR` (`/opt/hostedtoolcache`) _and_ you have `yq` installed, you can run the script: `./.github/patches/qt-fixes.sh` to do these patches for you. Otherwise please check the script and do these patches manually.

####  Install emscripten
```
cd ${OUTPUTDIR}
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk
./emsdk install ${EMSCRIPTEN}
./emsdk activate ${EMSCRIPTEN}
```

#### Make and install QtMQTT
```
cd ${OUTPUTDIR}
source "${OUTPUTDIR}/emsdk/emsdk_env.sh"
git clone https://github.com/qt/qtmqtt.git
cd qtmqtt
git checkout $QT_VERSION
mkdir build-qtmqtt && cd build-qtmqtt
export PATH=${OUTPUTDIR}/Qt/Tools/CMake/bin:$PATH
export QTDIR=${OUTPUTDIR}/Qt/$QT_VERSION/wasm_singlethread
${QTDIR}/bin/qt-configure-module ..
cmake --build .
cmake --install . --prefix ${QTDIR} --verbose
```

#### Build the wasm files
Now, wherever you are used to putting your git files:
```
git clone https://github.com/victronenergy/gui-v2.git
cd gui-v2
git submodule update --init
mkdir build-wasm
cd build-wasm
${QTDIR}/bin/qt-cmake -DCMAKE_BUILD_TYPE=MinSizeRel ..
cmake --build .
```

Alternative is running QtCreator to do this:
- Under _Tools->Options->Devices->WebAssembly_ point QtCreator at your emscripten SDK, restart QtCreator
- open gui-v2 project (CMakeLists.txt file) in QtCreator, configure gui-v2 for WebAssembly single_threaded target, minimum size release build

**NOTE**: on Mac OS X and Linux, you may have to start QtCreator using a terminal from which you have sourced the emsdk_env.sh!

####  Optional patching:  

The Github Action build now does some (optional) patching. This is needed for changing the logo, default to connect to localhost and making sure that the build also works via VRM downloads.

The following patch file can be run locally to do the same thing:
```
#!/bin/sh

# run this after cd build-wasm directory.
# artifacts will be under ./artifacts/wasm
# ready for scp to device.

mkdir -p artifacts/wasm
cp venus-gui-v2.html venus-gui-v2.js venus-gui-v2.wasm qtloader.js ../gui-v2/images/victronenergy.svg ../gui-v2/.github/patches/index.html.patch artifacts/wasm/
mv artifacts/wasm/venus-gui-v2.html artifacts/wasm/index.html
dos2unix artifacts/wasm/index.html artifacts/wasm/index.html.patch
patch artifacts/wasm/index.html < artifacts/wasm/index.html.patch
grep -q -E '^var createQtAppInstance' artifacts/wasm/venus-gui-v2.js
sed -i "s%^var \(createQtAppInstance\)%window.\1%" artifacts/wasm/venus-gui-v2.js
cp ../gui-v2/.github/patches/Makefile artifacts/wasm/
cp ../gui-v2/LICENSE.txt artifacts/wasm/
cd artifacts/wasm
gzip -c venus-gui-v2.wasm > venus-gui-v2.wasm.gz
sha256sum venus-gui-v2.wasm > venus-gui-v2.wasm.sha256
```

- deploy: place the following files in a separate directory:

```
qtloader.js
qtlogo.svg
venus-gui-v2.html
venus-gui-v2.js
venus-gui-v2.wasm
```

####  Run and test the webassembly
```
C:\Development\emscripten\emsdk\python\3.9.2-1_64bit\python.exe \
  C:/Development/emscripten/emsdk/upstream/emscripten/emrun.py \
    --browser chrome --port 30000 --no_emrun_detect
    --serve_after_close C:/path/to/deployment/dir/venus-gui-v2.html
```
Note: any simple web server should suffice, if you don't have emrun.

Also note that the webassembly build will try to connect to the localhost by default. When running the webassembly on a non-GX device, you will need to tell the webassembly to connect to a GX device on your network, by adding `?mqtt=ws://venus.local:9001` to the url.

#### Serving the WebAssembly Application

The WebAssembly application needs to be served by a webserver.

On desktop, you can serve it with emrun or another local webserver (see the instructions above).

The CerboGX has its own nginx HTTP server, and by default serves the content from `/var/www/venus/gui-beta` to the path `http://<ip_address>/gui-beta/`.

If you rebuild the WebAssembly application locally and want to test using e.g. Android Chrome or iOS Safari, you may follow these steps:

- on device, backup the existing files:
```
# mount -o remount,rw /
# cd /var/www/venus/gui-beta/
# mv qtloader.js qtloader.js.bak
# mv venus-gui-v2.js venus-gui-v2.js.bak
# mv venus-gui-v2.wasm.gz venus-gui-v2.wasm.gz.bak
# mv venus-gui-v2.wasm.sha256 venus-gui-v2.wasm.sha256.bak
```

- then scp newly built files to the device from your host:
```
$ scp qtloader.js venus-gui-v2.js venus-gui-v2.wasm root@cerbo:/var/www/venus/gui-beta/
```
Note: do NOT replace index.html on device, as the index.html has a necessary patch to pass appropriate arguments to the wasm application (e.g. MQTT address).

- on device, generate appropriate gz and sha256 sum files:
```
# gzip -c venus-gui-v2.wasm > venus-gui-v2.wasm.gz
# sha256sum venus-gui-v2.wasm > venus-gui-v2.wasm.sha256
# rm venus-gui-v2.wasm
```
Now reboot the CerboGX before browsing to `http://<ip_address>/gui-beta/` with your mobile device.

## QtMqtt ##

Note that you have to build QtMqtt for your development environment manually, as there is no prebuilt available from the installer.
Some examples:

### Windows (msvc_2019) ###

```
git clone https://github.com/qt/qtmqtt.git
cd qtmqtt
git checkout 6.5.2
mkdir build && cd build
CALL "C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Auxiliary\Build\vcvarsall.bat" amd64
C:\Development\Qt\6.5.2\msvc2019_64\bin\qt-configure-module.bat ..
C:\Development\Qt\Tools\CMake_64\bin\cmake.exe --build .
C:\Development\Qt\Tools\CMake_64\bin\cmake.exe --install . --verbose
```
Note: for debug builds, add `--config Debug` to the last two cmake commands.

### WebAssembly (on Windows) ###

```
git clone https://github.com/qt/qtmqtt.git
cd qtmqtt
git checkout 6.5.2
mkdir build && cd build
CALL "C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvarsall.bat" amd64
C:\Development\emscripten\emsdk\emsdk_env.bat
set PATH=C:\Development\Qt\Tools\CMake_64\bin;%PATH%
C:\Development\Qt\6.5.2\wasm_singlethread\bin\qt-configure-module.bat ..
C:\Development\Qt\Tools\CMake_64\bin\cmake.exe --build .
C:\Development\Qt\Tools\CMake_64\bin\cmake.exe --install . --verbose
```
Note that the vcvarsall.bat path may differ depending on which version of VS you have installed, e.g.:
`CALL "C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvarsall.bat" amd64`

#### Qt 6.5.2 and Windows 11 quirks #####
- Building qtmqtt 6.5.2 for wasm_singlethread on Windows 11 seems to have a couple of quirks.
- First, need to edit `~/Qt/6.5.2/wasm_singlethread/lib/cmake/Qt6BuildInternals/QtBuildInternalsExtra.cmake` to ensure that the Qt paths are properly escaped (e.g. `C:\\Development\\Qt\\6.5.2\\wasm_singlethread` instead of `C:\Development\Qt\6.5.2\wasm_singlethread`
- Second, need to specify an install prefix manually (e.g. `C:\Development\Qt\Tools\CMake_64\bin\cmake.exe --install . --prefix "C:\\Development\\Qt\\6.5.2\\wasm_singlethread" --verbose` for the final step).
- See https://github.com/victronenergy/gui-v2/issues/441#issuecomment-1681609453 for full instructions of building gui-v2 with Qt 6.5.2 wasm_singlethread

### Linux / Mac ###

After cloning `qtmqtt.git` as above, and assuming Qt6 installation in `~/Qt6/6.5.2/macos`:

```
cd ~/Qt6/build-qtmqtt
~/Qt6/6.5.2/macos/bin/qt-cmake /path/to/qtmqtt
cmake --build .
cmake --install . --prefix ~/Qt6/6.5.2/macos --verbose 
```
### WebAssembly (on Linux / Mac) ###

When building for WebAssembly, run `source /path/to/emsdk_env.sh` before building to ensure that the emscripten toolchain is found, and use the `qt-cmake` and `--prefix` for the Qt WASM build (e.g. `~/Qt6/6.5.2/wasm_singlethread`) instead of the desktop build.

e.g.:

```
# assumes Qt For WebAssembly 6.5.2 is installed under ~/Qt6/6.5.2/wasm_singlethread
cd ~/Qt6/
git clone https://github.com/qt/qtmqtt.git
cd qtmqtt
git checkout 6.5.2
cd ~/Qt6/
mkdir -p build-qtmqtt

# assumes you have installed emscripten to ~/emscripten/emsdk
source ~/emcripten/emsdk/emsdk_env.sh
cd ~/Qt6/build-qtmqtt
~/Qt6/6.5.2/wasm_singlethread/bin/qt-cmake ~/Qt6/qtmqtt
cmake --build .
cmake --install . --prefix ~/Qt6/6.5.2/wasm_singlethread --verbose
```
