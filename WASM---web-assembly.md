## Overview
1) the C++ code in gui-v2 is compiled into webassembly+javascript.
2) you load that webassembly+javascript application in your web-browser on the desktop
3) that application will use a websocket to connect to the MQTT broker on the cerbo


## To build
    - install emscripten SDK as documented in Qt For WebAssembly docs https://doc.qt.io/qt-6/wasm.html
    - install Qt 6.2.4 with Qt For WebAssembly support
      Note: Qt 6.2.2 suffers from QTBUG-98764 Flickable issue
    - reboot machine
    - run QtCreator, configure for WebAssembly target, release build

    
## To deploy
    - place the following files in a separate directory:
      qtloader.js
      qtlogo.svg
      venus-gui-v2.cbp
      venus-gui-v2.html
      venus-gui-v2.js
      venus-gui-v2.wasm
    
    To run:
    - C:\Development\emscripten\emsdk\python\3.9.2-1_64bit\python.exe \
      C:/Development/emscripten/emsdk/upstream/emscripten/emrun.py \
        --browser chrome --port 30000 --no_emrun_detect
        --serve_after_close C:/path/to/deployment/dir/venus-gui-v2.html

### Linux
(I can't build from qt creator for some reason, probably my project build settings are wrong)
```
dmcinnes@dmcinnes-System-Product-Name:~/git/victron/gui-v2/wasm$ . ~/git/emsdk/emsdk_env.sh
dmcinnes@dmcinnes-System-Product-Name:~/git/victron/gui-v2/wasm$ /opt/Qt/Tools/CMake/bin/cmake ../ -DCMAKE_PREFIX_PATH:PATH=/opt/Qt/6.2.4/wasm_32 -DCMAKE_TOOLCHAIN_FILE:FILEPATH=/opt/Qt/6.2.4/wasm_32/lib/cmake/Qt6/qt.toolchain.cmake
dmcinnes@dmcinnes-System-Product-Name:~/git/victron/gui-v2/wasm$ make -j

dmcinnes@dmcinnes-System-Product-Name:~/git/victron/gui-v2/wasm$ ./cpython/python ~/git/emsdk/upstream/emscripten/emrun.py --browser chrome --port 30000 --no_emrun_detect --serve_after_close ./venus-gui-v2.html ? mqtt=ws://10.0.0.4:9001/
```
