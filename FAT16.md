# FAT16 in Alpha OS

The FAT16 file system is one of the simplest and most widely used file systems. This document provides an overview of the history of the FAT file system, the technical details of FAT16, and how it is implemented in the Alpha OS project.

## Table of Contents

- [Introduction](#introduction)
- [History of FAT](#history-of-fat)
- [Technical Documentation of FAT16](#technical-documentation-of-fat16)
- [Implementation of FAT16 in Alpha OS](#implementation-of-fat16-in-alpha-os)
- [Conclusion](#conclusion)

## Introduction

The FAT16 file system is a straightforward and easy-to-implement file system that has been used in various operating systems and storage devices. Its simplicity makes it an excellent choice for learning and experimentation.

## History of FAT

The File Allocation Table (FAT) file system was developed by Microsoft in the late 1970s. It was initially designed for use with floppy disks and early personal computers. The FAT file system has evolved over the years, with several versions being released, including FAT12, FAT16, and FAT32.

- **FAT12**: The original version used on floppy disks.
- **FAT16**: An improvement over FAT12, supporting larger storage devices.
- **FAT32**: The latest version, supporting even larger storage devices and files.

FAT16 became popular in the 1980s and 1990s, being used in MS-DOS, Windows, and various embedded systems. Its simplicity and ease of implementation have made it a widely adopted file system.

## Technical Documentation of FAT16

FAT16 is a relatively simple file system that uses a File Allocation Table (FAT) to keep track of the locations of files on the disk. The key components of FAT16 include:

1. **Boot Sector**: Contains information about the file system, such as the number of sectors, bytes per sector, and the location of the FAT and root directory.
2. **File Allocation Table (FAT)**: A table that keeps track of the clusters used by files. Each entry in the FAT corresponds to a cluster on the disk.
3. **Root Directory**: A fixed-size directory that contains entries for each file and subdirectory in the root directory.
4. **Data Area**: The region of the disk where the actual file data is stored.

### FAT16 Data Structures

#### Boot Sector

```c
struct fat_header {
    uint8_t short_jmp_ins[3];
    uint8_t oem_identifier[8];
    uint16_t bytes_per_sector;
    uint8_t sectors_per_cluster;
    uint16_t reserved_sectors;
    uint8_t fat_copies;
    uint16_t root_dir_entries;
    uint16_t number_of_sectors;
    uint8_t media_type;
    uint16_t sectors_per_fat;
    uint16_t sectors_per_track;
    uint16_t number_of_heads;
    uint32_t hidden_sectors;
    uint32_t sectors_big;
} __attribute__((packed));
```

#### Directory Entry

```c
struct fat_directory_item {
    uint8_t filename[8];
    uint8_t ext[3];
    uint8_t attributes;
    uint8_t reserved;
    uint8_t creation_time_tenths_of_a_sec;
    uint16_t creation_time;
    uint16_t creation_date;
    uint16_t last_access_date;
    uint16_t high_16_bits_first_cluster;
    uint16_t last_mod_time;
    uint16_t last_mod_date;
    uint16_t low_16_bits_first_cluster;
    uint32_t file_size;
} __attribute__((packed));
```

### FAT16 File Operations

- **Reading and Writing**: Data is read and written in clusters. The FAT is used to determine the clusters used by a file.
- **Directory Management**: The root directory and subdirectories contain entries for files and other directories.
- **File Allocation**: The FAT keeps track of which clusters are used and which are free.

## Implementation of FAT16 in Alpha OS

The FAT16 file system is implemented in Alpha OS using several key functions and structures. The implementation includes initialization, file operations, and directory management.

### Initialization

The FAT16 file system is initialized using the `fat16_init` function.

```c
struct filesystem *fat16_init() {
    strcpy(fat16_fs.name, "FAT16");
    return &fat16_fs;
}
```

### Resolving the Filesystem

The `fat16_resolve` function detects if a disk uses the FAT16 file system and initializes the necessary data structures.

```c
int fat16_resolve(struct disk *disk) {
    int res = 0;
    struct fat_private *fat_private = kzalloc(sizeof(struct fat_private));
    fat16_init_private(disk, fat_private);

    disk->fs_private = fat_private;
    disk->filesystem = &fat16_fs;

    struct disk_stream *stream = diskstreamer_new(disk->id);
    if (!stream) {
        res = -ENOMEM;
        goto out;
    }

    if (diskstreamer_read(stream, &fat_private->header, sizeof(fat_private->header)) != ALPHAOS_ALL_OK) {
        res = -EIO;
        goto out;
    }

    if (fat_private->header.shared.extended_header.signature != 0x29) {
        res = -EFSNOTUS;
        goto out;
    }

    if (fat16_get_root_directory(disk, fat_private, &fat_private->root_directory) != ALPHAOS_ALL_OK) {
        res = -EIO;
        goto out;
    }

out:
    if (stream) {
        diskstreamer_close(stream);
    }

    if (res < 0) {
        if (fat_private) {
            kfree(fat_private);
        }
        disk->fs_private = 0;
    }
    return res;
}
```

### File Operations

The FAT16 file system provides functions for opening, reading, seeking, and closing files.

#### Opening a File

```c
void *fat16_open(struct disk *disk, struct path_part *path, FILE_MODE mode) {
    if (mode != FILE_MODE_READ) {
        return ERROR(-ERDONLY);
    }

    struct fat_file_descriptor *descriptor = kzalloc(sizeof(struct fat_file_descriptor));
    if (!descriptor) {
        return ERROR(-ENOMEM);
    }

    descriptor->item = fat16_get_directory_entry(disk, path);
    if (!descriptor->item) {
        return ERROR(-EIO);
    }

    descriptor->pos = 0;
    return descriptor;
}
```

#### Reading from a File

```c
int fat16_read(struct disk *disk, void *descriptor, uint32_t size, uint32_t nmemb, char *out_ptr) {
    int res = 0;
    struct fat_file_descriptor *fat_desc = descriptor;
    struct fat_directory_item *item = fat_desc->item->item;
    int offset = fat_desc->pos;

    for (uint32_t i = 0; i < nmemb; i++) {
        res = fat16_read_internal(disk, fat16_get_first_cluster(item), offset, size, out_ptr);
        if (ISERR(res)) {
            goto out;
        }

        offset += size;
        out_ptr += size;
    }

    res = nmemb;

out:
    return res;
}
```

#### Closing a File

```c
int fat16_close(void *private) {
    fat16_free_file_descriptor((struct fat_file_descriptor *) private);
    return 0;
}
```

### Directory Management

The FAT16 file system includes functions for managing directories, such as loading directory entries and finding items within directories.

```c
struct fat_item *fat16_find_item_in_directory(struct disk *disk, struct fat_directory *directory, const char *name) {
    struct fat_item *f_item = 0;
    char tmp_filename[ALPHAOS_MAX_PATH];
    for (int i = 0; i < directory->total; i++) {
        fat16_get_full_relative_filename(&directory->item[i], tmp_filename, sizeof(tmp_filename));
        if (istrncmp(tmp_filename, name, sizeof(tmp_filename)) == 0) {
            f_item = fat16_new_fat_item_for_directory_item(disk, &directory->item[i]);
        }
    }
    return f_item;
}
```

## Conclusion

The FAT16 file system in Alpha OS provides a simple and effective way to manage files and directories. By implementing key functions for file operations, directory management, and filesystem resolution, Alpha OS can support the FAT16 file system seamlessly. The simplicity of FAT16 makes it an excellent choice for learning and experimentation.

For more details, refer to the [fat16.c](https://github.com/ZiplEix/alpha-OS/blob/master/src/fs/fat/fat16.c) and [fat16.h](https://github.com/ZiplEix/alpha-OS/blob/master/src/fs/fat/fat16.h) files in the repository.