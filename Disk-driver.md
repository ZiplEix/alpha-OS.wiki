# Disk Driver in Alpha OS

The disk driver is a crucial component of the Alpha OS, responsible for managing and interfacing with the physical storage devices. This document provides an overview of the disk driver implementation, including how it initializes, reads data, and interacts with other components.

## Table of Contents

- [Introduction](#introduction)
- [Theory of Disk Drivers](#theory-of-disk-drivers)
- [Disk Structure](#disk-structure)
- [Disk Initialization](#disk-initialization)
- [Reading Data from Disk](#reading-data-from-disk)
- [Disk Streamer](#disk-streamer)
- [Conclusion](#conclusion)

## Introduction

The disk driver allows the operating system to communicate with storage devices, such as hard drives. It handles tasks like reading and writing data, initializing the disk, and managing disk streams.

## Theory of Disk Drivers

Disk drivers are essential for managing the communication between the operating system and storage devices. They abstract the complexities of hardware interaction and provide a simplified interface for reading and writing data. Disk drivers typically perform the following functions:

1. **Initialization**: Setting up the disk and preparing it for data operations.
2. **Reading and Writing Data**: Facilitating data transfer between the disk and memory.
3. **Handling Interrupts**: Responding to hardware interrupts signaling the completion of data transfer.
4. **Error Handling**: Managing errors during disk operations and ensuring data integrity.

### Disk Communication

Communication with disk drives often involves sending commands to the disk controller, which then interacts with the physical disk. Common disk interfaces include:

- **ATA (Advanced Technology Attachment)**: A standard interface for connecting storage devices.
- **SATA (Serial ATA)**: A successor to ATA, offering higher data transfer rates.
- **SCSI (Small Computer System Interface)**: A set of standards for connecting and transferring data between computers and peripheral devices.

### Disk Operations

Disk operations typically involve specifying the Logical Block Addressing (LBA), which is a method of specifying the location of blocks of data stored on storage devices. The LBA is used to read or write data from/to specific sectors on the disk.

## Disk Structure

The `disk` structure represents a physical hard disk and contains information about the disk type, sector size, and associated filesystem.

```c
struct disk {
    ALPHAOS_DISK_TYPE type;
    int sector_size;
    int id;
    struct filesystem *filesystem;
    void *fs_private;
};
```

## Disk Initialization

The disk is initialized using the `disk_search_and_init` function, which sets up the disk structure and resolves the filesystem.

```c
void disk_search_and_init() {
    memset(&disk, 0, sizeof(struct disk));
    disk.type = ALPHAOS_DISK_TYPE_REAL;
    disk.sector_size = ALPHAOS_SECTOR_SIZE;
    disk.id = 0;
    disk.filesystem = fs_resolve(&disk);
}
```

### Explanation of Initialization

1. **Clear Disk Structure**: The disk structure is cleared to ensure no residual data.
2. **Set Disk Type and Sector Size**: The disk type is set to `ALPHAOS_DISK_TYPE_REAL`, and the sector size is set to the predefined sector size.
3. **Set Disk ID**: The disk ID is set to 0, indicating the primary disk.
4. **Resolve Filesystem**: The filesystem associated with the disk is resolved and assigned to the disk structure.

## Reading Data from Disk

Reading data from the disk is performed using the `disk_read_sector` and `disk_read_block` functions.

### Disk Read Sector

The `disk_read_sector` function reads a specified number of sectors from the disk into a buffer.

```c
int disk_read_sector(int lba, int total, void *buf) {
    outb(0x1F6, (lba >> 24) | 0xE0);
    outb(0x1F2, total);
    outb(0x1F3, (unsigned char) (lba & 0xFF));
    outb(0x1F4, (unsigned char) (lba >> 8));
    outb(0x1F5, (unsigned char) (lba >> 16));
    outb(0x1F7, 0x20);

    unsigned short *ptr = (unsigned short *) buf;
    for (int b = 0; b < total; b++) {
        char c = insb(0x1F7);
        while (!(c & 0x08)) {
            c = insb(0x1F7);
        }

        for (int i = 0; i < 256; i++) {
            *ptr = insw(0x1F0);
            ptr++;
        }
    }

    return 0;
}
```

### Disk Read Block

The `disk_read_block` function reads a specified number of blocks from the disk into a buffer.

```c
int disk_read_block(struct disk *idisk, unsigned int lba, int total, void *buf) {
    if (idisk != &disk) {
        return -EIO;
    }

    return disk_read_sector(lba, total, buf);
}
```

## Disk Streamer

The disk streamer is a higher-level component that provides stream-based access to disk data. It allows seeking and reading from a specific position within the disk.

### Disk Stream Structure

The `disk_stream` structure holds the current position within the disk and a reference to the disk structure.

```c
struct disk_stream {
    int pos;
    struct disk *disk;
};
```

### Disk Streamer Functions

#### Creating a New Disk Streamer

The `diskstreamer_new` function creates a new disk streamer.

```c
struct disk_stream *diskstreamer_new(int disk_id) {
    struct disk *disk = disk_get(disk_id);
    if (!disk) {
        return 0;
    }

    struct disk_stream *streamer = kzalloc(sizeof(struct disk_stream));
    streamer->pos = 0;
    streamer->disk = disk;

    return streamer;
}
```

#### Seeking in the Disk Streamer

The `diskstreamer_seek` function sets the position within the disk stream.

```c
int diskstreamer_seek(struct disk_stream *stream, int pos) {
    stream->pos = pos;
    return 0;
}
```

#### Reading from the Disk Streamer

The `diskstreamer_read` function reads data from the disk stream into a buffer.

```c
int diskstreamer_read(struct disk_stream *stream, void *out, int total) {
    int sector = stream->pos / ALPHAOS_SECTOR_SIZE;
    int offset = stream->pos % ALPHAOS_SECTOR_SIZE;
    char buf[ALPHAOS_SECTOR_SIZE];

    int res = disk_read_block(stream->disk, sector, 1, buf);
    if (res < 0) {
        goto out;
    }

    int total_to_read = total > ALPHAOS_SECTOR_SIZE ? ALPHAOS_SECTOR_SIZE : total;
    for (int i = 0; i < total_to_read; i++) {
        *(char *)out++ = buf[offset + i];
    }

    stream->pos += total_to_read;
    if (total > ALPHAOS_SECTOR_SIZE) {
        res = diskstreamer_read(stream, out, total - ALPHAOS_SECTOR_SIZE);
    }

out:
    return res;
}
```

#### Closing the Disk Streamer

The `diskstreamer_close` function releases the resources associated with the disk streamer.

```c
void diskstreamer_close(struct disk_stream *stream) {
    kfree(stream);
}
```

## Conclusion

The disk driver and disk streamer in Alpha OS provide a robust interface for managing and interacting with physical storage devices. By abstracting the complexities of disk I/O operations, they enable efficient and reliable data access for the operating system.

For more details, refer to the [disk.c](https://github.com/ZiplEix/alpha-OS/blob/master/src/disk/disk.c), [disk.h](https://github.com/ZiplEix/alpha-OS/blob/master/src/disk/disk.h), [streamer.c](https://github.com/ZiplEix/alpha-OS/blob/master/src/disk/streamer.c), and [streamer.h](https://github.com/ZiplEix/alpha-OS/blob/master/src/disk/streamer.h) files in the repository.