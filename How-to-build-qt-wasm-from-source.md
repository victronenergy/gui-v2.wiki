### Host build
You need to build qt for the host first i.e. configure, make, make install. 
   - I checked out the qt source with git, following the instructions at: https://wiki.qt.io/Building_Qt_6_from_Git.
   - There were a bunch of packages missing from my build pc that are needed to build qt. 
   - I had to do this: `sudo apt install gperf libcups2-dev libxkbcommon-dev libnss3-dev libdrm-dev`

`dmcinnes@dmcinnes-System-Product-Name:/mnt/md0/git$ git clone git://code.qt.io/qt/qt5.git qt6`

`dmcinnes@dmcinnes-System-Product-Name:/mnt/md0/git$ cd qt6/`

`dmcinnes@dmcinnes-System-Product-Name:/mnt/md0/git/qt6$ git checkout v6.5.3`

`dmcinnes@dmcinnes-System-Product-Name:/mnt/md0/git$ perl init-repository`

`dmcinnes@dmcinnes-System-Product-Name:/mnt/md0/git/qt6$ mkdir qt6-build`

`dmcinnes@dmcinnes-System-Product-Name:/mnt/md0/git/qt6$ cd qt6-build/`

`dmcinnes@dmcinnes-System-Product-Name:/mnt/md0/git/qt6$ ../configure`

`dmcinnes@dmcinnes-System-Product-Name:/mnt/md0/git/qt6$ cmake --build . --parallel`

`dmcinnes@dmcinnes-System-Product-Name:/mnt/md0/git/qt6$ sudo /opt/cmake-3.27.4-linux-x86_64/bin/cmake --install .`

On ubuntu, this installs qt to: /usr/local/Qt-6.5.3/, which is handy as it doesn't clash with the qt MaintenanceTool's installations, which go to /opt/Qt/6.5.3.

### Patch
To fix the keyboard issue, apply this patch: https://code.qt.io/cgit/qt/qtbase.git/commit/?h=6.5&id=110286341a0a745aa505a10cd39eb56148e53d9f
### wasm build

`dmcinnes@dmcinnes-System-Product-Name:/mnt/md0/git/qt6/$ mkdir qt6-wasm-build`

`dmcinnes@dmcinnes-System-Product-Name:/mnt/md0/git/qt6/$ cd qt6-wasm-build`

`dmcinnes@dmcinnes-System-Product-Name:/mnt/md0/git/qt6/qt6-wasm-build$ CMAKE_PREFIX_PATH=/usr/local/Qt-6.5.3/lib/ QT_HOST_PATH=/usr/local/Qt-6.5.3/ ../configure -platform wasm-emscripten`

`dmcinnes@dmcinnes-System-Product-Name:/mnt/md0/git/qt6/qt6-wasm-build$ cmake --build . --parallel`

`dmcinnes@dmcinnes-System-Product-Name:/mnt/md0/git/qt6/qt6-wasm-build$ sudo /opt/cmake-3.27.4-linux-x86_64/bin/cmake --install .`

