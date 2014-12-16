How to Build Linux Kernel with GNU Tools
============================================

Choosing the right process
--------------------------

There are two ways to build Linux kernel for DesignWare ARC Cores with GNU
tools:

1. using Buildroot
2. manually

It is generally recommended to use Buildroot when possible. Building kernel
manually requires understanding of what files should be in the rootfs and thus
is recommended only for advanced users and only for those situations which can
not be handled with Buildroot process, though manual process gives more precise
control.

Regardless of the chosen process Linux for ARC will be built by the GNU tool
chain for ARC, which has a set of prerequisites and requirement. List of those
prerequisites can be found in the Releases Notes of the GNU tool chain for ARC.
Minimum requirements include:

* Host OS:
  - RHEL 6 or later
  - Ubuntu 14.04 LTS or later
* GNU tool chain for ARC:
  - 4.8 or later for Linux for ARC 700 (2014.12 is recommended)
  - 2014.12 or later for Linux for ARC HS
* make version at least 3.81
* rsync version at least 3.0
* git


Buildroot
---------

[Buildroot](http://buildroot.org) is an open source project that simplifies the
process of building a tool chain, cross-compiling various packages and combining
those into a file system image.

Essentially, Buildroot itself is a set of Makefiles. The packages are
downloaded by these Makefiles and are not included in Buildroot itself.

To get started, ARC Buildroot git repository needs to be cloned:

    $ git clone git@github.com:foss-for-synopsys-dwc-arc-processors/buildroot.git
    $ cd buildroot

Before we continue it has to be noted, that Buildroot can build GNU Tool chain
for ARC itself or use a prebuilt tool chain distributed by Synopsys. Two main
reasons to choose one or another:

1. If Buildroot will be building tool chain, then it will require more time and
storage space then when using a prebuilt one. On a modern Xeon-based
workstation with SSD we are talking about around 15 extra minutes, however
virtual machine running on dual-core laptop with HDD can take more than an hour
for this exercise (and this virtual machine should have more than 1GiB or RAM
memory allocated to it).

2. Prebuilt tool chain has a fixed uClibc configuration. It will not be suitable
for cases when target application requires some system calls or other libc
features that are not enabled in default uClibc configuration for ARC.

This guide will cover both cases.


### Configuring Buildroot to use internal tool chain

To configure Buildroot to build tool chain, create `.config` file with
following content:

```KConfig
BR2_arcle=y
BR2_archs38=y
BR2_TOOLCHAIN_BUILDROOT_LARGEFILE=y
BR2_TOOLCHAIN_BUILDROOT_INET_RPC=y
BR2_TOOLCHAIN_BUILDROOT_LOCALE=y
BR2_PTHREAD_DEBUG=y
BR2_TOOLCHAIN_BUILDROOT_CXX=y
BR2_LINUX_KERNEL=y
BR2_LINUX_KERNEL_CUSTOM_GIT=y
BR2_LINUX_KERNEL_CUSTOM_REPO_URL="git://github.com/foss-for-synopsys-dwc-arc-processors/linux.git"
BR2_LINUX_KERNEL_CUSTOM_REPO_VERSION="arc-3.13"
BR2_LINUX_KERNEL_DEFCONFIG="axs103"
BR2_LINUX_KERNEL_VMLINUX=y
BR2_PACKAGE_GDB=y
BR2_PACKAGE_GDB_SERVER=y
BR2_PACKAGE_GDB_DEBUGGER=y
BR2_TARGET_ROOTFS_EXT2=y
BR2_TARGET_ROOTFS_INITRAMFS=y
BR2_TARGET_ROOTFS_TAR_GZIP=y
BR2_TARGET_GENERIC_GETTY_PORT=ttyS3
```

Configuration above is for ARC HS Processors. To build Tool chain and Linux for
ARC 770D processors replace line `BR2_archs38=y` with `BR2_arc770d=y` and
set `BR2_LINUX_KERNEL_DEFCONFIG` to `axs101`.


### Configuring Buildroot to use prebuilt tool chain

Choice of configuration to use depends on which one of the development
platforms will be used to run Linux for ARC: AXS103, AXS103 VDK or AXS101.

To configure Buildroot to use tool chain prebuilt by Synopsys and build Linux
for AXS103 SDP with ARC HS38, create `.config` file with following content:

```KConfig
BR2_arcle=y
BR2_archs38=y
BR2_TOOLCHAIN_EXTERNAL=y
BR2_TOOLCHAIN_EXTERNAL_DOWNLOAD=y
BR2_TOOLCHAIN_EXTERNAL_URL="https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/releases/download/arc-2014.12-rc3/arc_gnu_2014.12_prebuilt_uclibc_le_archs_linux_install.tar.gz"
BR2_TOOLCHAIN_EXTERNAL_HEADERS_3_13=y
BR2_TOOLCHAIN_EXTERNAL_LARGEFILE=y
BR2_TOOLCHAIN_EXTERNAL_LOCALE=y
# BR2_TOOLCHAIN_EXTERNAL_HAS_THREADS_NPTL is not set
BR2_TOOLCHAIN_EXTERNAL_INET_RPC=y
BR2_TOOLCHAIN_EXTERNAL_CXX=y
BR2_LINUX_KERNEL=y
BR2_LINUX_KERNEL_CUSTOM_GIT=y
BR2_LINUX_KERNEL_CUSTOM_REPO_URL="git://github.com/foss-for-synopsys-dwc-arc-processors/linux.git"
BR2_LINUX_KERNEL_CUSTOM_REPO_VERSION="arc-3.13"
BR2_LINUX_KERNEL_DEFCONFIG="axs103"
BR2_LINUX_KERNEL_VMLINUX=y
BR2_PACKAGE_GDB=y
BR2_PACKAGE_GDB_SERVER=y
BR2_PACKAGE_GDB_DEBUGGER=y
BR2_TARGET_ROOTFS_EXT2=y
BR2_TARGET_ROOTFS_INITRAMFS=y
BR2_TARGET_ROOTFS_TAR_GZIP=y
BR2_TARGET_GENERIC_GETTY_PORT=ttyS3
```

To configure Buildroot to use tool chain prebuilt by Synopsys and build Linux
for AXS101 SDP with ARC 770D, create `.config` file with following content:

```KConfig
BR2_arcle=y
BR2_arc770d=y
BR2_TOOLCHAIN_EXTERNAL=y
BR2_TOOLCHAIN_EXTERNAL_DOWNLOAD=y
BR2_TOOLCHAIN_EXTERNAL_URL="https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/releases/download/arc-2014.12-rc3/arc_gnu_2014.12_prebuilt_uclibc_le_arc700_linux_install.tar.gz"
BR2_TOOLCHAIN_EXTERNAL_HEADERS_3_13=y
BR2_TOOLCHAIN_EXTERNAL_LARGEFILE=y
BR2_TOOLCHAIN_EXTERNAL_LOCALE=y
# BR2_TOOLCHAIN_EXTERNAL_HAS_THREADS_NPTL is not set
BR2_TOOLCHAIN_EXTERNAL_INET_RPC=y
BR2_TOOLCHAIN_EXTERNAL_CXX=y
BR2_LINUX_KERNEL=y
BR2_LINUX_KERNEL_CUSTOM_GIT=y
BR2_LINUX_KERNEL_CUSTOM_REPO_URL="git://github.com/foss-for-synopsys-dwc-arc-processors/linux.git"
BR2_LINUX_KERNEL_CUSTOM_REPO_VERSION="arc-3.13"
BR2_LINUX_KERNEL_DEFCONFIG="axs101"
BR2_LINUX_KERNEL_VMLINUX=y
BR2_PACKAGE_GDB=y
BR2_PACKAGE_GDB_SERVER=y
BR2_PACKAGE_GDB_DEBUGGER=y
BR2_TARGET_ROOTFS_EXT2=y
BR2_TARGET_ROOTFS_INITRAMFS=y
BR2_TARGET_ROOTFS_TAR_GZIP=y
BR2_TARGET_GENERIC_GETTY_PORT=ttyS3
```


### General Buildroot configuration tips

To build vmlinux image for the virtual targets, instead of AXS10x boards it is
required to set an appropriate serial device (ttyS0) for the console. Remove
following line from the above defconfigs (ttyS0 is default, so there is no
need to set it explicitly):

    BR2_TARGET_GENERIC_GETTY_PORT=ttyS3

Linux repository contains several additional configurations in addition to
AXS10x ones. To build kernel with one of those configurations, Buildroot
property `BR2_LINUX_KERNEL_DEFCONFIG` must be set to the desired defconfig
name. For example

    BR2_LINUX_KERNEL_DEFCONFIG=nsim_hs

Will tell Buildroot to configure Linux using `nsim_hs_defconfig` configuration.

After configuration is created it is required to run Buildroot to create a
complete configuration (above configurations are so called "defconfigs", which
contain only options that has values different from their defaults):

    $ make olddefconfig

It is possible to make additional Buildroot changes by typing

    $ make menuconfig

or any of its GUI sibling options (see `make help` for details`). There it is
possible to select additional packages for the target system. Default
configuration provided in this guide adds only GDB and gdbserver on top of
standard packages.


### Adding additional files to the ramfs of  Linux image

To copy additional files to the final Linux image (like test applications):

1. Create a directory with files to copy. This directory will be merged with
the target file system file system, so if there is `usr/share/awesome.txt` in
this directory, then Linux ramfs will contain same file as
`/usr/share/awesome.txt`.

2. Set Buildroot configuration parameter `BR2_ROOTFS_OVERLAY` in the
`buildroot/.config` file to the path to this directory.

3. Buildroot will copy files from this directory to the target directory when
building Linux image.


### Building kernel image

After that the final step is just:

    $ make

Note that when Buildroot internal toolchain is used instead of a prebuilt
toolchain, Buildroot will use latest release GNU toolchain for ARC. To build
toolchain for some different release, for example one of the newer release
candidates, it is required to set several `make` variables: `BR2_GCC_VERSION`,
`BR2_GDB_VERSION`, `BR2_BINUTILS_VERSION` and `BR2_UCLIBC_VERSION_STRING`, each
of those variables should be set to the desired release tag. For example to
build GNU Toolchain for ARC 2014.12 RC3:

    $ make BR2_{{GCC,BINUTILS}_VERSION,UCLIBC_VERSION_STRING}=arc-2014.12-rc3 \
          BR2_GDB_VERSION=arc-2014.12-rc3-gdb

When prebuilt toolchain is used, path to the prebuilt tarball defines what
version is used (see `BR2_TOOLCHAIN_EXTERNAL_URL`). However if GDB is selected
to be built for target, then `BR2_GDB_VERSION` should be set to build desired
GDB version:

    $ make BR2_GDB_VERSION=arc-2014.12-rc3-gdb

You will find the root file system in a series of `output/images/rootfs.*`
files - this is same file system, just in different formats: ext2, cpio and
tar.gz. You will find kernel image with built-in ramfs in
`output/images/vmlinux`.

For a more extensive explanation of Buildroot, please go to [this white
paper](http://www.synopsys.com/Company/Publications/DWTB/Pages/dwtb-arc-processors-2013Q3.aspx)
or to the [Buildroot website](http://buildroot.org).

The latest ARC specific patches are posted on the
[foss-for-synopsys-dwc-arc-processors github
site](https://github.com/foss-for-synopsys-dwc-arc-processors/buildroot).
Alternatively this repository can be used, however in most cases it is advised
to use upstream buildroot as mentioned at the beginning of this guide.


Building kernel manually
------------------------

### Prerequisites

You need to have an already built Linux tool chain for ARC. Build instructions
are in
[README.md](https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/blob/arc-4.8-dev/README.md).
Add tool chain binaries to the PATH environment variable. Following
instruction assumes that INSTALL_ROOT is the path to tool chain
installation directory.

You can run Linux kernel for DesignWare ARC Cores on following target systems:
* nSIM OSCI Linux Virtual Platform (uses software simulation of target
  hardware) can run Linux for both ARC 770D and HS38
* DesignWare ARC Software Development Platforms:
  - AXS101 can run Linux for ARC 770D
  - AXS103 can run Linux for ARC HS38

### Downloading rootfs

Download default rootfs archive from our
[repository](https://github.com/foss-for-synopsys-dwc-arc-processors/arc_initramfs_archives).

For Linux for ARC HS38:

    $ wget https://raw.githubusercontent.com/foss-for-synopsys-dwc-arc-processors/arc_initramfs_archives/master/arc_initramfs_HS_1410-stable4.8-sync-file-fix.tgz
    $ tar xzf arc_initramfs_HS_1410-stable4.8-sync-file-fix.tgz

For Linux for ARC 770D:

    $ wget https://raw.githubusercontent.com/foss-for-synopsys-dwc-arc-processors/arc_initramfs_archives/master/ARC700/arc_initramfs_12_2013_gnu_4_8_ABI_v3.tgz
    $ tar xzf arc_initramfs_12_2013_gnu_4_8_ABI_v3.tgz

In most cases default rootfs is sufficient so it is possible to [skip to the
next section](#building-kernel).

To change something in rootfs continue with following steps. Add latest shared
libraries to rootfs and remove libstdc++ in case they are not required,
libstdc++ is very large and consumes a lot of space. Note that when building
for ARC 770D, `arc_initramfs_hs` should be replaced with `arc_initramfs` in
commands:

    $ rm -f arc_initramf_hs/lib/*.so*
    $ cp -rvfd ${INSTALL_ROOT}/arc-snps-linux-uclibc/sysroot/lib/*.so* arc_initramfs_hs/lib
    $ rm -f arc_initramfs_hs/lib/*stdc++*

Download Busybox surce, configure it, build and install. By default Linux tool
chain has IP v6 switched off, but BusyBox has it switched on.

    $ rm -f arc_initramfs_hs/bin/busybox*
    $ wget http://busybox.net/downloads/busybox-1.22.1.tar.bz2
    $ tar xjf busybox-1.22.1.tar.bz2
    $ cd busybox-1.22.1
    $ make defconfig
    $ sed -i .config \
        -e 's/CONFIG_PING6=y/# CONFIG_PING6 is not set/' \
        -e 's/CONFIG_FEATURE_IPV6=y/# CONFIG_FEATURE_IPV6 is not set/' \
        -e 's/CONFIG_FEATURE_PREFER_IPV4_ADDRESS=y/# CONFIG_FEATURE_PREFER_IPV4_ADDRESS is not set/' \
        -e 's/CONFIG_FEATURE_IFUPDOWN_IPV6=y/# CONFIG_FEATURE_IFUPDOWN_IPV6 is not set/' \
        -e 's/CONFIG_TRACEROUTE6=y/# CONFIG_TRACEROUTE6 is not set/' \
        -e 's/CONFIG_CROSS_COMPILER_PREFIX=""/CONFIG_CROSS_COMPILER_PREFIX="arc-linux-"/' \
        -e 's|CONFIG_PREFIX="./_install"|CONFIG_PREFIX="../arc_initramfs_hs"|' \
    $ make
    $ make install

If Linux is being built for ARC 770D and nSIM Virtual Platform, then update
`etc/init.d/rcS` file to assign static IP address to the eth0 interface instead
of trying to retrieve one with DHCP:

    $ sed -i ../arc_initramfs/etc/init.d/rcS \
          -e '/\/sbin\/udhcpc eth0/ d' \
          -e '/Bringing up eth0/ a \
          ifconfig eth0 192.168.218.2 netmask 255.255.255.0'


### Building Kernel

Change directory to the Linux directory:

    $ cd $SRC_ROOT/linux

Configure Linux for desired target platform.

* For AXS103 Software Development Platform:

        $ make ARCH=arc axs103_defconfig

* For AXS101 Software Development Platform:

        $ make ARCH=arc axs101_defconfig

Now build Linux image:

    $ make ARCH=arc

`vmlinux` kernel image is ready.

Please note, that default configurations for ARC Linux are not a
run-on-everything configuration. Many critical hardware parameters like cache
characteristics, RAM size, etc are hardcoded into kernel configuration and has
to be edited to match target hardware. Also peripheral devices may need
additional drivers and entry in kernel device tree.
