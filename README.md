# What is this?

This project runs my [RISC-V emulator library](https://github.com/atoomnetmarc/RISC-V-emulator) on an ARM Cortex-M0+ microcontroller (SAMD21). It is made for boards that are compatible with the [Adafruit Metro M0 Express](https://www.adafruit.com/product/3505). It is the little brother of [RISC-V-emulator-AVR](https://github.com/atoomnetmarc/RISC-V-emulator-AVR).

The purpose is simple: prove that the emulator for 8-bit AVR also runs on a Cortex-M0+. You only need the board: no external RAM, SPI flash, SD card or display.

# Memory layout

The RISC-V program is a byte array in the flash of the microcontroller ([src/firmware.c](src/firmware.c)). The emulated RAM is an 8 KiB array in the internal SRAM ([include/memory.h](include/memory.h)).

| Name | Address    | Length | Note                                        |
| ---- | ---------- | ------ | ------------------------------------------- |
| UART | 0x10000000 |        | Writes are forwarded to the native USB CDC. |
| ROM  | 0x20000000 |        | Compiled-in firmware array.                 |
| RAM  | 0x80000000 | 8 KiB  | Internal SRAM.                              |

# How do I make RV32I programs?

Compile an RV32I program with GCC and these settings:

| Setting | Value  |
| ------- | ------ |
| mabi    | ilp32  |
| march   | rv32i  |
| mcmodel | medlow |

Link the program at 0x20000000, with its first instruction at the start of the ROM. Then convert the binary to a C array and put it in [src/firmware.c](src/firmware.c).

# How do I make it work?

1. Choose an environment in [platformio.ini](platformio.ini) with the extensions that your program needs. For example, `mzeroUSB_RV32I` has only the base instructions and `mzeroUSB_RV32IMAZicsr` adds M, A and Zicsr.
2. Compile this code with PlatformIO in Visual Studio Code.
3. Upload the firmware with an ATMEL-ICE. For another programmer, change `upload_protocol` in `platformio.ini`.
4. Power on the board and open a serial monitor on the native USB port (115200 baud, 8N1).

The emulator runs your program from address 0x20000000. Everything that the program writes to the UART appears in the serial monitor.

# License

My code has the Apache License, Version 2.0.

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
