# Task State Segment (TSS) in Alpha OS

The Task State Segment (TSS) is a crucial component in the x86 architecture for managing task switching. This document provides an in-depth explanation of what a TSS is, its significance, and how it is implemented in the Alpha OS project.

## Table of Contents

- [Introduction](#introduction)
- [Theory of Task State Segment (TSS)](#theory-of-task-state-segment-tss)
- [Implementation of TSS in Alpha OS](#implementation-of-tss-in-alpha-os)
- [Conclusion](#conclusion)

## Introduction

The Task State Segment (TSS) is a special data structure used by the x86 CPU to store information about a task. It is primarily used for hardware task switching and handling interrupts and exceptions. The TSS allows the CPU to save the state of a task and restore it later, enabling smooth context switching between tasks.

## Theory of Task State Segment (TSS)

### What is a TSS?

A Task State Segment (TSS) is a data structure that contains the state of a task, including the CPU registers, stack pointers, segment selectors, and other critical information. The TSS is used by the CPU to perform task switching, which involves saving the state of the current task and loading the state of the next task.

### Why is TSS Used?

The TSS is used for several purposes:

1. **Task Switching**: The TSS facilitates hardware-based task switching by allowing the CPU to save the state of the current task and load the state of the next task.
2. **Interrupt Handling**: The TSS is used to handle interrupts and exceptions, ensuring that the CPU can switch to an appropriate handler and then return to the original task.
3. **Privilege Level Switching**: The TSS helps in switching between different privilege levels (e.g., from user mode to kernel mode) by managing the stack pointers for different privilege levels.

### Structure of TSS

The TSS contains several fields that store the state of a task. These fields include:

- **General Purpose Registers**: EAX, EBX, ECX, EDX, ESI, EDI, ESP, EBP
- **Segment Selectors**: CS, DS, SS, ES, FS, GS
- **Instruction Pointer**: EIP
- **Flags Register**: EFLAGS
- **Stack Pointers**: Stack pointers for different privilege levels (SS0, ESP0, SS1, ESP1, SS2, ESP2)
- **I/O Map Base Address**: Address of the I/O permission bitmap

### TSS Descriptor

A TSS descriptor is a special entry in the Global Descriptor Table (GDT) that points to the TSS. The CPU uses the TSS descriptor to locate the TSS during task switching.

## Implementation of TSS in Alpha OS

The TSS is implemented in Alpha OS using assembly language. The implementation includes functions for loading the TSS and setting up the TSS descriptor in the GDT.

### TSS Assembly Code

The TSS assembly code in Alpha OS is defined in the `tss.asm` file. The main function, `tss_load`, loads the TSS segment into the TR (Task Register) using the `ltr` instruction.

```assembly name=tss.asm
section .asm

global tss_load

tss_load:
    push    ebp
    mov     ebp, esp
    mov     ax, [ebp + 8]                   ; TSS Segment
    ltr     ax
    pop     ebp
    ret
```

#### Explanation of `tss_load`

1. **Push EBP and Move ESP to EBP**: The function begins by saving the base pointer (EBP) and setting the stack pointer (ESP) to EBP.
2. **Load TSS Segment into AX**: The TSS segment selector is loaded into the AX register from the stack.
3. **Load TSS Segment into TR**: The `ltr` (Load Task Register) instruction loads the TSS segment selector into the Task Register (TR).
4. **Pop EBP and Return**: The function restores the base pointer (EBP) and returns to the caller.

### Setting Up the TSS Descriptor

To set up the TSS descriptor in the GDT, the following steps are performed:

1. **Define TSS Structure**: Define the TSS structure in memory, including all the necessary fields.
2. **Create TSS Descriptor**: Create a TSS descriptor in the GDT that points to the TSS structure.
3. **Load TSS**: Use the `tss_load` function to load the TSS segment into the Task Register (TR).

## Conclusion

The Task State Segment (TSS) is an essential component for task switching, interrupt handling, and privilege level management in the x86 architecture. By implementing the TSS in Alpha OS, the operating system can efficiently manage task switching and handle interrupts and exceptions. The assembly code provided in the `tss.asm` file demonstrates how to load the TSS segment, enabling smooth context switching between tasks.

For more details, refer to the [tss.asm](https://github.com/ZiplEix/alpha-OS/blob/master/src/task/tss.asm) file in the repository.