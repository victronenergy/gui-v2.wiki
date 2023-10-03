1. you need to build qt for the host first, i.e. configure, make, make install. 
2. dmcinnes@dmcinnes-System-Product-Name:/mnt/md0/git/qt6/qt6-wasm-build$ Qt6HostInfo_DIR=/usr/local/Qt-6.5.3/lib/cmake/Qt6HostInfo/ CMAKE_PREFIX_PATH=/usr/local/Qt-6.5.3/lib/ QT_HOST_PATH=/usr/local/Qt-6.5.3/ ../configure -platform wasm-emscripten
3. dmcinnes@dmcinnes-System-Product-Name:/mnt/md0/git/qt6/qt6-wasm-build$ cmake --build . --parallel
4. dmcinnes@dmcinnes-System-Product-Name:/mnt/md0/git/qt6/qt6-wasm-build$ sudo /opt/cmake-3.27.4-linux-x86_64/bin/cmake --install .

