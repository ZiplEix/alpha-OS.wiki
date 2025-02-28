# Enabling the A20 Line

The A20 line is an address line used in x86 processors to access memory beyond the 1 MB limit. To allow the operating system to fully utilize the available memory, it is essential to enable this line. This documentation explains how the Alpha OS bootloader enables the A20 line.

## Table of Contents

- [Introduction](#introduction)
- [Why Enable the A20 Line](#why-enable-the-a20-line)
- [Methods to Enable the A20 Line](#methods-to-enable-the-a20-line)
- [Implementation in the Bootloader](#implementation-in-the-bootloader)
- [Conclusion](#conclusion)

## Introduction

The A20 line is disabled by default for compatibility reasons with older DOS software that expects memory beyond 1 MB to be inaccessible. However, modern systems require access to the entire available memory, making it necessary to enable the A20 line.

## Why Enable the A20 Line

Enabling the A20 line allows the processor to access the entire memory range available on the system, beyond the 1 MB limit. This is particularly important for modern operating systems that use larger address spaces and take advantage of extended memory.

## Methods to Enable the A20 Line

There are several methods to enable the A20 line:

1. **Keyboard Controller**: Use the keyboard controller to activate the A20 line.
2. **Fast A20 Port**: Use the Fast A20 port to activate the A20 line.
3. **BIOS**: Use BIOS functions to activate the A20 line.

## Implementation in the Bootloader

In the Alpha OS bootloader, the method used to enable the A20 line is implemented as follows:

```assembly
enable_a20:
    in al, 0x64
    test al, 0x02
    jnz enable_a20_wait
enable_a20_wait:
    in al, 0x64
    test al, 0x02
    jnz enable_a20_wait
    mov al, 0xD1
    out 0x64, al
enable_a20_wait_2:
    in al, 0x64
    test al, 0x02
    jnz enable_a20_wait_2
    mov al, 0xDF
    out 0x60, al
    ret
```

This code uses the keyboard controller to enable the A20 line. Here is a step-by-step explanation:

1. Wait for the keyboard controller's output buffer to be ready.
2. Send the `0xD1` command to port `0x64` to prepare for enabling the A20 line.
3. Wait for the keyboard controller's output buffer to be ready again.
4. Send the `0xDF` command to port `0x60` to enable the A20 line.

## Conclusion

Enabling the A20 line is a crucial step in the initial system setup to allow access to the entire available memory. By using the keyboard controller, the Alpha OS bootloader ensures that the A20 line is enabled before switching to protected mode and loading the kernel.

For more details, refer to the [boot.asm](https://github.com/ZiplEix/alpha-OS/blob/master/src/boot/boot.asm) file in the repository.
