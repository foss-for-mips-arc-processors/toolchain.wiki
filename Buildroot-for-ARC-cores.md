Buildroot is an open source project (essentially set of smart Makefiles) that automates the process of (optionally) building a tool-chain, downloading and cross-compiling various packages (including the kernel) and combining those into a binary image which can be run on target.

This article will focus on helping ARC users to get built images of filesystems and Linux kernel for ARC cores.

# Requirements

Buildroot is meant to be run on Linux host and because of that fact to proceed with instructions below it is necessary to have access to Linux-powered host computer (be it laptop, desktop or remote server) or virtual machine (for example VirtulBox or VMWare player).

Most probably Linux host user has access to doesn't have all required software packages installed. This means that there will be a need to install new software packages on the machine which in its turn requires rood/administrator privileges. That's why for starters it might be useful and definitely it's very safe to setup virtual machine (it's possible even if user already uses Linux host).

Two most popular virtual machines available free of charge are VirtualBox from Oracle ([Installing VirtualBox and extension packs](https://www.virtualbox.org/manual/ch01.html#intro-installing)) and VMWare Player ([VMware Player Documentation](https://www.vmware.com/support/pubs/player_pubs.html)).

Once virtual machine is installed Linux distribution of choice has to be installed as a guest OS in virtual machine. Please follow instructions provided for your virtual machine.

We recommend to use either Ubuntu LTS (as of writing this is 14.04) or CentOS 6 or 7.
These distributions have pretty long life cycle (Ubuntu 14.04 will be supported by Canonical until April 2019, CentOS 6 will reach end of life in November 2020 and CentOS 7 in June 2024) so they will be around for quite some time and user may expect instructions below to work through all this time.

# Prerequisites

Please refer to Buildroot documentation and in particular section [System requirements](http://buildroot.uclibc.org/downloads/manual/manual.html#requirement) that lists mandatory and optional packages needed for successful completion of Buildroot execution.

Depending on Linux distribution installed on development host procedure of package installation will differ.
On RedHat-based distros (RedHat, CentOS, Fedora etc) user needs to run:
```bash
yum install -y subversion binutils bzip2 gcc gcc-c++ gawk gettext flex ncurses-devel zlib-devel make patch unzip perl-ExtUtils-MakeMaker glibc glibc-devel glibc-static quilt ncurses-lib sed sdcc intltool sharutils bison wget
```

On Debian-based distros (Debian, Ubuntu, Mint etc) user needs to run:
```bash
sudo apt-get install build-essential subversion libncurses5-dev zlib1g-dev gawk gcc-multilib flex git-core gettext libssl-dev
```

# Getting Buildroot

Download latest official Buildroot release tarball from [http://buildroot.uclibc.org/download.html](http://buildroot.uclibc.org/download.html) (as of this writing it is version 2015.02).
```bash
$ wget http://buildroot.uclibc.org/downloads/buildroot-2015.02.tar.gz
$ tar -xf buildroot-2015.02.tar.gz
```

# Configuring Buildroot

Now it is required to configure Buildroot so it generates executables for desired hardware, select origin of Linux kernel sources, its version and defconfig name, software packages to be built as well.

Below is a step-by-step Buildroot configuration guide with screen-shots:
```bash
$ cd buildroot-2015.02
$ make menuconfig
```

## Select target architecture

Go to Target options -> Target Architecture

[[images/buildroot/01.png]]
[[images/buildroot/02.png]]

## Select target architecture

Little-endian or big-endian ARC

[[images/buildroot/03.png]]
[[images/buildroot/04.png]]

## Select preferred version of ARC core

As of this writing following ARC cores are supported:
 * ARC 750D
 * ARC 770D
 * ARC HS38

[[images/buildroot/05.png]]

## Modify toolchain configuration
To do it first return to the main menu with exit "button" until you're at the top-level menu and navigate to "Toolchain" sub-menu.

[[images/buildroot/06.png]]

There're lots of options to enable. You only need to select either one if you do need it.

For example if you need C++ compiler then select *Enable C++ support*.
Some packages that you can build with Buildroot may require support of particular features of toolchain so if that requirement is not met you'll need to go back to toolchain configuration to enable a missing feature.

As soon as this step is complete it's possible to build toolchain only. Just exit configuration utility saving your new configuration and issue `make toolchain` command in console.

## Select software packages to be built

Buildroot has more than 1200 packages available that user may build with 1 mouse click.
Go to "Target packages" and select packages you need.

[[images/buildroot/11.png]]

## Configure Linux kernel to be built

If there's a need to build not only toolchain and software packages but Linux kernel as well it is possible to do automatically with Buildroot.

Go to "Kernel" sub-menu, enable kernel building...

[[images/buildroot/07.png]]

Select version, and output format.

If you're going to use JTAG to load built kernel image onto the target then select ***vmlinux***. If you're going to load kernel via U-Boot then select ***uImage***.

[[images/buildroot/08.png]]

## Filesystem images

Depending on your use-case you may need different type of filesystem image.

[[images/buildroot/09.png]]

The most common use-cases are:

 1. Initial RAM filesystem built linked into Linux kernel.<br>
This builds filesystem in the same binary together with kernel itself and so user will need to load only one file on target and execute it. No additional storage is required in this case.

 2. jffs2 root filesystem<br>
This is used for putting root filesystem on embedded flash media on the target

 3. tar the root filesystem<br>
This will generate a tarball with full copy of root filesystem. Contents could be extracted for example on removable device (Sd/MMC-card, USB-flash drive or external HDD) and then attached to the target.

# Building everything

Once user is done with configuration it's time to execute a build process.
This is done as simple as issing `make` command in terminal.

After build process is finished, results could be found in ```output/images/```.

Note that buildroot also downloads tarballs with sources and this may take significantly longer compared to building itself especially if your internet connection is slow.

To address mentioned problem user may use so-called offline build. First user downloads all sources with `make source` command and then building itself could be done without connection to internet at all.