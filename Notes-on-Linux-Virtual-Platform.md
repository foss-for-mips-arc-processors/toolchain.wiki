How to Build Linux Kernel with GNU Tools
============================================


Notes on Kernel for nSIM Virtual Platform in Headless Mode
----------------------------------------------------------

Default configuration for nSIM Virtual Platform contains drivers for Pixel
Graphics Unit, PS/2-like input and UART16550 terminal. None of drivers will
work with Platform built in headless mode - they will attempt to access memory
at unmapped addresses. In kernel configuration disable `INPUT_KEYBOARD`,
`INPUT_MOUSE`, `SERIAL_8250` and frame buffer device `FB`.
