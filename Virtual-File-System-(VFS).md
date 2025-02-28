# Virtual File System (VFS) in Alpha OS

A Virtual File System (VFS) is an abstraction layer that provides a uniform interface for interacting with different file systems. This document provides an overview of the theory behind VFS, its importance, and how it is implemented in the Alpha OS project.

## Table of Contents

- [Introduction](#introduction)
- [Theory of Virtual File Systems](#theory-of-virtual-file-systems)
- [VFS Structure](#vfs-structure)
- [VFS Initialization](#vfs-initialization)
- [File Operations](#file-operations)
- [Path Parsing](#path-parsing)
- [Filesystem Detection and Resolution](#filesystem-detection-and-resolution)
- [Conclusion](#conclusion)

## Introduction

The VFS in Alpha OS allows the operating system to support multiple file systems transparently. It provides a unified interface for file operations, making it easier to add support for new file systems without altering the core OS code.

## Theory of Virtual File Systems

A Virtual File System (VFS) is a software layer that enables an operating system to interface with different file systems in a uniform manner. The VFS provides a standardized API for file operations, regardless of the underlying file system.

### Importance of VFS

1. **Abstraction**: VFS abstracts the details of individual file systems, allowing applications to perform file operations without worrying about the specifics of the file system.
2. **Flexibility**: By providing a common interface, VFS allows the operating system to support multiple file systems, such as FAT, NTFS, ext4, etc.
3. **Ease of Integration**: New file systems can be integrated into the OS without modifying existing applications or the OS kernel.

### VFS Operations

The VFS provides a set of standard operations for file management, including:

- **Mounting and Unmounting**: Attaching and detaching file systems.
- **Opening and Closing Files**: Managing file descriptors and access modes.
- **Reading and Writing**: Transferring data between files and memory.
- **Seeking**: Moving the file pointer to a specific location.
- **File Metadata**: Retrieving information about files, such as size and permissions.

## VFS Structure

The VFS in Alpha OS is implemented using several key structures and functions. These include the `filesystem` structure, file descriptors, and file operations.

### Filesystem Structure

The `filesystem` structure defines the interface for a file system.

```c
struct filesystem {
    FS_RESOLVE_FUNCTION resolve;
    FS_OPEN_FUNCTION open;
    FS_READ_FUNCTION read;
    FS_SEEK_FUNCTION seek;
    FS_STAT_FUNCTION stat;
    FS_CLOSE_FUNCTION close;
    char name[20];
};
```

### File Descriptor

The `file_descriptor` structure holds information about an open file.

```c
struct file_descriptor {
    int index;
    struct filesystem *filesystem;
    void *private;
    struct disk *disk;
};
```

## VFS Initialization

The VFS is initialized using the `fs_init` function, which sets up the file systems and file descriptors.

```c
void fs_init() {
    memset(file_descriptors, 0, sizeof(file_descriptors));
    fs_load();
}
```

### Loading File Systems

The `fs_load` function inserts supported file systems into the VFS.

```c
void fs_load() {
    memset(filesystems, 0, sizeof(filesystems));
    fs_static_load();
}

static void fs_static_load() {
    fs_insert_filesystem(fat16_init());
}
```

## File Operations

The VFS provides several functions for file operations, including opening, reading, writing, and closing files.

### Opening a File

The `fopen` function opens a file and returns a file descriptor.

```c
int fopen(const char *filename, const char *mode_str) {
    int res = 0;
    struct path_root *root_path = pathparser_parse(filename, NULL);
    if (!root_path) {
        res = -EINVARG;
        goto out;
    }

    if (!root_path->first) {
        res = -EINVARG;
        goto out;
    }

    struct disk *disk = disk_get(root_path->drive_no);
    if (!disk) {
        res = -EIO;
        goto out;
    }

    if (!disk->filesystem) {
        res = -EIO;
        goto out;
    }

    FILE_MODE mode = file_get_mode_by_string(mode_str);
    if (mode == FILE_MODE_INVALID) {
        res = -EINVARG;
        goto out;
    }

    void *descriptor_private_data = disk->filesystem->open(disk, root_path->first, mode);
    if (ISERR(descriptor_private_data)) {
        res = ERROR_I(descriptor_private_data);
        goto out;
    }

    struct file_descriptor *desc = 0;
    res = file_new_descriptor(&desc);
    if (res < 0) {
        goto out;
    }
    desc->filesystem = disk->filesystem;
    desc->private = descriptor_private_data;
    desc->disk = disk;
    res = desc->index;

out:
    if (res < 0) {
        res = 0;
    }

    return res;
}
```

### Reading from a File

The `fread` function reads data from a file into a buffer.

```c
int fread(void *ptr, uint32_t size, uint32_t nmemb, int fd) {
    int res = 0;
    if (size == 0 || nmemb == 0 || fd < 1) {
        res = -EINVARG;
        goto out;
    }

    struct file_descriptor *desc = file_get_descriptor(fd);
    if (!desc) {
        res = -EINVARG;
        goto out;
    }

    res = desc->filesystem->read(desc->disk, desc->private, size, nmemb, (char *) ptr);

out:
    return res;
}
```

### Closing a File

The `fclose` function closes an open file.

```c
int fclose(int fd) {
    int res = 0;
    struct file_descriptor *desc = file_get_descriptor(fd);
    if (!desc) {
        res = -EIO;
        goto out;
    }

    res = desc->filesystem->close(desc->private);
    if (res == ALPHAOS_ALL_OK) {
        file_free_descriptor(desc);
    }

out:
    return res;
}
```

## Path Parsing

The VFS uses the `pathparser` module to parse file paths and extract information such as the drive number and path parts.

### Path Parsing Functions

#### Parsing the Drive Number

The `pathparser_get_drive_by_path` function extracts the drive number from a file path.

```c
static int pathparser_get_drive_by_path(const char **path) {
    if(!pathparser_path_valid_format(*path)) {
        return -EBADPATH;
    }

    int drive_no = tonumericdigit(*path[0]);

    *path += 3;
    return drive_no;
}
```

#### Creating a Path Root

The `pathparser_create_root` function creates a root path structure.

```c
static struct path_root *pathparser_create_root(int drive_number) {
    struct path_root *path_r = kzalloc(sizeof(struct path_root));
    path_r->drive_no = drive_number;
    path_r->first = 0;
    return path_r;
}
```

#### Parsing Path Parts

The `pathparser_parse_path_part` function parses individual parts of a file path.

```c
struct path_part *pathparser_parse_path_part(struct path_part *last_part, const char **path) {
    const char *path_part_str = pathparser_get_path_part(path);
    if (!path_part_str) {
        return 0;
    }

    struct path_part *part = kzalloc(sizeof(struct path_part));
    part->part = path_part_str;
    part->next = 0x00;

    if (last_part) {
        last_part->next = part;
    }

    return part;
}
```

## Filesystem Detection and Resolution

The VFS includes a mechanism to detect and resolve the appropriate file system for a disk. This is crucial for supporting multiple file systems and ensuring that the correct file system driver is used for each disk.

### Resolving the Filesystem

The `fs_resolve` function iterates through the registered file systems and calls their `resolve` function to determine if they can handle the given disk.

```c
struct filesystem *fs_resolve(struct disk *disk) {
    struct filesystem *fs = 0;
    for (int i = 0; i < ALPHAOS_MAX_FILESYSTEMS; i++) {
        if (filesystems[i] && filesystems[i]->resolve(disk) == 0) {
            fs = filesystems[i];
            break;
        }
    }

    return fs;
}
```

### Why Filesystem Resolution is Important

1. **Automatic Detection**: The VFS can automatically detect the file system used by a disk, simplifying the process of mounting and accessing disks.
2. **Flexibility**: By supporting multiple file systems, the VFS allows the operating system to work with various storage formats, enhancing compatibility and flexibility.
3. **Modularity**: New file systems can be added to the VFS without modifying the core VFS code, promoting modularity and ease of maintenance.

## Conclusion

The Virtual File System (VFS) in Alpha OS provides a powerful abstraction for file management, enabling the operating system to support multiple file systems seamlessly. By providing a standardized interface for file operations, path parsing, and filesystem detection, the VFS simplifies the integration of new file systems and enhances the flexibility of the operating system.

For more details, refer to the [file.c](https://github.com/ZiplEix/alpha-OS/blob/master/src/fs/file.c), [file.h](https://github.com/ZiplEix/alpha-OS/blob/master/src/fs/file.h), [pparser.c](https://github.com/ZiplEix/alpha-OS/blob/master/src/fs/pparser.c), and [pparser.h](https://github.com/ZiplEix/alpha-OS/blob/master/src/fs/pparser.h) files in the repository.