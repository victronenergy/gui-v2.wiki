instructions for device build (assumes that you've already enabled superuser and ssh access on the cerboGX according to the wiki instructions (https://github.com/victronenergy/venus/wiki/howto-install-and-use-the-sdk), and that you've downloaded the sdk .sh from http://updates.victronenergy.com/feeds/venus/testing/sdk/venus-dunfell-x86_64-arm-cortexa7hf-neon-vfpv4-toolchain-qte-v2.80~33.sh):

```
NEW SDK WITH QT6 SUPPORT:

# create venus dir for sdk:
$ cd /opt
$ sudo mkdir venus
$ sudo chown qinetic.qinetic venus

# extract the sdk
$ cd ~ # or wherever you downloaded the sdk .sh
$ ./venus-dunfell-x86_64-arm-cortexa7hf-neon-vfpv4-toolchain-qte-v2.80_33.sh

# source the sdk env and build
$ . /opt/venus/dunfell-arm-cortexa7hf-neon-vfpv4/environment-setup-cortexa7hf-neon-vfpv4-ve-linux-gnueabi
$ cd ~/gui-v2 # or wherever your code repository is
$ mkdir build
$ cd build
$ cmake ../
$ cmake --build .

# scp the binary to device and run.
$ scp bin/venus-gui-v2 root@192.168.5.96:~/
$ ssh root@192.168.5.96
-> run with: `LANG="en_AU.utf8" QMLSCENE_DEVICE=softwarecontext ./venus-gui-v2` for now

# If you like, can also stop the built-in gui app
svc -d /service/gui
# Or start it again (or -t to restart without stopping first)
svc -u /service/gui
```