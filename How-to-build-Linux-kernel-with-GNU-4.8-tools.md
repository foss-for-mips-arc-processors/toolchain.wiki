How to Build Linux Kernel with ARC GNU Toolchain 4.8
====================================================

This document assumes that the development host system is Ubuntu 12.04 LTS (x86_64) and target hardware is one of the DesignWare ARC supported FPGA developments systems like ML509 or HAPS.

1. Install prerequisites
```
# apt-get install libgmp-dev libmpfr-dev texinfo byacc flex libncurses5-dev zlib1g-dev libexpat1-dev libx11-dev libmpc-dev texlive build-essential
```

2. Clone sources. SRC_ROOT is a directory where toolchain sources are located.
```
$ mkdir -p $SRC_ROOT
$ cd $SRC_ROOT
$ git clone git://github.com/foss-for-synopsys-dwc-arc-processors/cgen.git
$ git clone git://github.com/foss-for-synopsys-dwc-arc-processors/binutils.git
$ git clone git://github.com/foss-for-synopsys-dwc-arc-processors/gcc.git
$ git clone git://github.com/foss-for-synopsys-dwc-arc-processors/gdb.git
$ git clone git://github.com/foss-for-synopsys-dwc-arc-processors/newlib.git
$ git clone git://github.com/foss-for-synopsys-dwc-arc-processors/uClibc.git
$ git clone git://github.com/foss-for-synopsys-dwc-arc-processors/linux.git
$ git clone git://github.com/foss-for-synopsys-dwc-arc-processors/toolchain.git
$ git clone git://github.com/foss-for-synopsys-dwc-arc-processors/arc_initramfs_archives.git
```

3. Checkout toolchain version.
```
$ cd toolchain
$ git checkout arc_4_8-toolchain-dev
```

4. Build uClibc toolchain. INSTALL_ROOT is a directory where toolchain is installed. Refer to `./build-all.sh --help` for additional options.
```
$ ./build-all.sh --no-elf32 --install-dir $INSTALL_ROOT
```

5. When toolchain has finished building and installing, add it to PATH.
```
$ export PATH=$INSTALL_ROOT/bin:$PATH
```

6. Untar default ramfs. It cannot be used with latest kernel as is, and _must_ be updated.
```
$ cd $SRC_ROOT
$ tar xzf arc_initramfs_archives/arc_initramfs_10_2012_dyn_dev.tgz
$ rm -f arc_initramfs/bin/busybox*
```

7. Add latest shared libraries to ramfs. Remove libstdc++ if you don't need it, it is very large and consumes a lot of space.
```
$ rm -f arc_initramf/lib/*so*
$ cp -rvfd $INSTALL_ROOT/arc-linux-uclibc/lib/*.so* arc_initramfs/lib
$ rm -rf arc_initramfs/lib/*stdc*
```

7. Get Busybox, configure it, build and install.
```
$ rm -f arc_initramfs/bin/busybox*
$ wget http://busybox.net/downloads/busybox-1.21.0.tar.bz2
$ tar xjf busybox-1.21.0.tar.bz2
$ cd busybox-1.21.0
$ make defconfig
$ sed \
    -e 's/CONFIG_PING6=y/# CONFIG_PING6 is not set/' \
    -e 's/CONFIG_FEATURE_IPV6=y/# CONFIG_FEATURE_IPV6 is not set/' \
    -e 's/CONFIG_FEATURE_PREFER_IPV4_ADDRESS=y/# CONFIG_FEATURE_PREFER_IPV4_ADDRESS is not set/' \
    -e 's/CONFIG_FEATURE_IFUPDOWN_IPV6=y/# CONFIG_FEATURE_IFUPDOWN_IPV6 is not set/' \
    -e 's/CONFIG_TRACEROUTE6=y/# CONFIG_TRACEROUTE6 is not set/' \
    -e 's/CONFIG_CROSS_COMPILER_PREFIX=""/CONFIG_CROSS_COMPILER_PREFIX="arc-linux-uclibc-"/' \
    -e 's|CONFIG_PREFIX="./_install"|CONFIG_PREFIX="../arc_initramfs"|' \
    -i .config 
$ make
$ make install
```

8. Configure and build kernel image.
```
$ cd $SRC_ROOT/linux
$ make ARCH=arc defconfig
$ sed -i -e 's/CONFIG_CROSS_COMPILE="arc-elf32-"/CONFIG_CROSS_COMPILE="arc-linux-uclibc-"/' .config
$ make ARCH=arc
```

9. `vmlinux` is ready!

Please note, that default configuration for ARC Linux is not a run-on-everything configuration. Many critical hardware parameters like cache characteristics, RAM size, etc are hardcoded into kernel configuration and need to be edited to match target hardware. Also peripheral devices may need additional drivers.
