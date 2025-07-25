### Connecting to GX device over the VRM MQTT cloud farm ###

When opening a WASM build it is possible to tell it where to connect to wrt MQTT, by passing querystring parameters. Here is howIf you wish to connect to the VRM broker using the WebAssembly build, you need to follow these steps:

1. Find the VRM Portal ID
    1. Login to https://vrm.victronenergy.com/ in your web browser
    2. Click on the installation you wish to connect to, then click on Device List in the left-hand side, then click the Gateway device
    3. Use that in the first query parameter: `?id=[vrm portal id here]`
4. Construct a percent-encoded VRM username by replacing the `@` symbol with `%40` e.g. if your email address is `somebody@example.com` then the VRM username will be `somebody%40example.com`
5. Construct a percent-encoded VRM password by percent-encoding any characters in your VRM password which require it. This tool can help you with that: https://www.urlencoder.org
6. Open notepad and construct a query string which looks like: `?id=vrm_portal_id&user=vrm_username&pass=vrm_password` where the `vrm_portal_id` was ascertained in step 3, the `vrm_username` was ascertained in step 4, and the `vrm_password` was ascertained in step 5.
7. Run the gui-v2 webassembly application in your browser (e.g. served by emrun or other webserver) and then paste in the query string you have constructed at the end, for example: `[your url here]?id=abcdef123456&user=somebody%40example.com&pass=yourpassword`.  Press enter to reload the application with those parameters.

Note that in future, there will be a button you can click in the VRM website which will launch the application automatically with the required information passed securely to it, and the above process will no longer be required.

