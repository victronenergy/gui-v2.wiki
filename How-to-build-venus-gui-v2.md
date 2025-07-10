## Use the correct Qt and emscriptem version

-   ARM build: See https://github.com/victronenergy/venus/blob/master/configs/scarthgap/repos.conf#L3

    Normally there is no need to install this yourself. When installing the Venus OS SDK you will automatically get the right Qt version. Note that `scarthgap` is also a version, and to see if that is still being used, see [here](https://github.com/victronenergy/venus/blob/master/.gitlab-ci.yml#L19) in the main Venus OS build script.

-   WASM build & unit test: See https://github.com/victronenergy/gui-v2/blob/main/scripts/.env

Note that the rest of below text refers to Qt and Emscriptem versions as well, above locations in the code and build scripts are leading.

If you use the `*-install-requirements.sh` scripts from the [`scripts` folder](https://github.com/victronenergy/gui-v2/tree/main/scripts) then the correct versions are installed automatically.

## Build types

There are various build types:

| **Build Type**         | **Purpose**                                                                  | **Deployment Path**                          | **Use Case**                                                                                                                                                            |
| ---------------------- | ---------------------------------------------------------------------------- | -------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **GX Device Build**    | Runs directly on GX devices (e.g., Cerbo GX, Ekrano GX) with a local display | `/opt/victronenergy/gui-v2` on the GX device | For devices with attached touchscreens like GX Touch 50 or GX Touch 70                                                                                                  |
| **WebAssembly (WASM)** | Runs in a web browser, hosted on the GX device or VRM server                 | `/var/www/venus/gui-v2` on the GX device     | Access the GUI remotely via a browser, with data fetched over MQTT                                                                                                      |
| **Desktop**            | Runs on a desktop (Linux, Windows, macOS)                                    | Somewhere on your local computer             | For development/testing purposes, it can get data over MQTT connection to a broker running on a GX device on the local LAN, or it can use a data simulator or mock mode |

## Build options

There are variuous build options:

-   [Building using the build scripts](#building-using-the-build-scripts)

    -   [Requirements to run the scripts](#requirements-to-run-the-scripts)
    -   [Requirements to build the binaries](#requirements-to-build-the-binaries)
    -   [Building to run on a GX device](#building-to-run-on-a-gx-device)
    -   [Building to run in browser (WebAssembly/WASM)](#building-to-run-in-browser-webassemblywasm)

-   [Building manually](#building-manually)
    -   [Building to run on a GX device](#building-to-run-on-a-gx-device-1)
    -   [Building to run in browser (WebAssembly/WASM)](#building-to-run-in-browser-webassemblywasm-1)
    -   [Building to run on desktop](#building-to-run-on-desktop)

## Building using the build scripts

In the repository you can find scripts that help you to install the requirements and build the GUI. To upload the new files, you need [root access](https://www.victronenergy.com/live/ccgx:root_access) to your GX device.

### Requirements to run the scripts

To use the build scripts located in the project [`scripts` folder](https://github.com/victronenergy/gui-v2/tree/main/scripts), ensure you have the following requirements met:

-   **Ubuntu 24.x**: Native support.
-   **Windows**: Use [WSL](https://learn.microsoft.com/windows/wsl/install) to run the scripts in an Ubuntu environment.
-   **macOS**: Use [Lima](https://lima-vm.io/docs/installation/) to create an Ubuntu container.

⚠️ **NOTE**: The `build-wasm-install-requirements.sh` script is currently **not supported** on macOS with ARM CPUs due to Qt licensing restrictions. This issue will be resolved with Qt version `>= 6.7.0`. For now, you can manually install the required dependencies.

### Requirements to build the binaries

After opening an Ubuntu shell and navigating to the `gui-v2` folder, install the required dependencies for the desired build type:

-   For GX device builds:
    ```bash
    ./scripts/build-gx-install-requirements.sh
    ```
-   For WebAssembly (WASM) builds:
    ```bash
    ./scripts/build-wasm-install-requirements.sh
    ```

💡 **TIP**: Re-run the appropriate script if the Venus OS version changes or if the Qt and/or emscripten versions are updated.

### Building to run on a GX device

1. Run the following command in the `gui-v2` directory:

    **Build only**

    ```bash
    ./scripts/build-gx.sh
    ```

    **Build and automatically upload to one or more GX devices**

    It is possible to automatically upload the necessary files to one or more GX devices after building by using the `-H` or `--host` parameter. This parameter should be followed by a comma-separated list of hostnames and/or IP addresses. If you use this option, you can skip the manual deployment step (step 2).

    When this option is used, the script performs the following steps:

    - SSH Key Check: The script checks if an SSH key is already present on your system. If no SSH key is found, it will generate a new one.

    - SSH Connection Test: The script attempts to connect to the GX device using the SSH key. If the connection fails, it will upload the SSH key to the GX device. During this step, you will need to enter the [root password](https://www.victronenergy.com/live/ccgx:root_access#root_access) of the GX device once.

    This process ensures that the necessary files are uploaded to the GX device automatically and securely, simplifying the deployment process.

    ```bash
    ./scripts/build-gx.sh -H <hostname-or-ip-of-gx-devices-separated-by-comma>
    ```

    This creates a `build-gx` folder in the project root which contains all build files and a `build-gx_files_to_copy` folder containing all necessary files for the GX device.

2. Deploy the files to the GX device:

    - Make the filesystem writable:
        ```bash
        /opt/victronenergy/swupdate-scripts/remount-rw.sh
        ```
    - Stop the running GUIv2 service:
        ```bash
        svc -d /service/start-gui
        ```
    - Copy the files to `/opt/victronenergy/gui-v2` on the GX device, overwriting the existing files.
    - Start the GUIv2 service:
        ```bash
        svc -u /service/start-gui
        ```

3. If the GUI does not start or a page does not load, check the logs:
    ```bash
    tail -F -n +1 /var/log/start-gui/current | tai64nlocal
    ```
    Press `CTRL + C` to exit.

💡 **TIP**: If you are only changing QML files, you can directly change them on the GX device and restart the service, without the need to build the GUI again. It's still recommended to build and upload all the files at least once, to have the same base for the GX and WASM build.

### Building to run in browser (WebAssembly/WASM)

1. Run the following command in the `gui-v2` directory:

    **Build only**

    ```bash
    ./scripts/build-wasm.sh
    ```

    **Build and automatically upload to one or more GX devices**

    It is possible to automatically upload the necessary files to one or more GX devices after building by using the `-H` or `--host` parameter. This parameter should be followed by a comma-separated list of hostnames and/or IP addresses. If you use this option, you can skip the manual deployment step (step 2 & step 3).

    When this option is used, the script performs the following steps:

    - SSH Key Check: The script checks if an SSH key is already present on your system. If no SSH key is found, it will generate a new one.

    - SSH Connection Test: The script attempts to connect to the GX device using the SSH key. If the connection fails, it will upload the SSH key to the GX device. During this step, you will need to enter the [root password](https://www.victronenergy.com/live/ccgx:root_access#root_access) of the GX device once.

    This process ensures that the necessary files are uploaded to the GX device automatically and securely, simplifying the deployment process.

    ```bash
    ./scripts/build-wasm.sh -H <hostname-or-ip-of-gx-devices-separated-by-comma>
    ```

    This creates a `build-wasm` folder in the project root which contains all build files and a `build-wasm_files_to_copy` folder containing all necessary files for the GX device.

2. Deploy the files to the GX device:

    - Make the filesystem writable:
        ```bash
        /opt/victronenergy/swupdate-scripts/remount-rw.sh
        ```
    - Copy the files to `/var/www/venus/gui-v2` on the GX device, overwriting the existing files.

3. To see the changes via the VRM portal Remote Console, restart the `vrmlogger` service:

    ```bash
    svc -t /service/vrmlogger
    ```

    Alternatively, reboot the GX device.

4. If the GUI does not start or a page does not load, open the development tools of your browser and check the console.

## Building manually

You have to install, patch and configure the requirements manually.

### Building to run on a GX device

This section contains information on how to build `gui-v2` as an ARM executable to run on a GX device.

It gets easily outdated and therefore you will have to replace references to Venus OS beta versions to the latest available one.

#### Requirements

1. Your computer must have the Venus OS SDK installed. Note that that SDK is only available for hosts running Linux, either bare metal, as VM or container and requires an AMD/Intel (x86) processor. So for example using a Apple M2 for building it is not going to work. To install that SDK, [see the Venus OS SDK instructions](https://github.com/victronenergy/venus/wiki/howto-install-and-use-the-sdk). Make sure to use the most recent SDK. This also ensures that the Qt version used for building gui-v2 is the same as the version we use, and the same as on the GX.
2. SSH access onto GX device, see [root access](https://www.victronenergy.com/live/ccgx:root_access).
3. A GX device with recent firmware version, instructions [here](https://github.com/victronenergy/gui-v2/wiki/Updating-the-firmware-on-the-CerboGX).

To build the GUI-v2 for a GX device, ensure the following requirements are met:

1. **Venus OS SDK**:

    - Your computer must have the Venus OS SDK installed.
    - The SDK is only available for Linux hosts (bare metal, VM, or container) with an AMD/Intel (x86) processor.
    - **Note**: Apple M2 processors are not supported for building.
    - To install the SDK, follow the [Venus OS SDK instructions](https://github.com/victronenergy/venus/wiki/howto-install-and-use-the-sdk).
    - Use the most recent SDK to ensure compatibility with the Qt version used for building GUI-v2 and the GX device.

2. **SSH Access**:

    - Ensure you have SSH access to the GX device. See [root access instructions](https://www.victronenergy.com/live/ccgx:root_access).

3. **GX Device Firmware**:
    - The GX device must have a recent firmware version. Follow the instructions [here](https://github.com/victronenergy/gui-v2/wiki/Updating-the-firmware-on-the-CerboGX) to update the firmware.

#### Build

Once you have installed the SDK, you can use it to build gui-v2 for GX devices:

```bash
# source the sdk env and build
. /opt/venus/current/environment-setup-cortexa8hf-neon-ve-linux-gnueabi
cd ~/gui-v2 # or wherever your code repository is
git checkout -b main origin/main
git submodule update --init
mkdir build-gx
cd build-gx
cmake -DCMAKE_BUILD_TYPE=MinSizeRel ../
cmake --build . --config MinSizeRel
```

The above instructions should have built `venus-gui-v2` executable under `~/gui-v2/build/bin` directory.
You can `scp` that executable to the device and run it directly.

Stop the gui before you upload it, else some files are locked:

```bash
svc -d /service/start-gui
```

Upload the files:

```bash
scp bin/venus-gui-v2 root@cerbogx:~/
ssh root@cerbogx
./venus-gui-v2
```

Normally, venus-gui-v2 is installed to `/opt/victronenergy/gui-v2/` on device.

Start the gui again:

```bash
svc -u /service/start-gui
```

### Building to run in browser (WebAssembly/WASM)

This section contains information on how to build `gui-v2` as a WASM executable to run within a web browser. There are four options:

1. Building for WebAssembly on Linux computer
2. Building for WebAssembly on Windows computer
3. Building for WebAssembly on Mac OS X computer
4. Building for WebAssembly via GitHub Actions (CI)

Finally, this chapter contains two sections explaining how to install it on the GX device as well as on VRM:

1. Patch and pack the WebAssembly files
2. Installing the WebAssembly artifacts to GX device

Note that the WASM blob will either be served directly by the CerboGX on local LAN, or by VRM over the internet.  In the latter case, some specific semantics apply (for internal developers, see: https://github.com/victronenergy/venus-private/wiki/gui-v2-WASM-and-VRM) but should be seamless for clients.

#### Use the correct Qt and emscriptem versions

Now and then we switch to newer versions of those. And then updating this wiki page is easily forgotten. Hence, before doing all the installing and building of the toolchain, first check what versions we use at the moment by checking the versions used in [our wasm ci workflow](https://github.com/victronenergy/gui-v2/blob/main/.github/workflows/build-wasm.yml).

#### Building for WebAssembly on Linux computer

This section contains information about how to build `gui-v2` using a similar environment as is used to build official releases.
The canonical build steps can be found in the GitHub Action script: [`build-wasm.yml`](https://github.com/victronenergy/gui-v2/blob/main/.github/workflows/build-wasm.yml).

Installation instructions are using [aqt](https://aqtinstall.readthedocs.io/en/latest/getting_started.html) for installing Qt. Of course it is also possible to install all using the normal Maintenance tool, here `aqt` is used because it is more suitable for automated installs.

##### Installing dependencies

Starting with a recent Ubuntu linux distribution:

```bash
sudo apt-get install -y g++ build-essential mesa-common-dev libssl-dev \
                        wget lsb libgl1-mesa-dev libxkbcommon-x11-0 libpulse-dev p7zip-full \
                        ninja-build dos2unix
```

As mentioned `aqt` is needed in order to follow the rest of the instructions:

```bash
pip install aqtinstall
```

The command `yq` is needed for running the later mentioned `qt-fixes.sh` script:

```bash
sudo snap install yq
```

##### Setting variables

Notice that the versions and install directory are set using environment variables. Make sure to source these first before copy/pasting the rest of the instructions. Check also the currently used versions [here](https://github.com/victronenergy/gui-v2/blob/main/scripts/.env):

```bash
export EMSCRIPTEN=3.1.37
export QT_VERSION=6.6.3
export OUTPUTDIR=/opt/venus/build-gx-hostedtoolcache
```

##### Install Qt for desktop

```bash
aqt install-qt linux desktop ${QT_VERSION} gcc_64 -m qtwebsockets qt5compat qtshadertools --outputdir ${OUTPUTDIR}/Qt
```

This install is needed for building QtMQTT later on.

##### Install Qt for WebAssembly

```bash
aqt install-qt linux desktop ${QT_VERSION} wasm_singlethread -m qtwebsockets qt5compat qtshadertools --outputdir ${OUTPUTDIR}/Qt
```

##### Install Qt tools

```bash
aqt install-tool linux desktop tools_cmake --outputdir ${OUTPUTDIR}/Qt
```

##### Patching

If you've used the Maintenance tool for installation so far, this might not be needed. The aqt install however does miss some needed settings. It lacks some executable bits and has some paths wrong. On the Github Action side, the `qt-fixes.sh` shell script takes
care of this. _If_ you have used the same `OUTPUTDIR` (`/opt/venus/build-gx-hostedtoolcache`) _and_ you have `yq` installed, you can run the script: `./.github/patches/qt-fixes.sh` to do these patches for you. Otherwise please check the script and do these patches manually.

##### Install emscripten

```bash
cd ${OUTPUTDIR}
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk
./emsdk install ${EMSCRIPTEN}
./emsdk activate ${EMSCRIPTEN}
```

##### Build and install QtMQTT

```bash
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

##### Build the wasm files

Finally, we are ready to actually build gui-v2 as a WASM executable (note that ${QTDIR} should have been exporting previously, see above):

```bash
git clone https://github.com/victronenergy/gui-v2.git
cd gui-v2
git submodule update --init
mkdir build-wasm
cd build-wasm
${QTDIR}/bin/qt-cmake -DCMAKE_BUILD_TYPE=MinSizeRel ..
cmake --build .
```

The build artifacts then need to be processed as per the "Patch and pack" instructions [below](#patch-and-pack-the-webassembly-files) before they can be [installed to GX device](#installing-the-webassembly-artifacts-to-GX-device).

#### Building for WebAssembly on Windows computer

First, install emscripten of the appropriate version (for Qt 6.6.3, `emsdk install 3.1.37; emsdk activate 3.1.37`).
Second, install Qt For WebAssembly 6.6.3 via the Qt Maintenance Tool.
Then, build and install the QtMqtt module manually (as a binary build isn't offered in the maintenance tool yet):

```batch
git clone https://github.com/qt/qtmqtt.git
cd qtmqtt
git checkout 6.6.3
mkdir build && cd build
CALL "C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvarsall.bat" amd64
C:\Development\emscripten\emsdk\emsdk_env.bat
set PATH=C:\Development\Qt\Tools\CMake_64\bin;%PATH%
C:\Development\Qt\6.6.3\wasm_singlethread\bin\qt-configure-module.bat ..
C:\Development\Qt\Tools\CMake_64\bin\cmake.exe --build .
C:\Development\Qt\Tools\CMake_64\bin\cmake.exe --install . --verbose
```

Note that the vcvarsall.bat path may differ depending on which version of VS you have installed, e.g.:
`CALL "C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvarsall.bat" amd64`

Note:

-   Building qtmqtt 6.6.3 for wasm_singlethread on Windows 11 seems to have a couple of quirks.
-   First, need to edit `~/Qt/6.6.3/wasm_singlethread/lib/cmake/Qt6BuildInternals/QtBuildInternalsExtra.cmake` to ensure that the Qt paths are properly escaped (e.g. `C:\\Development\\Qt\\6.6.3\\wasm_singlethread` instead of `C:\Development\Qt\6.6.3\wasm_singlethread`
-   Second, need to specify an install prefix manually (e.g. `C:\Development\Qt\Tools\CMake_64\bin\cmake.exe --install . --prefix "C:\\Development\\Qt\\6.6.3\\wasm_singlethread" --verbose` for the final step).
-   See https://github.com/victronenergy/gui-v2/issues/441#issuecomment-1681609453 for full instructions.

Once you have installed and built QtMqtt for Qt For WebAssembly, you can build gui-v2 as per normal using QtCreator.

The build artifacts then need to be processed as per the "Patch and pack" instructions [below](#patch-and-pack-the-webassembly-files) before they can be [installed to GX device](#installing-the-webassembly-artifacts-to-GX-device).

##### Testing the WebAssembly build from computer

The WebAssembly application needs to be served by a webserver.

The CerboGX has its own nginx HTTP server, and by default serves the content from `/var/www/venus/gui-v2` to the path `http://<ip_address>/gui-v2/`, which is why we [install WebAssembly artifacts to GX device](#installing-the-artifacts-to-GX-device).

However, on desktop, you can serve it with emrun or another local webserver:

```batch
C:\Development\emscripten\emsdk\python\3.9.2-1_64bit\python.exe \
  C:/Development/emscripten/emsdk/upstream/emscripten/emrun.py \
    --browser chrome --port 30000 --no_emrun_detect
    --serve_after_close C:/build-wasm/artifacts/wasm/index.html
```

Note: any simple web server should suffice, if you don't have emrun.

Also note that the WebAssembly build will try to connect to the localhost by default. When serving the build from your host machine rather than the GX device, you will need to tell it to connect to a GX device on your network, by adding `?mqtt=ws://gx.device.ip.address:9001` to the url.

#### Building for WebAssembly on Mac OS X computer

First, install emscripten of the appropriate version (for Qt 6.6.3, `emsdk install 3.1.37; emsdk activate 3.1.37`).
Second, install Qt For WebAssembly 6.6.3 via the Qt Maintenance Tool.
Then, build and install the QtMqtt module manually (as a binary build isn't offered in the maintenance tool yet):

NOTE: when building for WebAssembly, run `source /path/to/emsdk_env.sh` before building to ensure that the emscripten toolchain is found, and use the `qt-cmake` and `--prefix` for Qt For WebAssembly (e.g. `~/Qt6/6.6.3/wasm_singlethread`) instead of the desktop Qt.

```sh
# assumes Qt For WebAssembly 6.6.3 is installed under ~/Qt6/6.6.3/wasm_singlethread
cd ~/Qt6/
git clone https://github.com/qt/qtmqtt.git
cd qtmqtt
git checkout 6.6.3
cd ~/Qt6/
mkdir -p build-qtmqtt

# assumes you have installed emscripten to ~/emscripten/emsdk
source ~/emcripten/emsdk/emsdk_env.sh
cd ~/Qt6/build-qtmqtt
~/Qt6/6.6.3/wasm_singlethread/bin/qt-cmake ~/Qt6/qtmqtt
cmake --build .
cmake --install . --prefix ~/Qt6/6.6.3/wasm_singlethread --verbose
```

After building and installing the QtMqtt module as above, you can now build gui-v2 for WebAssembly, either using QtCreator, or via the following steps:

```sh
git clone https://github.com/victronenergy/gui-v2.git
cd gui-v2
git submodule update --init
mkdir build
cd build/
~/Qt6/6.6.3/wasm_singlethread/bin/qt-cmake -DCMAKE_BUILD_TYPE=MinSizeRel ../
/opt/Qt/Tools/CMake/bin/cmake --build .
```

The build artifacts then need to be processed as per the "Patch and pack" instructions [below](#patch-and-pack-the-webassembly-files) before they can be [installed to GX device](#installing-the-webassembly-artifacts-to-GX-device).

#### Building for WebAssembly via GitHub Actions

If you do not wish to set up a WebAssembly build environment on your own system, you may instead use GitHub Actions to build gui-v2.

To do this, trigger the GitHub [action](https://github.com/victronenergy/gui-v2/blob/main/.github/workflows/build-wasm.yml) for gui-v2 (this will happen automatically for all branches and tags in the canonical gui-v2 repository) and once it completes it will become visible under the [Actions](https://github.com/victronenergy/gui-v2/actions) list. You can click on the completed action to see its details, including its Artifacts (which should include a zip file which contains pre-patched and packed artifacts, ready for installation to the GX device).

To repeat: if building gui-v2 for WebAssembly via GitHub Actions, there is no need to perform the "Patch and pack" instructions [below](#patch-and-pack-the-webassembly-files); you should instead proceed directly to the [installation steps](#installing-the-webassembly-artifacts-to-GX-device).

#### Patch and pack the WebAssembly files

Unless you use the CI system / GitHub Actions to build for WebAssembly, then regardless of which host you used to build the WebAssembly artifacts the important files need to be preprocessed before they are ready to be scp'd to the device.

The following script can be used for this purpose:

```sh
#!/bin/sh

# run this after cd build-wasm directory.
# artifacts will be under ./artifacts/wasm
# ready for scp to device.

mkdir -p artifacts/wasm
cp venus-gui-v2.html venus-gui-v2.js venus-gui-v2.wasm qtloader.js victronenergy.svg victronenergy-light.svg mockup.svg artifacts/wasm/
mv artifacts/wasm/venus-gui-v2.html artifacts/wasm/index.html
grep -q -E '^var createQtAppInstance' artifacts/wasm/venus-gui-v2.js
sed -i "s%^var \(createQtAppInstance\)%window.\1%" artifacts/wasm/venus-gui-v2.js
cp ../gui-v2/.github/patches/Makefile artifacts/wasm/
cp ../gui-v2/LICENSE.txt artifacts/wasm/
cd artifacts/wasm/
gzip -k -9 venus-gui-v2.wasm
sha256sum venus-gui-v2.wasm > venus-gui-v2.wasm.sha256
```

#### Installing the WebAssembly artifacts to GX device

Once the WebAssembly build artifacts are ready, they can be installed to the device:

```sh
cd ~/gui-v2/build-wasm/artifacts/wasm
make
scp LICENSE.txt index.html qtloader.js venus-gui-v2.js venus-gui-v2.wasm.gz venus-gui-v2.wasm.sha256 victronenergy.svg victronenergy-light.svg mockup.svg root@cerbogx:/var/www/venus/gui-v2/
```

Note: you might need to make the filesystem writable first, via running `# /opt/victronenergy/swupdate-scripts/resize2fs.sh` on device.

Now reboot the GX device, and wait 10 minutes. VRM should be notified of the change to the gui-v2 version, so that it can be launched from VRM.
You may now launch gui-v2 either from your Local LAN (by browsing to `https://gx.device.ip.address/gui-v2/`) or from VRM (by clicking the `gui-v2` button when logged into the VRM website and viewing the relevant installation).

### Building to run on desktop

This section contains information on how to build gui-v2 as a desktop executable on either Windows, Mac OS X, or Linux.

This is mostly for development/testing purposes, as desktop builds are not a supported target. It can be useful for developers as desktop builds still have access to the `--mock` backend, or unsecured MQTT broker backend via `--mqtt gx.device.ip.address` argument.

#### Use the correct Qt version

When building Venus OS, a specific version of Qt is used (currently Qt 6.6.2, but this can change without this wiki being updated). Before attempting the instructions below, check if the mentioned versions are outdated (either by: logging into a GX device using SSH and checking `ls /usr/lib | grep Qt6`; OR by checking this file: https://github.com/victronenergy/venus/blob/master/configs/scarthgap/repos.conf#L5).

Note that Scarthgap is also a version (in this case, of OpenEmbedded), and in the future that will updated, so instructions which include a path with Scarthgap in it may also be outdated in future.

#### Building for Windows Desktop

First, install Qt 6.6.2 including Qt Shader Tools and also (from Additional Libraries) Qt WebSockets, using the Qt Maintenance Tool.
Second, build and install QtMqtt manually:

```batch
git clone https://github.com/qt/qtmqtt.git
cd qtmqtt
git checkout 6.6.2
mkdir build && cd build
CALL "C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Auxiliary\Build\vcvarsall.bat" amd64
C:\Development\Qt\6.6.2\msvc2019_64\bin\qt-configure-module.bat ..
C:\Development\Qt\Tools\CMake_64\bin\cmake.exe --build .
C:\Development\Qt\Tools\CMake_64\bin\cmake.exe --install . --verbose
```

Note: for debug builds, add `--config Debug` to the last two cmake commands.

Finally, you can build gui-v2 using QtCreator.

You can run gui-v2 with the `--mock` argument to test with the mock backend.

#### Building for Linux / Mac OS X Desktop

(This is what the Venus OS team members usually use: mac and linux.)

First, install Qt 6.6.2 including Qt Shader Tools and also (from Additional Libraries) Qt WebSockets, using the Qt Maintenance Tool.
Second, build and install QtMqtt manually:

```sh
cd ~/Qt6/
git clone https://github.com/qt/qtmqtt.git
cd qtmqtt
git checkout 6.6.2
cd ~/Qt6/
mkdir -p build-qtmqtt
cd ~/Qt6/build-qtmqtt
~/Qt6/6.6.2/macos/bin/qt-cmake ~/Qt6/qtmqtt # or g++ instead of macos
cmake --build .
cmake --install . --prefix ~/Qt6/6.6.2/macos --verbose  # or g++ instead of macos
```

Finally, you can build gui-v2 using QtCreator, or via the following steps:

```sh
git clone https://github.com/victronenergy/gui-v2.git
cd gui-v2
git submodule update --init
mkdir build
cd build/
~/Qt6/6.6.2/macos/bin/qt-cmake -DCMAKE_BUILD_TYPE=MinSizeRel ../
cmake --build .
```

You can run gui-v2 with the `--mock` argument to test with the mock backend. (On Mac OS X, this is via: `open bin/venus-gui-v2.app --args --mock`.)

On Mac OS X, you may need to manually set the Qt6_DIR environment variable via `export Qt6_DIR=/Users/username/Qt/6.6.3/macos/lib/cmake/Qt6/` if the above instructions do not work (typically: if you are using cmake from ~/Qt/Tools/CMake/bin rather than via the version-specific qt-cmake wrapper).

For troubleshooting, read these issues of others that went through this before you:

-   [Wasm build not working on Mac OS](https://github.com/victronenergy/gui-v2/issues/492)
-   [Failing to build gui-v2 on macOS](https://github.com/victronenergy/gui-v2/issues/1389)