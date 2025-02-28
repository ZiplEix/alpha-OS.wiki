# Memory Paging in Alpha OS

Memory paging is a memory management scheme that eliminates the need for contiguous allocation of physical memory. This document provides an overview of what memory paging is, why it is useful, and how it is implemented in the Alpha OS project.

## Table of Contents

- [Introduction](#introduction)
- [What is Memory Paging](#what-is-memory-paging)
- [Benefits of Memory Paging](#benefits-of-memory-paging)
- [Paging Implementation in Alpha OS](#paging-implementation-in-alpha-os)
- [Conclusion](#conclusion)

## Introduction

Memory paging is a technique used by operating systems to manage memory more efficiently. It allows the physical address space of a process to be non-contiguous, which helps in better utilization of memory and simplifies memory allocation.

## What is Memory Paging

Memory paging divides the virtual address space of a process into fixed-size pages, typically 4 KB each. Correspondingly, physical memory is divided into page frames of the same size. The operating system maintains a page table for each process that maps virtual pages to physical page frames.

### Page Table

The page table is a data structure used to keep track of the mapping between virtual addresses and physical addresses. Each entry in the page table contains the physical address of the corresponding page frame and attributes such as access permissions.

### Page Directory

A page directory contains pointers to page tables. In a two-level paging scheme, the page directory helps in managing larger address spaces by dividing the address translation process into two steps.

## Benefits of Memory Paging

Memory paging offers several benefits:

1. **Efficient Memory Utilization**: By allowing non-contiguous allocation of memory, paging helps in reducing fragmentation and makes better use of available memory.
2. **Isolation**: Each process has its own page table, which isolates the memory of different processes, enhancing security and stability.
3. **Simplified Memory Allocation**: Paging simplifies memory allocation by dividing memory into fixed-size pages, eliminating the need for complex allocation algorithms.

## Paging Implementation in Alpha OS

In Alpha OS, paging is implemented using a two-level paging scheme. Here is an overview of the key components and functions involved in implementing paging.

### Paging Structures

```c
#define PAGING_TOTAL_ENTRIES_PER_TABLE 1024
#define PAGING_PAGE_SIZE 4096

struct paging_4gb_chunk {
    uint32_t *directory_entry;
};
```

### Creating a New Paging Chunk

The `paging_new_4gb` function creates a new 4 GB paging chunk.

```c
struct paging_4gb_chunk *paging_new_4gb(uint8_t flags) {
    uint32_t *directory = kzalloc(sizeof(uint32_t) * PAGING_TOTAL_ENTRIES_PER_TABLE);
    int offset = 0;

    for (int i = 0; i < PAGING_TOTAL_ENTRIES_PER_TABLE; i++) {
        uint32_t *entry = kzalloc(sizeof(uint32_t) * PAGING_TOTAL_ENTRIES_PER_TABLE);

        for (int j = 0; j < PAGING_TOTAL_ENTRIES_PER_TABLE; j++) {
            entry[j] = (offset + (j * PAGING_PAGE_SIZE)) | flags;
        }

        offset += PAGING_TOTAL_ENTRIES_PER_TABLE * PAGING_PAGE_SIZE;
        directory[i] = ((uint32_t)entry) | flags | PAGING_IS_WRITABLE;
    }

    struct paging_4gb_chunk *chunk_4gb = kzalloc(sizeof(struct paging_4gb_chunk));
    chunk_4gb->directory_entry = directory;

    return chunk_4gb;
}
```

### Switching Paging Directory

The `paging_switch` function switches the current paging directory.

```c
void paging_switch(uint32_t *directory) {
    paging_load_directory(directory);
    current_directory = directory;
}
```

### Enabling Paging

The `enable_paging` function enables paging on the CPU.

```c
void enable_paging() {
    uint32_t cr0;
    __asm__ __volatile__("mov %%cr0, %0" : "=r"(cr0));
    cr0 |= 0x80000000;
    __asm__ __volatile__("mov %0, %%cr0" : : "r"(cr0));
}
```

### Mapping Virtual to Physical Address

The `paging_map` function maps a virtual address to a physical address.

```c
int paging_map(uint32_t *directory, void *virtual_address, void *physical_address, int flags) {
    if (((unsigned int)virtual_address % PAGING_PAGE_SIZE) || ((unsigned int)physical_address % PAGING_PAGE_SIZE)) {
        return -EINVARG;
    }

    return paging_set(directory, virtual_address, (uint32_t)physical_address | flags);
}
```

## Conclusion

Memory paging is a powerful technique that enhances memory management in operating systems. By allowing non-contiguous allocation of memory and providing isolation between processes, paging improves memory utilization and security. The Alpha OS project implements paging using a two-level paging scheme, providing a robust foundation for memory management.

For more details, refer to the [paging.c](https://github.com/ZiplEix/alpha-OS/blob/master/src/memory/paging/paging.c) and [paging.h](https://github.com/ZiplEix/alpha-OS/blob/master/src/memory/paging/paging.h) files in the repository.