Full details on how authentication against the VRM MQTT cloud farm works is [here](https://github.com/victronenergy/dbus-flashmq?tab=readme-ov-file#connecting-to-the-vrm-mqtt-servers).

### Troubleshooting issues with VRM ###

If you connect to VRM with a WebAssembly build, but it doesn't seem to connect (or it connects but immediately reconnects) there are a few things you should check:

1. First, double check that you have constructed the query parameters correctly
2. Second, double check that your device has two-way communication with VRM enabled.  i.e. Settings -> VRM Online Portal -> VRM Two Way Communication.
3. Third, log into VRM web portal in your browser, open your installation, and check that the connection status says "real-time".

### Connecting to local CerboGX gui-v2 WASM ###

You can point your web browser at `http://cerbo.gx.ip.address/gui-beta/` to load gui-v2 directly from CerboGX.  In the near future, this path will change, once gui-v2 is out of beta.  The CerboGX serves the WebAssembly build of gui-v2 via its nginx webserver.

You should not need to specify any other parameters when connecting in this way, as by default it will connect to the localhost's (i.e. the CerboGX) MQTT server to receive its data.

### Connecting to local CerboGX MQTT Server ###

If you are running a build from a separate host (desktop or WebAssembly), you need to specify which MQTT server it should connect to for data.

You can connect to the MQTT server on a CerboGX (or Ekrano) on your local LAN from either a desktop/development build, or a WebAssembly build, by passing an appropriate parameter.

On desktop, the parameter is like: `--mqtt=cerbo.gx.ip.address`

On WebAssembly, the query parameter looks like `?mqtt=ws://cerbo.gx.ip.address:9001`

### Device demo modes ###

To test some temperature sensors and relay settings: Run /opt/victronenergy/dbus-recorder/startdemo.sh 2 to add a 'Fridge' temperature sensor relay to the relay settings.

To add a datapoint to a demo, edit /opt/victronenergy/dbus-recorder/demo2_vebus.csv

### How to add a dbus data point ###

see: https://github.com/victronenergy/localsettings

		dbus -y com.victronenergy.settings /Settings/Services/MqttVrm SetValue 0

		dbus -y com.victronenergy.settings /Settings AddSettings '%[{"path": "CGwacs/DeviceIds", "default": "1,2,3,4,5,6"}]'
		dbus -y com.victronenergy.settings /Settings AddSettings '%[{"path": "CGwacs/DeviceIds", "default": "1,2,3,4,5,6"}]'

		custom name:
		dbus -y com.victronenergy.settings /Settings AddSettings '%[{"path": "Devices/cgwacs_1/CustomName", "default": "customname1"}]'
		dbus -y com.victronenergy.settings /Settings AddSettings '%[{"path": "Devices/cgwacs_2/CustomName", "default": "customname2"}]'
		dbus -y com.victronenergy.settings /Settings AddSettings '%[{"path": "Devices/cgwacs_3/CustomName", "default": "customname3"}]'
		dbus -y com.victronenergy.settings /Settings AddSettings '%[{"path": "Devices/cgwacs_4/CustomName", "default": "customname4"}]'

		dbus -y com.victronenergy.settings /Settings AddSettings '%[{"path": "Devices/cgwacs_1/ServiceType", "default": "pvinverter"}]'
		dbus -y com.victronenergy.settings /Settings AddSettings '%[{"path": "Devices/cgwacs_2/ServiceType", "default": "grid"}]'

		classAndVrmInstanceItem:
		dbus -y com.victronenergy.settings /Settings AddSettings '%[{"path": "Devices/cgwacs_1/ClassAndVrmInstance", "default": "pvinverter:1"}]'
		dbus -y com.victronenergy.settings /Settings AddSettings '%[{"path": "Devices/cgwacs_2/ClassAndVrmInstance", "default": "grid:1"}]'
		dbus -y com.victronenergy.settings /Settings AddSettings '%[{"path": "Devices/cgwacs_3/ClassAndVrmInstance", "default": "genset:1"}]'
		dbus -y com.victronenergy.settings /Settings AddSettings '%[{"path": "Devices/cgwacs_4/ClassAndVrmInstance", "default": "acload:1"}]'

		multiPhaseSupport:
		dbus -y com.victronenergy.settings /Settings AddSettings '%[{"path": "Devices/cgwacs_1/SupportMultiphase", "default": "0"}]'
		dbus -y com.victronenergy.settings /Settings AddSettings '%[{"path": "Devices/cgwacs_2/SupportMultiphase", "default": "1"}]'

		isMultiphase:
		dbus -y com.victronenergy.settings /Settings AddSettings '%[{"path": "Devices/cgwacs_1/IsMultiphase", "default": "1"}]'
		dbus -y com.victronenergy.settings /Settings AddSettings '%[{"path": "Devices/cgwacs_2/IsMultiphase", "default": "0"}]'


		pvOnL2:
		dbus -y com.victronenergy.settings /Settings AddSettings '%[{"path": "Devices/cgwacs_1_S/Enabled", "default": "0"}]'
		dbus -y com.victronenergy.settings /Settings AddSettings '%[{"path": "Devices/cgwacs_2_S/Enabled", "default": "0"}]'

		PV inverter on phase 2 Position:
		dbus -y com.victronenergy.settings /Settings AddSettings '%[{"path": "Devices/cgwacs_2/Position", "default": "0"}]'

		/L2/ServiceType
		dbus -y com.victronenergy.settings /Settings AddSettings '%[{"path": "Devices/cgwacs_1/L2/ServiceType", "default": "pvinverter"}]'
		dbus -y com.victronenergy.settings /Settings AddSettings '%[{"path": "Devices/cgwacs_2/L2/ServiceType", "default": "grid"}]'

### How to modify a dbus data point ###

How to modify an existing dbus data point:

		dbus-send --system --dest=com.victronenergy.battery.ttyUSB0 --print-reply /CustomName com.victronenergy.BusItem.SetValue variant:string:"new custom name"

### Searching for duplicate translation strings ###

`find . -name "*.qml" -exec grep "//%" {} \; | sed -Ez 's/[ ]( )+([/])//g' | sed -e 's/^[ \t]*//' | sort`

### Collecting performance traces from the device ###

First, make sure that the device has the necessary qmltooling plugins installed under `/usr/lib/plugins/qmltooling`.
If it does not, you will need to copy the ones from the SDK into that location on device, e.g.:
```
scp /opt/venus/scarthgap-arm-cortexa8hf-neon/sysroots/cortexa8hf-neon-ve-linux-gnueabi/usr/lib/plugins/qmltooling/* root@cerbogx:/usr/lib/plugins/qmltooling/
```

Then, build the application in debug mode using the SDK:
```
$ . /opt/venus/scarthgap-arm-cortexa8hf-neon/environment-setup-cortexa8hf-neon-ve-linux-gnueabi
$ mkdir gui-v2_install && mkdir gui-v2_build && cd gui-v2_build
$ cmake -DCMAKE_BUILD_TYPE=Debug ../gui-v2/
$ cmake --build . --parallel 8
$ cmake --install . --prefix ../gui-v2_install/
```

Install the application to the device (you may have to stop the start-gui service and kill venus-gui-v2 on device first):
```
$ cd ../gui-v2_install/bin/
$ tar -czf gui-v2_install.tar.gz *
$ scp gui-v2_install.tar.gz root@cerbogx:/opt/victronenergy/gui-v2
(cerbogx) # cd /opt/victronenergy/gui-v2 && tar -xzf gui-v2_install.tar.gz
```

Run the application on device, enabling qmljsdebugger:
```
(cerbogx) # /opt/victronenergy/gui-v2/venus-gui-v2 -qmljsdebugger=port:3768,block
```

Connect to it using qmlprofiler from the host (using qmlprofiler from the sdk)
```
$ . /opt/venus/scarthgap-arm-cortexa8hf-neon/environment-setup-cortexa8hf-neon-ve-linux-gnueabi
$ /opt/venus/scarthgap-arm-cortexa8hf-neon/sysroots/x86_64-ve-linux/usr/bin/qt6/qmlprofiler -a 192.168.5.96 -p 3768 -verbose -o trace.qtd
```

Gracefully quit the application on the device by going to Settings/Debug/QuitApplication (note: control-C will prevent flush to socket...).

Load the trace file in QtCreator via Analyze / QML Profiler Options / Load Trace.


### Debugging with GDB on device ###

On device: install gdbserver via opkg, then run:
```
gdbserver *:2345 /opt/victronenergy/gui-v2/venus-gui-v2
```

On host: install gdb-multiarch, then run:
```
gdb-multiarch
```

At the gdb prompt, you can now connect to the remote gdbserver running on the device:
```
(gdb) target remote cerbogx-ip-address:2345
```

At this point, you may set breakpoints, and then when ready, do:
```
(gdb) continue
```

Since there are multiple threads, it can be a good idea to get backtrace from all threads if the application seems to hang:
```
(gdb) control-C
(gdb) t a a bt
```


### Testing with Mock mode on Desktop ###

The "mock" backend is available on Desktop to test layouts / data inputs / etc.
Use `--mock` rather than `--mqtt` etc to enable the mock backend.
Use the comma and full-stop keys to cycle between different system setups.
The brief, overview, and levels pages have different setups implemented for them. 
