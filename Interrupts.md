# Interrupts in Alpha OS

Interrupts are a crucial feature in any operating system, allowing the CPU to respond to asynchronous events such as hardware signals or software conditions. This document provides an overview of Programmable Interrupts and how they are utilized in the Alpha OS project.

## Table of Contents

- [Introduction](#introduction)
- [Programmable Interrupts](#programmable-interrupts)
- [Interrupt Descriptor Table (IDT)](#interrupt-descriptor-table-idt)
- [Implementation in the Bootloader](#implementation-in-the-bootloader)
- [Initialization in the Kernel](#initialization-in-the-kernel)
- [Conclusion](#conclusion)

## Introduction

Interrupts allow the processor to temporarily halt its current execution and execute a specific piece of code in response to an event. This mechanism is essential for handling hardware events such as keyboard presses, mouse movements, or system calls from software.

## Programmable Interrupts

Programmable Interrupts are a type of interrupt that can be controlled and managed by the operating system. They offer flexibility in handling various hardware and software events. The two main components involved in managing interrupts are:
1. **Interrupt Vector Table (IVT)**: Used in real mode, contains pointers to interrupt service routines.
2. **Interrupt Descriptor Table (IDT)**: Used in protected mode, contains descriptors for interrupt service routines.

## Interrupt Descriptor Table (IDT)

The IDT is a data structure used by the x86 architecture to define the handlers for interrupts and exceptions. Each entry in the IDT is an interrupt descriptor that contains the address of an interrupt service routine (ISR).

### IDT Structure

Here is the structure of an IDT entry:

```c
struct idt_desc {
    uint16_t offset_1; // Offset bits 0..15
    uint16_t selector; // Selector in the GDT
    uint8_t zero;      // Always 0 (does nothing)
    uint8_t type_attr; // Descriptor type and attributes
    uint16_t offset_2; // Offset bits 16..31
} __attribute__((packed));
```

### IDTR Structure

The IDTR (IDT Register) is a special register that holds the base address and limit of the IDT.

```c
struct idtr_desc {
    uint16_t limit; // Size of the IDT - 1
    uint32_t base;  // Base address of the start of the IDT
} __attribute__((packed));
```

### IDT Initialization

The IDT is initialized in the `idt_init` function:

```c
void idt_init() {
    memset(idt_descriptors, 0, sizeof(idt_descriptors));
    idtr_descriptor.limit = sizeof(idt_descriptors) - 1;
    idtr_descriptor.base = (uint32_t) idt_descriptors;

    for (int i = 0; i < ALPHAOS_TOTAL_INTERRUPTS; i++) {
        idt_set(i, no_interrupt);
    }

    idt_set(0, idt_zero);
    idt_set(0x21, int21h);

    // Load the IDT
    idt_load(&idtr_descriptor);
}
```

## Implementation in the Bootloader

The bootloader is responsible for setting up the initial environment, but it does not directly handle the IDT. The IDT is set up by the kernel after transitioning to protected mode.

## Initialization in the Kernel

The kernel initializes the IDT as part of its startup sequence. Here is the relevant portion from `kernel.c`:

```c
void kernel_main() {
    terminal_init();

    print("Hello, World!\\ntest");

    memset(gtd_real, 0, sizeof(gtd_real));
    gdt_structured_to_gdt(gtd_real, gdt_structured, ALPHAOS_TOTAL_GDT_SEGMENTS);

    // Load the GDT
    gdt_load(gtd_real, sizeof(gtd_real));

    // init the heap
    kheap_init();

    // Init the file system
    fs_init();

    // search and init disks
    disk_search_and_init();

    // Init interrupt descriptor table
    idt_init();

    // Setup the TSS
    memset(&tss, 0, sizeof(tss));
    tss.esp0 = 0x600000;
    tss.ss0 = KERNEL_DATA_SELECTOR;

    // Load the TSS
    tss_load(0x28);

    // Setup paging
    kernel_chunk = paging_new_4gb(PAGING_IS_WRITABLE | PAGING_IS_PRESENT | PAGING_ACCESS_FROM_ALL);

    // Switch to the kernel paging chunk
    paging_switch(paging_4gb_chunk_get_directory(kernel_chunk));

    // Enable paging
    enable_paging();

    // Enable the system interrupts
    // enable_interrupts();

    struct process *process;
    int res = process_load("0:/blank.bin", &process);
    if (res != ALPHAOS_ALL_OK) {
        panic("Failed to load blank.bin");
    }

    task_run_first_ever_task();

    while (1) {}
}
```

### Explanation of Initialization Order

1. **Terminal Initialization**: Initializes the terminal for text output.
2. **GDT Setup**: Configures the Global Descriptor Table (GDT) for memory segmentation.
3. **Heap Initialization**: Sets up the kernel heap for dynamic memory allocation.
4. **File System Initialization**: Initializes the file system for handling files.
5. **Disk Initialization**: Searches and initializes disks.
6. **IDT Initialization**: Sets up the Interrupt Descriptor Table for handling interrupts.
7. **TSS Setup**: Configures the Task State Segment (TSS) for task switching.
8. **Paging Setup**: Initializes paging to manage memory protection and allocation.
9. **Enable Paging**: Activates the paging mechanism.
10. **Process Loading**: Loads the first process to be executed.
11. **First Task Execution**: Starts the first task.

## Conclusion

Interrupts are a fundamental part of the Alpha OS, allowing the CPU to handle asynchronous events efficiently. The IDT is a critical data structure for managing interrupt handlers, and its initialization is a key part of the kernel's startup sequence. By following this structured approach, Alpha OS ensures that interrupts are handled correctly, enabling responsive and reliable system operation.

For more details, refer to the [idt.c](https://github.com/ZiplEix/alpha-OS/blob/master/src/idt/idt.c), [idt.h](https://github.com/ZiplEix/alpha-OS/blob/master/src/idt/idt.h), and [kernel.c](https://github.com/ZiplEix/alpha-OS/blob/master/src/kernel.c) files in the repository.