Here I'll take Gentoo as the Linux standard, as everything and every name I could say and mention here, is mostly the name of the thing itself.

## What to install?
> * [Linux Kernel](https://www.kernel.org/) (obviusly not, because you could build using a CHRoot container on MacOS or o BSD, nah?).
> * [bc](https://www.gnu.org/software/bc/).
> * [GNU bison](https://www.gnu.org/software/bison/bison.html).
> * [ccache](https://ccache.dev/) (That's not at all important, because is used to speed up subsequent builds, but if you don't build for more than one device, or more than one time, you don't need it).
> * [curl](https://curl.haxx.se/).
> * [GNU Flex](https://github.com/westes/flex).
> * [Git](https://git-scm.com/).
> * [GnuPG](https://www.gnupg.org/).
> * [gperf](https://www.gnu.org/software/gperf/).
> * Java 8: I prefer [Openjdk 8](http://openjdk.java.net/) just because of the versions to compile (LOS 14.1-15.1 requires it due to the Jack server), but on newer versions (16.0-17.1) doesn't require it.
> * [NCurses](https://invisible-island.net/ncurses/) in general. just install all libraries related to, even the compatibility libraries. **Install the 32 bits libraries too**.
> * [Readline](http://tiswww.case.edu/php/chet/readline/rltop.html) **Install the 32 bits libraries too**.
> * [Zlib](http://www.zlib.net/) **Install the 32 bits libraries too**.
> * [XSLT](http://xmlsoft.org/XSLT/).
> * [Perl-Switch library](https://metacpan.org/release/Switch).
> * [Python's virtualenv](https://virtualenv.pypa.io/en/latest/).
> * [Repo tool](https://android.googlesource.com/tools/repo).
> * [Rsync](https://rsync.samba.org/).
> * [Schedtool](https://github.com/freequaos/schedtool).
> * [SDL libraries](https://www.libsdl.org/).
> * [SquasHFStools](https://github.com/plougher/squashfs-tools).
> * [Zip](http://infozip.sourceforge.net/).
> * [Vim](https://www.vim.org/).
> * [wxWidgets](https://www.wxwidgets.org/) for GTK.
> * [FFMpeg](https://ffmpeg.org/).
> * [Lzop](https://www.lzop.org/).
> * [Ninja](https://ninja-build.org/) buildsystem.
> * [PNGcrush](https://pmt.sourceforge.io/pngcrush/).
> * XML2.
> * [Gradle](https://gradle.org/).
> * [Maven](https://maven.apache.org/).

## Now sync the LineageOS Source code
By typing `repo init -u https://github.com/LineageOS/android.git -b lineage-(LineageOS number's version, like 14.1, or 16.0) && repo sync` you'll get the code where you opened the terminal's window, so just take advantage of that, and go before to a folder where you want to store the whole build system.
If you want to get all news from the code, just resync the repo, and willl get the news

### Get the device-tree (device-dependent code)
From now, most of the times you'll need to pull and compile by yourself the LineageOS code, is due to that your device isn't officially supported by LineageOS, or because you want to do something strange (being more updated, contribute to the code, whatever).
Here you have 2 options:
> * Follow the "supported device" way (your device is officially supported, and you want to compile by yourself): You only need to type `breakfast "devicename"`. (*devicename* is on internet. Just look for it by searching "DeviceModel internal's name" and will appear)
> * Follow the DIY way: As your device isn't supported officially by LineageOS, you need to pull the code, or even make it (if doesn't appear a link here, will be in a future). A good way is look for GitHub's repos that are named like "android_device_*devicename*" and you should look for *device*, *vendor* and *kernel*. Most of the times, with that is enough.

When all of this path is done, you are ready to build it
with ´lunch´, you'll get a list of the available targets. There should be two *codename* targets that has user/userdebug and/or eng. Eng is for debugging, and the other ones are for daily use.
(psst, you can type ´lunch *target*´ and won't need to select nothing)
Then a ´make otapackage´ will make the complete rom. The most known targets could be "kernel" for the kernel, "bootimage" for the boot.img and "recoveryimage". But with otapackage will get all of the things mentioned before directly, because are needed to make the whole rom XD.