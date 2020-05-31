## Installing from source

You will need to install some dependencies as for instance libgtk-3-dev and libpulse-dev.

`git clone https://github.com/ea3ihi/DMRStation.git`

`cd DMRStation`

`make`

## Binary only installation

There is a specific repository for binary only installation. You can find further information in it.

https://github.com/ea3ihi/DMRStation-release




# Installation issues

**File not found problem**

For some reason the DMRStation binary looks for _/lib/ld-linux.so.3_ and if it is not found it will throw a file not found error that does not give a clue of what the real problem is.
This is solved creating a link from _/lib/ld-linux-armhf.so.3_

`ln -s /lib/ld-linux-armhf.so.3 /lib/ld-linux.so.3`

also using `ldd -r` can help to troubleshoot other library dependency issues.

# md380-emu

You can get the emulator from: https://github.com/DVSwitch/md380tools/tree/master/emulator
