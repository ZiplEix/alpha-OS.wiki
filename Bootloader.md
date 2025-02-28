# Bootloader Documentation

The bootloader is responsible for initializing the system and loading the kernel into memory. This document provides an overview of the bootloader's implementation found in the `boot.asm` file.

## Table of Contents

- [Bootloader Overview](#bootloader-overview)
- [How the Processor Loads the Bootloader](#how-the-processor-loads-the-bootloader)
- [BIOS Parameter Block](#bios-parameter-block)
- [FAT16 Header](#fat16-header)
- [Bootloader Steps](#bootloader-steps)
- [Global Descriptor Table (GDT)](#global-descriptor-table-gdt)
- [Protected Mode](#protected-mode)
- [ATA LBA Read](#ata-lba-read)

## Bootloader Overview

The bootloader is written in assembly language and is designed to run in real mode (16-bit). It performs the following key tasks:
1. Sets up the BIOS Parameter Block and FAT16 header.
2. Initializes the system.
3. Loads the Global Descriptor Table (GDT).
4. Switches to protected mode (32-bit).
5. Reads the kernel from disk and jumps to its entry point.

## How the Processor Loads the Bootloader

When a computer is powered on, the processor begins executing code from a fixed memory location, known as the reset vector (address `0xFFFF0` on x86 processors). This address contains a jump instruction to the BIOS startup routine. The BIOS performs several system checks and initializes hardware components.

One of the key tasks of the BIOS is to locate a bootable device. The BIOS checks each device in the boot order (defined in the BIOS settings) for a valid boot sector. A boot sector is considered valid if it ends with the signature bytes `0x55AA`.

1. **BIOS Checks for Bootable Disk**:
    - The BIOS reads the first sector (512 bytes) from each device.
    - It checks if the last two bytes of the sector are `0x55` and `0xAA`. This is known as the boot sector signature.

2. **Loading the Bootloader**:
    - If the boot sector is valid, the BIOS loads the entire sector into memory at address `0x7C00`.
    - The BIOS then transfers control to the bootloader by jumping to address `0x7C00`.

## BIOS Parameter Block

The BIOS Parameter Block (BPB) is a data structure that contains information about the disk layout. The BPB is located at the beginning of the boot sector.

```assembly
jmp     short start
nop

OEMIdentifier       db "ALPHAOS "              ; OEM Name
BytesPerSector      dw 0x200                   ; Bytes per sector
SectorsPerCluster   db 0x80                    ; Sectors per cluster
ReservedSectors     dw 200                     ; Number of reserved sectors
FATCopies           db 0x02                    ; Number of FAT copies
RootDirEntries      dw 0x40                    ; Number of root directory entries
NumSectors          dw 0x0                     ; Total number of sectors
MediaType           db 0xF8                    ; Media type
SectorsPerFat       dw 0x100                   ; Sectors per FAT
SectorsPerTrack     dw 0x20                    ; Sectors per track
NumberOfHeads       dw 0x40                    ; Number of heads
HiddenSctors        dd 0x00                    ; Number of hidden sectors
SectorBig           dd 0x773594                ; Large sector count
```

## FAT16 Header

The FAT16 header includes additional information required by the file system, such as the volume ID and system ID string.

```assembly
DriveNumber         db 0x80                    ; Drive number
WinNTBit            db 0x00                    ; Windows NT bit
Signature           db 0x29                    ; Signature
VolumeID            dd 0xD105                  ; Volume ID
VolumeIDString      db "ALPHAOS BOO"           ; Volume label
SystemIDString      db "FAT16   "              ; File system type
```

## Bootloader Steps

### Step 1: Initialization

The bootloader begins by jumping to the start label and disabling interrupts.

```assembly
start:
    jmp     0:step2                           ; Jump to the start of the boot loader

step2:
    cli                                       ; Disable interrupts
    mov     ax, 0x00
    mov     ds, ax
    mov     es, ax
    mov     ss, ax
    mov     sp, 0x7C00
    sti                                       ; Enable interrupts
```

### Step 2: Loading the GDT and Entering Protected Mode

The bootloader loads the GDT and switches to protected mode.

```assembly
.load_protected:
    cli
    lgdt[gdt_descriptor]
    mov     eax, cr0
    or      eax, 0x1
    mov     cr0, eax
    jmp     CODE_SEG:load32

    jmp $
```

## Global Descriptor Table (GDT)

The Global Descriptor Table (GDT) defines the memory segments used by the CPU in protected mode.

```assembly
gdt_start:
gdt_null:
    dd      0x0
    dd      0x0

gdt_code:                                   ; Code segment
    dw      0xFFFF                          ; Segment limit
    dw      0x0                             ; Base address
    db      0x0                             ; Base address
    db      0x9a                            ; Access byte
    db      11001111b                       ; Flags
    db      0x0                             ; Base address

gdt_data:                                   ; Data segment
    dw      0xFFFF                          ; Segment limit
    dw      0x0                             ; Base address
    db      0x0                             ; Base address
    db      0x92                            ; Access byte
    db      11001111b                       ; Flags
    db      0x0                             ; Base address

gdt_end:

gdt_descriptor:
    dw      gdt_end - gdt_start - 1
    dd      gdt_start
```

## Protected Mode

After switching to protected mode, the bootloader loads the kernel from disk and jumps to its entry point.

```assembly
[BITS 32]
load32:
    mov     eax, 1
    mov     ecx, 100
    mov     edi, 0x0100000
    call    ata_lba_read
    jmp     CODE_SEG:0x0100000
```

## ATA LBA Read

The `ata_lba_read` function reads sectors from the disk into memory.

```assembly
ata_lba_read:
    mov     ebx, eax                        ; Save the LBA
    shr     eax, 24
    or      eax, 0xE0                       ; Select the master drive
    mov     dx, 0x1F6
    out     dx, al
    mov     eax, ecx
    mov     dx, 0x1F2
    out     dx, al
    mov     eax, ebx                        ; Restore the saved LBA
    mov     dx, 0x1F3
    out     dx, al
    mov     dx, 0x1F4
    mov     eax, ebx                        ; Restore the backup LBA
    shr     eax, 8
    out     dx, al
    mov     dx, 0x1F5
    mov     eax, ebx                        ; Restore the backup LBA
    shr     eax, 16
    out     dx, al
    mov     dx, 0x1F7
    mov     al, 0x20
    out     dx, al

.next_sector:
    push    ecx

.try_again:
    mov     dx, 0x1F7
    in      al, dx
    test    al, 8
    jz      .try_again

    mov     ecx, 256
    mov     dx, 0x1F0
    rep     insw
    pop     ecx
    loop    .next_sector
    ret
```

## Boot Sector Signature

The boot sector ends with a signature byte `0xAA55`, which indicates that it is a bootable disk.

```assembly
times 510-($-$$) db 0
dw      0xAA55
```

This documentation provides an overview of the key components and steps involved in the bootloader's operation. For more details, refer to the [boot.asm](hhttps://github.com/ZiplEix/alpha-OS/blob/master/src/boot/boot.asm) file in the repository.