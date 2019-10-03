* fetch kernel branch of the new release from the source at https://android.googlesource.com/kernel/goldfish
* create new XRP branch from it.
* create directory drivers/misc/xrp and copy files from xrp/xrp-kernel/* to it. Read Makefile and update it as stated.
* commit the change, mention XRP source revision (example: https://github.com/foss-xtensa/androidnn-goldfish/commit/113eee5f9e12e4248174b16f57757880f07f2ff7 )
* modify drivers/misc/Kconfig and driver/misc/Makefile to include xrp subdirectory into build (example: https://github.com/foss-xtensa/androidnn-goldfish/commit/6fae04e963273e236c1e81b28e5fffd9d9e3aa33 )
* create build directories for host architectures, use *_ranchu_defconfig to configure them
* use menuconfig or edit .config to enable CONFIG_XRP
* use savedefconfig to save updated defconfig, copy it to arch/*/configs/*_ranchu_xrp_defconfig
* add new files to git (example: https://github.com/foss-xtensa/androidnn-goldfish/commit/2ebc155a9d9de4121ea98e6daf38829fa3a89857 ), push new branch to this repository.
* clone prebuilt kernels tree from https://github.com/foss-xtensa/androidnn-platform-prebuilts-qemu-kernel
* create new branch, create directories <arch>/<kernel-version> copy kernel binaries there, call them kernel-qemu2
* enable CONFIG_XRP_DEBUG in kernel configurations, build kernels again, copy kernel binaries to prebuilts tree calling them kernel-qemu2-debug
* commit the change, mention kernel source revision (example: https://github.com/foss-xtensa/androidnn-platform-prebuilts-qemu-kernel/commit/f5c59f683bcb282e5c855a03465047b7cdd9680b )
* push new branch to the prebuilts repository.
* update instructions at https://github.com/foss-xtensa/xrp/wiki/XRP-on-Android-x86(_64) with new prebuilts branch name.
