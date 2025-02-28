# Heap Management in Alpha OS

Heap management is a critical aspect of memory management in any operating system. This document provides an overview of how the heap is created and managed in the Alpha OS project and explains why it is done this way.

## Table of Contents

- [Introduction](#introduction)
- [Heap Structure](#heap-structure)
- [Heap Initialization](#heap-initialization)
- [Heap Allocation and Deallocation](#heap-allocation-and-deallocation)
- [Block-Based Allocation](#block-based-allocation)
- [Conclusion](#conclusion)

## Introduction

The heap is a region of memory used for dynamic memory allocation. It allows programs to request memory at runtime and release it when no longer needed. Efficient heap management is essential for the stability and performance of the operating system.

## Heap Structure

In Alpha OS, the heap is managed using a heap structure and a heap table. The heap table keeps track of the allocation status of each block in the heap.

### Heap Table Entry

The heap table entry structure is defined as follows:

```c
typedef uint8_t HEAP_BLOCK_TABLE_ENTRY;
```

### Heap Structure

The heap structure is defined as follows:

```c
struct heap {
    struct heap_table *table;
    void *start_address;
};
```

## Heap Initialization

The heap is initialized in the `kheap_init` function. This function sets up the heap table and creates the heap.

```c
void kheap_init() {
    const int total_table_entries = ALPHAOS_HEAP_SIZE_BYTES / ALPHAOS_HEAP_BLOCK_SIZE;

    kernel_heap_table.entries = (HEAP_BLOCK_TABLE_ENTRY *) ALPHAOS_HEAP_TABLE_ADDRESS;
    kernel_heap_table.total = total_table_entries;

    void *end = (void *) ALPHAOS_HEAP_ADDRESS + ALPHAOS_HEAP_SIZE_BYTES;
    int res = heap_create(&kernel_heap, (void *) ALPHAOS_HEAP_ADDRESS, end, &kernel_heap_table);
    if (res < 0) {
        print("Failed to create heap\n");
    }
}
```

### Explanation of Initialization

1. **Calculate Total Table Entries**: The total number of entries in the heap table is calculated based on the heap size and block size.
2. **Set Heap Table Entries**: The heap table entries are set to point to the appropriate memory location.
3. **Create Heap**: The `heap_create` function is called to create the heap using the specified start and end addresses and the heap table.

## Heap Allocation and Deallocation

Memory allocation and deallocation in the heap are handled by the following functions:

### Allocation

```c
void *kmalloc(size_t size) {
    return heap_malloc(&kernel_heap, size);
}

void *kzalloc(size_t size) {
    void *ptr = kmalloc(size);
    if (ptr) {
        memset(ptr, 0x00, size);
    }
    return ptr;
}
```

### Deallocation

```c
void kfree(void *ptr) {
    heap_free(&kernel_heap, ptr);
}
```

### Explanation of Allocation and Deallocation

1. **Allocation**: The `kmalloc` function allocates memory from the heap, and the `kzalloc` function allocates and zeroes out the memory.
2. **Deallocation**: The `kfree` function releases the memory back to the heap.

## Block-Based Allocation

In Alpha OS, memory allocation is performed using a block-based approach. Memory is allocated in fixed-size blocks rather than the exact size requested.

### Why Block-Based Allocation?

Block-based allocation simplifies memory management and reduces fragmentation. By using fixed-size blocks, the operating system can quickly allocate and deallocate memory without the need for complex algorithms to find the best-fitting memory regions.

### How It Works

1. **Fixed-Size Blocks**: The heap is divided into fixed-size blocks, and each block is managed by the heap table.
2. **Allocation**: When a memory allocation request is made, the heap manager allocates one or more blocks to fulfill the request.
3. **Deallocation**: When memory is freed, the corresponding blocks are marked as available in the heap table.

### Example

Suppose the block size is 4 KB, and a request for 6 KB of memory is made. The heap manager will allocate two 4 KB blocks to satisfy the request, even though the exact size requested is 6 KB.

```plaintext
| Block 1 (4 KB) | Block 2 (4 KB) |
|----------------|----------------|
|      Used      |      Used      |
```

## Conclusion

Heap management is a vital component of the Alpha OS memory management system. By using a structured approach with a heap table and dedicated functions for allocation and deallocation, Alpha OS ensures efficient and reliable dynamic memory management. The block-based allocation approach simplifies memory management and reduces fragmentation, leading to better overall system performance.

For more details, refer to the [kheap.c](https://github.com/ZiplEix/alpha-OS/blob/master/src/memory/heap/kheap.c) and [kheap.h](https://github.com/ZiplEix/alpha-OS/blob/master/src/memory/heap/kheap.h) files in the repository.
