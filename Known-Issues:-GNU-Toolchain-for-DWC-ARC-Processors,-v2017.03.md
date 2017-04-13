### 9001123869: Debugging using Ashling Opella XD not working from GNU IDE on Windows

#### Description: 
Debugging using Ashling Opella-XD Probe is not working when used from the GNU IDE on  Windows hosts.   This is seen intermittently on various development platforms and seems to be timing related

#### Workaround: 
If you need to use Ashling Probe we recommend debugging from the command line. 
 
***

### 9000631432: Deja-gnu failures with options -flto and -fno-fat-lto-objects

#### Description: 
Some deja-gnu GCC tests fail for uClibc toolchain when using the combination of -flto and -fno-fat-lto-objects options. 

#### Workaround: 
Don't use -fno-flat-objects option when compiling with FTO.
 
***

### 9000658992: GDB for Linux complains about missing SO symbols with sysroot set

#### Description: 
When debugging user space programs on Linux via GDB, users may notice GDB warning messages indicating "Could not load shared symbols for <program name>."  This warning happens when gdbserver is invoked with non-full path for the target binary, for example `gdbserver :10000 hello`. Gdbserver works fine with this invocation and resolves the binary location using PATH however the GDB client emits the warning. 

There are no negative effects from these messages and debugging works fine.

#### Workaround: 
Start gdbserver with full path to target program, for example `gdbserver :10000 /usr/bin/hello`.  

***


###In addition to internally found issues listed above, you can browse through community reported Issues against various components: 
- Toolchain [Issues](https://github.com/foss-for-synopsys-dwc-arc-processors/toolchain/issues)
- GCC [Issues](https://github.com/foss-for-synopsys-dwc-arc-processors/gcc/issues)
- Binutils & GDB [Issues](https://github.com/foss-for-synopsys-dwc-arc-processors/binutils-gdb/issues)
- OpenOCD [Issues](https://github.com/foss-for-synopsys-dwc-arc-processors/openocd/issues)
- IDE [Issues](https://github.com/foss-for-synopsys-dwc-arc-processors/arc_gnu_eclipse/issues)