How to Build Linux Kernel with GNU 4.8 Tools
============================================

Prerequisites
-------------

You need to have an already built uClibc toolchain for ARC. Build instructions are in [README.md](https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/blob/arc_4_8-toolchain-dev/README.md). Add tool chain binaries to your PATH environment variable. Following instruction assume that INSTALL_ROOT is the path to your tool chain installation directory.

You can run Linux kernel for ARC on following target systems:
* nSIM OSCI Linux Virtual Platform (uses software simulation of target hardware)
* Xilinx ML509 FPGA development system
* Synopsys HAPS FPGA development system

Preparing ramfs
---------------
There are two ways to prepare a ramfs:
* using Buildroot
* manually

### Prepare a ramfs using Buildroot
[Buildroot](http://buildroot.org) is an open source project that simplifies the process of building a toolchain, cross-compiling various packages and combining those into a file system image.

Essentially, Buildroot itself is 'just' a set of Makefiles. The packages are downloaded by these Makefiles and are not included in Buildroot itself.

To get started, a Buildroot git repository needs to be cloned. There are two choices:
* Upstream Buildroot
* Buildroot on [foss-for-synopsys-dwc-arc-processors github](https://github.com/foss-for-synopsys-dwc-arc-processors/buildroot): this is where the latest ARC-specific patches live until they are accepted upstream. 

To clone, use one of the following two commands:

    $ git clone git://github.com/foss-for-synopsys-dwc-arc-processors/buildroot.git
    $ git clone git://git.busybox.net/buildroot

To configure Buildroot for DesignWare ARC processors, type the following commands:

    $ cd buildroot
    $ make menuconfig

This will bring up a kernel-style menuconfig interface. The only change that is essential to make is to select the right Target Architecture (e.g. ARC little endian). After that (and saving the configuration changes!), the final step is just:

    $ make

You will find the root file system in output/images/rootfs.tar.gz. For inclusion in your kernel (as initramfs) you may want to enable the option 'BR2_TARGET_ROOTFS_CPIO'. This creates a .cpio, which can be read directly by the kernel build system.

For a more extensive explanation of Buildroot, please go to [this white paper](http://www.synopsys.com/Company/Publications/DWTB/Pages/dwtb-arc-processors-2013Q3.aspx) or to the [Buildroot website](http://buildroot.org).

### Prepare a ramfs manually
Download default ramfs archive from our [repository](https://github.com/foss-for-synopsys-dwc-arc-processors/arc_initramfs_archives) and update it.

    $ wget https://github.com/foss-for-synopsys-dwc-arc-processors/arc_initramfs_archives/blob/master/arc_initramfs_10_2012_dyn_dev.tgz?raw=true
    $ tar xzf arc_initramfs_10_2012_dyn_dev.tgz

Add latest shared libraries to ramfs. Remove libstdc++ if you don't need it, it is very large and consumes a lot of space.

    $ rm -f arc_initramf/lib/*so*
    $ cp -rvfd ${INSTALL_ROOT}/arc-linux-uclibc/lib/*.so* arc_initramfs/lib
    $ rm -f arc_initramfs/lib/*stdc++*

Get Busybox, configure it, build and install. By default uClibc toolchain has IP v6 switched off, but BusyBox has it switched on.

    $ rm -f arc_initramfs/bin/busybox*
    $ wget http://busybox.net/downloads/busybox-1.21.0.tar.bz2
    $ tar xjf busybox-1.21.0.tar.bz2
    $ cd busybox-1.21.0
    $ make defconfig
    $ sed -i .config \
        -e 's/CONFIG_PING6=y/# CONFIG_PING6 is not set/' \
        -e 's/CONFIG_FEATURE_IPV6=y/# CONFIG_FEATURE_IPV6 is not set/' \
        -e 's/CONFIG_FEATURE_PREFER_IPV4_ADDRESS=y/# CONFIG_FEATURE_PREFER_IPV4_ADDRESS is not set/' \
        -e 's/CONFIG_FEATURE_IFUPDOWN_IPV6=y/# CONFIG_FEATURE_IFUPDOWN_IPV6 is not set/' \
        -e 's/CONFIG_TRACEROUTE6=y/# CONFIG_TRACEROUTE6 is not set/' \
        -e 's/CONFIG_CROSS_COMPILER_PREFIX=""/CONFIG_CROSS_COMPILER_PREFIX="arc-linux-uclibc-"/' \
        -e 's|CONFIG_PREFIX="./_install"|CONFIG_PREFIX="../arc_initramfs"|' \
    $ make
    $ make install

Building Kernel
---------------

Configure and build kernel image. For hardware platforms:

    $ cd $SRC_ROOT/linux
    $ make ARCH=arc defconfig
    $ make ARCH=arc

For nSIM Virtual Platform use nsimosci_defconfig and update .config file for a correct ramfs path. Since platform doesn't use DHCP it is required to set IP address manually in ramfs:

    $ cd $SRC_ROOT/linux
    $ make ARCH=arc nsimosci_defconfig
    $ sed -i -e 's|CONFIG_INITRAMFS_SOURCE=".*"|CONFIG_INITRAMFS_SOURCE="../arc_initramfs/"|' .config
    $ sed -i ../arc_initramfs/etc/init.d/rcS \
          -e '/\/sbin\/udhcpc eth0/ d' \
          -e '/Bringing up eth0/ a \
          ifconfig eth0 192.168.218.2 netmask 255.255.255.0'
    $ make ARCH=arc

`vmlinux` kernel image is ready.

Please note, that default configuration for ARC Linux is not a run-on-everything configuration. Many critical hardware parameters like cache characteristics, RAM size, etc are hardcoded into kernel configuration and need to be edited to match target hardware. Also peripheral devices may need additional drivers.

Notes on Kernel for Virtual Platform in Headless Mode
------------------------------------------------------

Default configuration for nSIM Virtual Platform contains drivers for Pixel Graphics Unit, PS/2-like input and UART16550 terminal. None of drivers will work with Platform built in headless mode - they will attempt to access memory at unmapped addresses. In kernel configuration disable `INPUT_KEYBOARD`, `INPUT_MOUSE`, `SERIAL_8250` and framebuffer device `FB`.