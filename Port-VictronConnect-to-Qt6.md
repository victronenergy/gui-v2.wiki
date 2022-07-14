## How to build on linux
- The doco says to use Qt5.13.0, I used 5.13.2 without any issues.
- Warning - this build script calls 'make -j' (i.e. unlimited build threads) which may crash your machine. Edit the script with a sensible '-j8' value if you are worried.
- The README says there are 2 ways to build:
** you can just open 'victronconnect.pro' with qtcreator and build. I can't get this to work yet.
** you can run the relevant build script. This works for me.

`dmcinnes@dmcinnes-System-Product-Name:~/git/victron/victronconnect$ ./build_release_for_linux.sh `
`dmcinnes@dmcinnes-System-Product-Name:~/git/victron/victronconnect$ cd ./build/linux/VictronConnect.AppDir/`
`dmcinnes@dmcinnes-System-Product-Name:~/git/victron/victronconnect/build/linux/VictronConnect.AppDir$ chmod a+x AppRun `
`dmcinnes@dmcinnes-System-Product-Name:~/git/victron/victronconnect/build/linux/VictronConnect.AppDir$ ./AppRun `
