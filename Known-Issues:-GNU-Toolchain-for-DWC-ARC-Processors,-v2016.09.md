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

### 9001032375: Debugger options are not displayed while debugging through IDE on Ubuntu
#### Description: 
In 'Debug Configurations' dialog of IDE it is possible to choose ARC GDB Server to be used for 'ARC C/C++ application' configuration. For each available server there are some specific options which should be displayed only if this server is chosen. However, when changing ARC GDB Server's value on Ubuntu, these options do not appear.

#### Workaround: 
Select ARC GDB server, press 'Apply', then close debug configuration dialog and open it again. This way
all the necessary fields become visible.

***