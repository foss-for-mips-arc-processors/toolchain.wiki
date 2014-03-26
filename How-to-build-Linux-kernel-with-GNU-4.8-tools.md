How to Build Linux Kernel with GNU 4.8 Tools
============================================

Choosing the right process
--------------------------

There are two ways to build Linux kernel for Designware ARC Cores with GNU tools:

1. using Buildroot
2. manually

It is highly recommended to use Buildroot when possible. Building kernel manually is recommended only for advanced users and only for those situations which can not be handled with Buildroot process.


Buildroot
---------

[Buildroot](http://buildroot.org) is an open source project that simplifies the process of building a toolchain, cross-compiling various packages and combining those into a file system image.

Essentially, Buildroot itself is 'just' a set of Makefiles. The packages are downloaded by these Makefiles and are not included in Buildroot itself.

To get started, a Buildroot git repository needs to be cloned:

    $ git clone git://git.busybox.net/buildroot
    $ cd buildroot

After that Buildroot must be configured. There are multiliple ways to do that, the simplest is to create `defconfig` file and use it to configure Buildroot:

    $ echo 'BR2_arcle=y
    BR2_TOOLCHAIN_BUILDROOT_LARGEFILE=y
    BR2_TOOLCHAIN_BUILDROOT_INET_IPV6=y
    BR2_TOOLCHAIN_BUILDROOT_INET_RPC=y
    BR2_TOOLCHAIN_BUILDROOT_WCHAR=y
    BR2_PTHREAD_DEBUG=y
    BR2_PACKAGE_HOST_GDB=y
    BR2_LINUX_KERNEL=y
    BR2_PACKAGE_GDB=y
    BR2_TARGET_ROOTFS_INITRAMFS=y
    # BR2_TARGET_ROOTFS_TAR is not set' > defconfig

This configuration file will tell Buildroot to create a little-endian ARC tool chain and build a Linux kernel image using latest stable release from [https://www.kernel.org]. To use latest development version from ARC Linux Git repository on GitHub, append following lines to `defconfig` file:

    BR2_LINUX_KERNEL_CUSTOM_GIT=y
    BR2_LINUX_KERNEL_CUSTOM_REPO_URL="https://github.com/foss-for-synopsys-dwc-arc-processors/linux.git"
    BR2_LINUX_KERNEL_CUSTOM_REPO_VERSION="arc-3.13"
    BR2_LINUX_KERNEL_DEFCONFIG="nsimosci"

When `defconfig` file is ready, use to configure Buildroot:

    $ make DEFCONFIG=defconfig defconfig

It is possible to change other configuration parameters with the following command:

    $ make menuconfig

This will bring up a kernel-style menuconfig interface. After that (and saving the configuration changes!), the final step is just:

    $ make

You will find the root file system in `output/images/rootfs.cpio` and kernel image in `output/images/vmlinux`.

If build process will fail, then open kenel configuration file `build/linux-arc-3.13/.config` in your text editor of choise and replace following line:

    CONFIG_INITRAMFS_SOURCE="../buildroot/output/images/rootfs.cpio.gz"

with this line:

    CONFIG_INITRAMFS_SOURCE="../../images/rootfs.cpio"

Then resume build process with command:

    $ make

For a more extensive explanation of Buildroot, please go to [this white paper](http://www.synopsys.com/Company/Publications/DWTB/Pages/dwtb-arc-processors-2013Q3.aspx) or to the [Buildroot website](http://buildroot.org).

The latest ARC specific patches are posted on the [foss-for-synopsys-dwc-arc-processors github site](https://github.com/foss-for-synopsys-dwc-arc-processors/buildroot). Alternatively this repository can be used, however im most cases it is advised to use upstream buildroot as mentioned at the beginning of this guide.


Building kernel manually
------------------------

### Prerequisites

You need to have an already built uClibc toolchain for ARC. Build instructions are in [README.md](https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/blob/arc_4_8-toolchain-dev/README.md). Add tool chain binaries to your PATH environment variable. Following instruction assume that INSTALL_ROOT is the path to your tool chain installation directory.

You can run Linux kernel for Designware ARC Cores on following target systems:
* nSIM OSCI Linux Virtual Platform (uses software simulation of target hardware)
* Xilinx ML509 FPGA development system
* Synopsys HAPS FPGA development system

### Downloading Ramfs

Download default ramfs archive from our [repository](https://github.com/foss-for-synopsys-dwc-arc-processors/arc_initramfs_archives).

    $ wget https://github.com/foss-for-synopsys-dwc-arc-processors/arc_initramfs_archives/raw/master/arc_initramfs_12_2013_gnu_4_8_ABI_v3.tgz
    $ tar xzf arc_initramfs_12_2013_gnu_4_8_ABI_v3.tgz

In most cases default ramfs is sufficient so it is possible to [skip to the next section](#building-kernel). If you need to change something in ramfs then continue with following steps.
Add latest shared libraries to ramfs. Remove libstdc++ if you don't need it, it is very large and consumes a lot of space.

    $ rm -f arc_initramf/lib/*so*
    $ cp -rvfd ${INSTALL_ROOT}/arc-linux-uclibc/lib/*.so* arc_initramfs/lib
    $ rm -f arc_initramfs/lib/*stdc++*

Get Busybox, configure it, build and install. By default uClibc toolchain has IP v6 switched off, but BusyBox has it switched on.

    $ rm -f arc_initramfs/bin/busybox*
    $ wget http://busybox.net/downloads/busybox-1.21.1.tar.bz2
    $ tar xjf busybox-1.21.1.tar.bz2
    $ cd busybox-1.21.1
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

### Building Kernel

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