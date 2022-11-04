Quick MQTT cheat sheet (full docs at https://github.com/victronenergy/dbus-mqtt)

First, enable MQTT broker on CerboGX via 'Settings/Services/MQTT -> MQTT on LAN (plaintext)'.

Second, for debugging/playing, install the client tools and start reading settings and subscribing to updates:
```
opkg install mosquitto-clients            # install the mosquitto_sub and mosquitto_pub tools
mosquitto_sub  -h localhost -t '#' -v     # subscribe to everything
mosquitto_pub  -h localhost -m '' -t 'R/48e7da8861ff/keepalive'       # kick off data updates for 60 seconds
mosquitto_sub  -h localhost -t 'N/48e7da8861ff/solarcharger/258/Link/ChargeVoltage' -v       # subscribe to specific topic
mosquitto_pub  -h localhost -m '' -t 'R/48e7da8861ff/solarcharger/258/Link/ChargeVoltage'    # request value for specific topic to be re-emitted
```

--

Every MQTT uid consists of the following parts:
`<prefix>/<vrm portal id>/<service id>/<device id>/<path>`

The prefix is one of: N (susbcribe to Notifications), R (Read current value), W (Write new value).
The N prefix is always used with subscriptions (mosquitto_sub), whereas R and W are always published (mosquitto_pub).

The VRM portal id will be different for each CerboGX device.

The service id is similar to the DBus service id, but lacks the `com.victronenergy.` prefix.  E.g. com.victronenergy.solarcharger -> solarcharger.

The device id is specific to each device attached to each CerboGX.  So, the solarcharger connected to the CerboGX in the office has been assigned device id 258, but other solar chargers attached to different devices may receive different device ids.  One important note: the "system" service is always assigned the device id 0, which is useful.

--

Because the system service's device id is always 0, the path to the battery voltage value should always be:
`<prefix>/<portal id>/system/0/Battery/Voltage`
