# Transition from Assembly to C

In the Alpha OS project, the bootloader is written in assembly language and is responsible for initializing the system and setting up the environment to execute the kernel, which is written in C. This document provides an overview of the process and explains how the transition from assembly code to C code is accomplished.

## Table of Contents

- [Introduction](#introduction)
- [Bootloader Initialization](#bootloader-initialization)
- [Setting Up the Stack](#setting-up-the-stack)
- [Loading the Kernel](#loading-the-kernel)
- [Jumping to the Kernel](#jumping-to-the-kernel)
- [Kernel Entry Point](#kernel-entry-point)
- [Conclusion](#conclusion)

## Introduction

The bootloader is the first piece of code that runs when the system starts. It is responsible for performing the initial setup and loading the kernel into memory. Once the kernel is loaded, the bootloader transfers control to it. The kernel, written in C, takes over and continues the system initialization process.

## Bootloader Initialization

The bootloader starts in real mode (16-bit) and performs the following steps:

1. Sets up the BIOS Parameter Block and FAT16 header.
2. Initializes the Global Descriptor Table (GDT).
3. Switches to protected mode (32-bit).

These steps are crucial to prepare the system for executing the kernel.

## Setting Up the Stack

Before transferring control to the kernel, the bootloader sets up the stack. The stack is a region of memory used for storing function call information, local variables, and return addresses. Setting up the stack is essential for the proper execution of C code.

```assembly
cli                                       ; Disable interrupts
mov     ax, 0x00
mov     ds, ax
mov     es, ax
mov     ss, ax
mov     sp, 0x7C00                        ; Set up stack pointer
sti                                       ; Enable interrupts
```

## Loading the Kernel

The bootloader reads the kernel from the disk and loads it into memory. This process involves reading the kernel image sector by sector and copying it to a specific memory location.

```assembly
[BITS 32]
load32:
    mov     eax, 1
    mov     ecx, 100
    mov     edi, 0x0100000
    call    ata_lba_read
    jmp     CODE_SEG:0x0100000
```

## Jumping to the Kernel

After loading the kernel into memory, the bootloader jumps to the kernel's entry point. The entry point is the address where the kernel's execution begins. This address is typically defined in the kernel's linker script.

```assembly
jmp     CODE_SEG:0x0100000
```

## Kernel Entry Point

The kernel's entry point is usually a function written in C. This function is called by the bootloader, and it continues the system initialization process.

```c name=kernel.c
#include "kernel.h"

void kernel_main() {
    // Initialize kernel components
    // ...
    while (1) {
        // Kernel main loop
    }
}
```

The kernel's entry point function (`kernel_main` in this case) is responsible for initializing various kernel components and entering the main loop. This function is the starting point for the C code execution.

## Conclusion

The transition from assembly code to C code in the Alpha OS project involves several steps, including setting up the stack, loading the kernel, and jumping to the kernel's entry point. The bootloader, written in assembly, performs the initial setup and prepares the system for executing the kernel, which is written in C. This process allows the kernel to take over and continue the system initialization and operation.

For more details, refer to the [boot.asm](https://github.com/ZiplEix/alpha-OS/blob/master/src/boot/boot.asm) and [kernel.c](https://github.com/ZiplEix/alpha-OS/blob/master/src/kernel.c) files in the repository.