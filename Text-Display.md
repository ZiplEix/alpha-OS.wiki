# Text Output to Screen

Writing text to the screen is a fundamental feature for displaying messages and debugging information during system startup. This documentation explains how the Alpha OS bootloader and kernel write text to the screen by accessing video memory.

## Table of Contents

- [Introduction](#introduction)
- [Video Memory](#video-memory)
- [Implementation in the Bootloader](#implementation-in-the-bootloader)
- [Implementation in the Kernel](#implementation-in-the-kernel)
- [Conclusion](#conclusion)

## Introduction

Writing text to the screen allows the display of messages during system startup, which is useful for debugging and providing information to the user. In x86 systems, video memory typically starts at address `0xB8000`.

## Video Memory

Video memory for VGA text mode is located at address `0xB8000`. Each character displayed on the screen is represented by two bytes:
- The first byte contains the ASCII code of the character.
- The second byte contains the character's attributes (background color, text color, etc.).

## Implementation in the Bootloader

The bootloader can write text to the screen by directly accessing video memory. Here is an example of code to write a character to the screen in the bootloader:

```assembly
write_char:
    mov bx, 0xB8000                   ; Address of the video memory
    mov [bx], al                      ; Write the character
    mov [bx+1], bl                    ; Write the attributes
    ret
```

This code writes a character and its attributes to the specified video memory address.

## Implementation in the Kernel

The kernel can also write text to the screen by accessing video memory. Here is an example of a C function to write text to the screen in the kernel:

```c name=kernel.c
#include "io.h"

void print(const char *message) {
    char *video_memory = (char *)0xB8000;
    while (*message) {
        *video_memory++ = *message++;
        *video_memory++ = 0x07;  // Character attributes (white on black)
    }
}
```

This function iterates through the `message` string and writes each character to video memory with white text on a black background.

## Conclusion

Writing text to the screen is an essential feature for displaying messages and information during system startup. By directly accessing video memory, the Alpha OS bootloader and kernel can display useful information for debugging and user interaction.

For more details, refer to the [boot.asm](https://github.com/ZiplEix/alpha-OS/blob/master/src/boot/boot.asm) and [kernel.c](https://github.com/ZiplEix/alpha-OS/blob/master/src/kernel.c) files in the repository.
