For Linux users who aren't developers such as [me](https://github.com/amicalmant) here is how I built OBS Stream Effects on Linux Mint 19.2 (based on Ubuntu = Debian) [with a little help from Xaymar](https://github.com/Xaymar/obs-stream-effects/pull/31#issuecomment-537969317):

## Clone obs-studio

1. Make sure you have installed git (or else, do it: `sudo apt install git`).
2. Then clone OBS Studio on your computer like this:
`git clone --recursive https://github.com/obsproject/obs-studio.git ~/obs-studio/`

## Clone obs-stream-effects

It has to be cloned inside the `~/obs-studio/plugins` directory like this:
`git clone --recursive https://github.com/Xaymar/obs-stream-effects.git ~/obs-studio/plugins/obs-stream-effects/`

## Add the plugin to the CMakeList file

Edit the file `~/obs-studio/plugins/CMakeLists.txt` and add this line at the end:

`add_subdirectory(obs-stream-effects)`

Save the file and exit.

## Build your package

Check the appropriate instruction for your distribution here:
[https://obsproject.com/wiki/install-instructions#linux-build-directions](https://obsproject.com/wiki/install-instructions#linux-build-directions)

* Follow the build directions related to your system: Red Hat/Fedora, Debian-based (including Ubuntu, Linux Mint...), openSUSE, or even FreeBSD.
* Recommended option: build it *with browser source*.
* just skip the `git clone ...` line since you have already cloned OBS.

## Install

Finally, install it like this:
`sudo dpkg -i ~/obs-studio/build/obs-studio_YYYYMMDD-git-1_amd64.deb` replacing "YYYYMMDD" by the current date (check the name in the folder).

Start the software via your menu, add a source and check the filters for the OBS Stream Effects. That's it!

## Remove

If you need to uninstall:
`sudo dpkr -r obs-studio`

