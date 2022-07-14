`dmcinnes@dmcinnes-System-Product-Name:~/git/victron/victronconnect$ ./build/linux/VictronConnect`
`./build/linux/VictronConnect: error while loading shared libraries: libQt5BluetoothLocal.so.5: cannot open shared object file: No such file or directory`


`dmcinnes@dmcinnes-System-Product-Name:~/git/victron/victronconnect$ ldd ./build/linux/VictronConnect`
	`linux-vdso.so.1 (0x00007ffd99be4000)`
	`libz.so.1 => /lib/x86_64-linux-gnu/libz.so.1 (0x00007f24215a5000)`
	`libQt5BluetoothLocal.so.5 => not found`
	`libve_qitems_x86_64.so.1 => not found`
	`libvebusupdater_x86_64.so.1 => not found`
	`libvebus_x86_64.so.1 => not found`
	`libQt5Quick.so.5 => /opt/Qt5.13.2/5.13.2/gcc_64/lib/libQt5Quick.so.5 (0x00007f2420efe000)`
	`libQt5Charts.so.5 => /opt/Qt5.13.2/5.13.2/gcc_64/lib/libQt5Charts.so.5 (0x00007f2420b42000)`
	`libQt5Widgets.so.5 => /opt/Qt5.13.2/5.13.2/gcc_64/lib/libQt5Widgets.so.5 (0x00007f24202ed000)`
	`libQt5Gui.so.5 => /opt/Qt5.13.2/5.13.2/gcc_64/lib/libQt5Gui.so.5 (0x00007f241faa1000)`
	`libQt5SerialPort.so.5 => /opt/Qt5.13.2/5.13.2/gcc_64/lib/libQt5SerialPort.so.5 (0x00007f241f888000)`
	`libQt5Qml.so.5 => /opt/Qt5.13.2/5.13.2/gcc_64/lib/libQt5Qml.so.5 (0x00007f241f1e7000)`
	`libQt5Network.so.5 => /opt/Qt5.13.2/5.13.2/gcc_64/lib/libQt5Network.so.5 (0x00007f241ee37000)`
	`libQt5Xml.so.5 => /opt/Qt5.13.2/5.13.2/gcc_64/lib/libQt5Xml.so.5 (0x00007f241ebfb000)`
	`libQt5Sql.so.5 => /opt/Qt5.13.2/5.13.2/gcc_64/lib/libQt5Sql.so.5 (0x00007f241e9b3000)`
	`libQt5Core.so.5 => /opt/Qt5.13.2/5.13.2/gcc_64/lib/libQt5Core.so.5 (0x00007f241e203000)`
	`libpthread.so.0 => /lib/x86_64-linux-gnu/libpthread.so.0 (0x00007f241e1e0000)`
	`libstdc++.so.6 => /lib/x86_64-linux-gnu/libstdc++.so.6 (0x00007f241dffe000)`
	`libm.so.6 => /lib/x86_64-linux-gnu/libm.so.6 (0x00007f241deaf000)`
	`libgcc_s.so.1 => /lib/x86_64-linux-gnu/libgcc_s.so.1 (0x00007f241de92000)`
	`libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f241dca0000)`
	`/lib64/ld-linux-x86-64.so.2 (0x00007f2424176000)`
	`libGL.so.1 => /lib/x86_64-linux-gnu/libGL.so.1 (0x00007f241dc18000)`
	`librt.so.1 => /lib/x86_64-linux-gnu/librt.so.1 (0x00007f241dc0e000)`
	`libdl.so.2 => /lib/x86_64-linux-gnu/libdl.so.2 (0x00007f241dc08000)`
	`libicui18n.so.56 => /opt/Qt5.13.2/5.13.2/gcc_64/lib/libicui18n.so.56 (0x00007f241d76d000)`
	`libicuuc.so.56 => /opt/Qt5.13.2/5.13.2/gcc_64/lib/libicuuc.so.56 (0x00007f241d3b5000)`
	`libicudata.so.56 => /opt/Qt5.13.2/5.13.2/gcc_64/lib/libicudata.so.56 (0x00007f241b9d2000)`
	`libgthread-2.0.so.0 => /lib/x86_64-linux-gnu/libgthread-2.0.so.0 (0x00007f241b9cd000)`
	`libglib-2.0.so.0 => /lib/x86_64-linux-gnu/libglib-2.0.so.0 (0x00007f241b8a4000)`
	`libGLdispatch.so.0 => /lib/x86_64-linux-gnu/libGLdispatch.so.0 (0x00007f241b7ea000)`
	`libGLX.so.0 => /lib/x86_64-linux-gnu/libGLX.so.0 (0x00007f241b7b6000)`
	`libpcre.so.3 => /lib/x86_64-linux-gnu/libpcre.so.3 (0x00007f241b743000)`
	`libX11.so.6 => /lib/x86_64-linux-gnu/libX11.so.6 (0x00007f241b606000)`
	`libxcb.so.1 => /lib/x86_64-linux-gnu/libxcb.so.1 (0x00007f241b5dc000)`
	`libXau.so.6 => /lib/x86_64-linux-gnu/libXau.so.6 (0x00007f241b5d4000)`
	`libXdmcp.so.6 => /lib/x86_64-linux-gnu/libXdmcp.so.6 (0x00007f241b5cc000)`
	`libbsd.so.0 => /lib/x86_64-linux-gnu/libbsd.so.0 (0x00007f241b5b2000)`
`dmcinnes@dmcinnes-System-Product-Name:~/git/victron/victronconnect$ `
