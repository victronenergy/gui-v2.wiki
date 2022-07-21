## How to build on linux
- The doco says to use Qt5.13.0, I used 5.13.2 without any issues.
- Warning - this build script calls 'make -j' (i.e. unlimited build threads) which may crash your machine. Edit the script with a sensible '-j8' value if you are worried.
> The README says there are 2 ways to build:
* you can just open 'victronconnect.pro' with qtcreator and build.
* you can run the relevant 'build_release' script, to do a proper release.

`dmcinnes@dmcinnes-System-Product-Name:~/git/victron/victronconnect$ ./build_release_for_linux.sh `
`dmcinnes@dmcinnes-System-Product-Name:~/git/victron/victronconnect$ cd ./build/linux/VictronConnect.AppDir/`
`dmcinnes@dmcinnes-System-Product-Name:~/git/victron/victronconnect/build/linux/VictronConnect.AppDir$ chmod a+x AppRun `
`dmcinnes@dmcinnes-System-Product-Name:~/git/victron/victronconnect/build/linux/VictronConnect.AppDir$ ./AppRun `

## Qt dependencies
`dmcinnes@dmcinnes-System-Product-Name:~/git/victron/victronconnect$ ldd build/linux/VictronConnect | grep -i qt`
	`libQt5BluetoothLocal.so.5 => not found`
	`libQt5Quick.so.5 => /opt/Qt5.13.2/5.13.2/gcc_64/lib/libQt5Quick.so.5 (0x00007f0a892df000)`
	`libQt5Charts.so.5 => /opt/Qt5.13.2/5.13.2/gcc_64/lib/libQt5Charts.so.5 (0x00007f0a88f23000)`
	`libQt5Widgets.so.5 => /opt/Qt5.13.2/5.13.2/gcc_64/lib/libQt5Widgets.so.5 (0x00007f0a886ce000)`
	`libQt5Gui.so.5 => /opt/Qt5.13.2/5.13.2/gcc_64/lib/libQt5Gui.so.5 (0x00007f0a87e82000)`
	`libQt5SerialPort.so.5 => /opt/Qt5.13.2/5.13.2/gcc_64/lib/libQt5SerialPort.so.5 (0x00007f0a87c69000)`
	`libQt5Qml.so.5 => /opt/Qt5.13.2/5.13.2/gcc_64/lib/libQt5Qml.so.5 (0x00007f0a875c8000)`
	`libQt5Network.so.5 => /opt/Qt5.13.2/5.13.2/gcc_64/lib/libQt5Network.so.5 (0x00007f0a87218000)`
	`libQt5Xml.so.5 => /opt/Qt5.13.2/5.13.2/gcc_64/lib/libQt5Xml.so.5 (0x00007f0a86fdc000)`
	`libQt5Sql.so.5 => /opt/Qt5.13.2/5.13.2/gcc_64/lib/libQt5Sql.so.5 (0x00007f0a86d94000)`
	`libQt5Core.so.5 => /opt/Qt5.13.2/5.13.2/gcc_64/lib/libQt5Core.so.5 (0x00007f0a865e4000)`
	`libicui18n.so.56 => /opt/Qt5.13.2/5.13.2/gcc_64/lib/libicui18n.so.56 (0x00007f0a85b4e000)`
	`libicuuc.so.56 => /opt/Qt5.13.2/5.13.2/gcc_64/lib/libicuuc.so.56 (0x00007f0a85796000)`
	`libicudata.so.56 => /opt/Qt5.13.2/5.13.2/gcc_64/lib/libicudata.so.56 (0x00007f0a83db3000)`
`dmcinnes@dmcinnes-System-Product-Name:~/git/victron/victronconnect$ `


## Non-qt dependencies
* QuaZip  - Qt/C++ wrapper for Minizip. Preliminary Qt 6 support is available as well, but not tested at all.


## Patches
Victron have made many patches / modifications to qtconnectivity
`diff /opt/Qt5.13.2/5.13.2/Src/qtconnectivity/src/bluetooth/ ext/qtconnectivity/src/bluetooth/`
[diff.txt](https://github.com/victronenergy/gui-v2/files/9117036/diff.txt)


## TODO:
- PlatformHelper::getMajorOsVersion() is broken for windows.
