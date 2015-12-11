This document describes how to use GNU tools for ARC with EM Starter Kit.


# Prerequisites

## Windows
Software installer for Windows can be downloaded
[here](https://github.com/foss-for-synopsys-dwc-arc-processors/arc_gnu_eclipse/releases).
It includes GNU tools, OpenOCD and Eclipse IDE with required ARC GNU plugins
pre-installed.

## Linux
Toolchain for Linux hosts can be downloaded from the [GNU Toolchain Releases
page](https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/releases)
as a prebuilt package.

Starting from 2015.06 release there is a complete tarball for Linux that, like
its Windows counterpart includes toolchain, IDE and OpenOCD. Before 2015.06
release there was only a pure toolchain distributable, which included GNU tools
only. OpenOCD should be built separately. Documentation is available in
[OpenOCD GitHub
repository](https://github.com/foss-for-synopsys-dwc-arc-processors/openocd/blob/arc-0.9-dev-2015.12/doc/README.ARC).


# Building an application

To learn how to build and debug application with Eclipse IDE, please use IDE
User Guide:
https://github.com/foss-for-synopsys-dwc-arc-processors/arc_gnu_eclipse/wiki .

Different core templates in EM Starter Kit use different memory maps, and
custom linker scripts are required to compile applications that work properly
on those configurations. This "toolchain" repository includes memory maps for
all supported EM Starter Kit versions and configurations. They can be found at
https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/tree/arc-staging/extras/em_starter_kit

For example for EM Starter Kit v2 EM5D to build an application:

    $ cp -a toolchain/extras/em_starter_kit/sk2_em5d.x memory.x
    $ arc-elf32-gcc -Wl,-marcv2elfb --specs=nosys.specs -mcpu=arcem -O2 -g \
        -mcode-density -mno-div-rem -mswap -mnorm -mmpy-option=6 \
	-mbarrel-shifter test.c -o test.elf

Here is the list of compiler flags corresponding to particular CPUs:

EM SK |  CPU   | Flags
------|--------|------
  v1  | EM4    | -mcpu=arcem -mcode-density -mdiv-rem -mswap -mnorm -mmpy-option=6 -mbarrel-shifter
  v1  | EM6    | -mcpu=arcem -mcode-density -mdiv-rem -mswap -mnorm -mmpy-option=6 -mbarrel-shifter
  v2  | EM5D   | -mcpu=arcem -mcode-density -mno-div-rem -mswap -mnorm -mmpy-option=6 -mbarrel-shifter
  v2  | EM7D   | -mcode-density -mno-div-rem -mswap -mnorm -mmpy-option=6 -mbarrel-shifter
  v2  | EM7DFPU| -mcode-density -mno-div-rem -mswap -mnorm -mmpy-option=6 -mbarrel-shifter -mfpu=fpuda
  v3  | EM7D   | -mcpu=arcem -mcode-density -mdiv-rem -mswap –mnorm -mmpy-option=6 -mbarrel-shifter
  v3  | EM9D   | -mcpu=arcem -mcode-density -mdiv-rem -mswap –mnorm -mmpy-option=6 -mbarrel-shifter -mfpu=fpus_all
  v3  | EM11D  | -mcpu=arcem -mcode-density -mdiv-rem –mswap –mnorm -mmpy-option=6 -mbarrel-shifter -mfpu=fpuda


# Running an application with OpenOCD

## Starting OpenOCD

Start OpenOCD:

    # On Linux (for manually built OpenOCD):
    $ openocd  -c 'gdb_port 49101' -f board/snps_em_sk.cfg

    # On Linux (for prebuilt OpenOCD from IDE package):
    $ $ide_dir/bin/openocd -s $ide_dir/share/openocd/scripts \
        -c 'gdb_server 49101' -f board/snps_em_sk.cfg

    @rem on Windows:
    > openocd -s C:\arc_gnu\share\openocd\scripts -c 'gdb_server 49101' ^
      -f board\snps_em_sk.cfg

OpenOCD will be waiting for GDB connections on TCP port specified as an
argument to `gdb_server` command, in this example it is 49101. When `gdb_port`
command hasn't been specified, OpenOCD will use its default port, which is
3333, however this port might be already occupied by some other software. In
our experience we had a case, where port 3333 has been occupied, however
no error messages has been printed but OpenOCD and GDB wasn't printing anything
useful as well, instead it was just printing some ambiguous error messages
after timeout. In that case another application was occupying TCP port only on
localhost address, thus OpenOCD was able to start listening on other IP
addresses of system, and it was possible to connect GDB to it using that
another IP address. Thus it is recommended to use TCP ports which are unlikely
to be used by anything, like 49001-49150, which are not assigned to any
application.

OpenOCD can be closed by CTRL+C. It is also possible to start OpenOCD from Eclipse
as an external application.


## Connecting GDB to OpenOCD

Write a sample application:
```c
/* simple.c */
int main(void) {
    int a, b, c;
    a = 1;
    b = 2;
    c = a + b;
    return c;
}
```

Compile it -refer to "Building application" section for details, creation of
memory.x is not shown in this example:

    $ arc-elf32-gcc -Wl,-marcv2elfb --specs=nosys.specs -mcpu=arcem -O2 -g \
        -mcode-density -mno-div-rem -mswap -mnorm -mmpy-option=6 \
	-mbarrel-shifter simepl.c -o simple_sk2_em5d.elf

Start GDB, connect to target and run it:

    $ arc-elf32-gdb --quiet simple_sk2_em5d.elf
    # Connect. Replace 3333 with port of your choice if you changed it when starting OpenOCD
    (gdb) target remote :3333
    # Increase timeout, because OpenOCD sometimes can be slow
    (gdb) set remotetimeout 15
    # Load application into target
    (gdb) load
    # Go to start of main function
    (gdb) tbreak main
    (gdb) continue
    # Resume with usual GDB commands
    (gdb) step
    (gdb) next
    # Go to end of the application
    (gdb) tbreak exit
    (gdb) continue
    # For example, check exit code of application
    (gdb) info reg r0

Execution should stop at function `exit`. Value of register `r0` should be `3`.


# Known Issues and Limitations

- Out of the box it is impossible to perform any input/output operations, like
  printf, scanf, file IO, etc.
    - When using an nSIM hostlink (GCC option `--specs=nsim.specs`), calling
      any of those function in application will result in a hang (unhandled
      system call to be exact).
    - When using libnosys (`--specs=nosys.specs`), standard IO functions will
      simply do nothing - they will set `errno = ENOSYS` and return -1 at most.
    - It is possible to use UART for text console I/O operations, but that is
      not implemented by default in GNU toolchain. Consult EM Starter Kit
      documentation and examples for details.
- Bare metal applications has nowhere to exit, and default implementation of
  exit is an infinite loop. To catch exit from application you should set
  breakpoint at function `exit` like in the example.

