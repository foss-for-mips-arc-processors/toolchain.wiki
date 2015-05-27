Formatting convention of shell examples:
- command lines that start with `$` mean a normal command.
- command lines that start with `#` mean commands that should be run as root.
  Most often you can simply use `sudo`.
- command lines that start with `[arclinux] #` mean commands that should be run
  on the Linux for ARC target.
- command lines that start with `(gdb)` mean command that are run in the GDB.

Examples:

    $ whoami
    akolesov

    # whoami
    root

    [arclinux] # uname -m
    arc

    (gdb) show arch
    The target architecture is set automatically (currently ARC600)
