---
layout: post
title: 'Yet Again Revisiting "Hello World"'
date: 2027-01-01 15:00:00 -0500
categories: technical post
---

This time we print "Hello World!" with no operating system at all, from a boot sector that the BIOS loads and runs.

## How the BIOS loads a boot sector

When a legacy BIOS boots, the CPU is in 16-bit real mode. The BIOS reads the first sector (512 bytes) of the bootable medium, such as a floppy, USB stick or hard disk. It loads those bytes into RAM at address `0x7C00` and passes control to them. That sector holds the boot loader.

The flow is different with the modern UEFI method.

x86-64 processors still start in real mode for backward compatibility. With a legacy BIOS boot, the boot loader begins there and later switches to protected or long mode.

## Real mode segmented addressing

The original 8086 had a 20-bit physical address bus, giving a 1 MB address space from `0x00000` to `0xFFFFF`. Its registers, such as `AX`, were only 16 bits wide. A single 16-bit value can address just 64 KB.

So how do we reach 1 MB with 16-bit registers? The answer is segmented addressing, which combines two 16-bit values:

- **Segment:** selects a base address, in multiples of 16 bytes.
- **Offset:** selects a byte relative to that base.

```text
Physical address = (Segment << 4) + Offset
```

Say we want to read physical address `0x23456`:

```nasm
mov ax, 0x2000
mov ds, ax          ; DS = 0x2000 (segment registers can't take a constant directly)

mov bx, 0x3456      ; BX = offset
mov al, [bx]        ; read the byte at DS:BX
```

The CPU calculates:

```text
Segment base     = 0x2000 x 16      = 0x20000
Offset           = 0x3456
Physical address = 0x20000 + 0x3456 = 0x23456
```

You can think of each segment register as pointing to a 64 KB window somewhere in the 1 MB space. The offset moves you around inside that window.

### Why shift by 4 bits?

Shifting a 16-bit segment value left by 4 bits produces a 20-bit value, which matches the width of the address bus.

### Which segment register is used?

Instructions pair a segment register with an offset register. For example:

| Instruction | Address used |
| --- | --- |
| `lodsb` | `DS × 16 + SI` |
| `push ax` | `SS × 16 + SP` |
| Instruction fetch | `CS × 16 + IP` |

## The code, piece by piece

### Telling NASM what to build

```nasm
[BITS 16]           ; encode instructions for 16-bit mode
[ORG 0x7C00]        ; assume the code will be loaded at 0x7C00
```

Neither line is a CPU instruction. `BITS 16` does not switch the CPU's mode; it only controls how NASM encodes instructions. `ORG` lets NASM calculate the right addresses for labels.

### Setting up segments and the stack

We start by setting the code segment (`CS`) to 0 and the instruction pointer (`IP`) to the offset of the `initialize` label. `CS:IP` is another register pair in the segment and offset model, and it points to the next instruction to execute.

```nasm
start:
    jmp 0x0000:initialize   ; far jump: CS = 0, IP = offset of initialize
```

You can't load `CS` with `mov`, so we use a far jump, which sets `CS` and `IP` together. This matters because some BIOSes enter the boot sector as `0x07C0:0x0000` instead of `0x0000:0x7C00`. Both are the same physical address, but our `ORG 0x7C00` assumes the segment is 0.

Next we set up the other segments and the stack:

```nasm
initialize:
    cli                 ; disable maskable interrupts
    xor ax, ax          ; AX = 0
    mov ds, ax          ; data segment = 0
    mov es, ax          ; extra segment = 0
    mov ss, ax          ; stack segment = 0
    mov sp, 0x7C00      ; stack starts just below our code
    cld                 ; string instructions move forward
    sti                 ; enable interrupts again
    mov si, message     ; SI = offset of the string
```

We don't rely on whatever values the BIOS left in the segment registers. Interrupts stay off while we set up the stack, so none can use it half-configured. The stack grows downward, away from our code.

With `DS = 0`, the string is at `DS × 16 + SI`, which is simply the address of `message`. That is `0x7C00` plus its position inside the boot sector.

### Printing one character at a time

```nasm
print_loop:
    lodsb               ; AL = byte at DS:SI, then SI = SI + 1
    cmp al, 0           ; end of string?
    je halt             ; yes: stop
    mov ah, 0x0E        ; BIOS teletype output function
    mov bh, 0           ; display page 0
    int 0x10            ; call the BIOS video service
    jmp print_loop      ; next character
```

`lodsb` loads a byte and advances `SI`; it moves forward because of `cld`. `AH` is the upper 8 bits of `AX`, and the value `0x0E` selects teletype output. `cmp` sets the CPU flags, and `je` jumps if they say the two values were equal.

### What happens on `int 0x10`

We pass the arguments in registers:

```text
AH = 0x0E              function: teletype output
AL = ASCII character   what to print
BH = 0                 display page
```

The CPU saves the flags and return address on the stack. It then looks up entry `0x10` in the interrupt vector table at the start of memory and jumps to the BIOS video handler. The handler reads `AH`, prints the character in `AL`, and advances the cursor. It then returns to our loop.

### Halting

```nasm
halt:
    cli                 ; no more maskable interrupts
    hlt                 ; stop the CPU
    jmp halt            ; if something wakes it, halt again
```

Without this, the CPU would carry on and execute the message bytes as instructions.

### The string

```nasm
message:
    db 'Hello World!', 13, 10, 0    ; CR, LF, null terminator
```

### Padding and the boot signature

```nasm
times 510-($-$$) db 0   ; pad with zeros up to byte 510
dw 0xAA55               ; boot signature
```

A boot sector is exactly 512 bytes. `$` is the current position and `$$` is the start of the section, so `$-$$` is the number of bytes assembled so far. `times` repeats `db 0` until we reach 510.

The last two bytes are the signature. x86 is little-endian, so `0xAA55` is stored as `55 AA`. The BIOS checks for it before passing control to the sector. It is a marker, not an instruction, and without it the BIOS may report a boot failure.

## The full listing

```nasm
[BITS 16]
[ORG 0x7C00]

start:
    jmp 0x0000:initialize

initialize:
    cli

    xor ax, ax
    mov ds, ax
    mov es, ax
    mov ss, ax
    mov sp, 0x7C00

    cld
    sti

    mov si, message

print_loop:
    lodsb
    cmp al, 0
    je halt

    mov ah, 0x0E
    mov bh, 0
    int 0x10

    jmp print_loop

halt:
    cli
    hlt
    jmp halt

message:
    db 'Hello World!', 13, 10, 0

times 510-($-$$) db 0
dw 0xAA55
```

## How we ran it

You need:

- [NASM](https://www.nasm.us/), the assembler that turns our source into a binary.
- [QEMU](https://www.qemu.org/download/), an emulator that boots the binary without touching real hardware.
- A text editor and a terminal. We used Windows.

Save the listing as `helloworld.asm`, then run:

```bat
nasm -f bin .\helloworld.asm -o boot.bin
qemu-system-i386 -display sdl -drive format=raw,file=boot.bin,if=floppy -boot a
```

The first command assembles the source:

- `-f bin` produces a flat binary, with no executable file headers.
- `-o boot.bin` names the output file.

The second command boots it:

- `-display sdl` shows the screen in an SDL window.
- `-drive format=raw,file=boot.bin,if=floppy` attaches our binary as a raw floppy disk.
- `-boot a` boots from drive A, the first floppy.

And here is the result:

![QEMU window showing Hello World! after booting from floppy]({{ site.url }}/assets/hello-world-qemu.png){:class="img-responsive"}

## Bonus: A Nostalgic Run Down Memory Lane

Segments and offsets weren't only for assembly programmers. In 16-bit DOS days, C programmers met them as **near** and **far** pointers. These qualifiers were compiler-specific extensions, not ISO C keywords.

### Near pointers: offset only

```c
int near *ptr;
```

A near pointer typically took **2 bytes** and stored only an offset. For a data access, the CPU used whatever was already in `DS`.

Suppose `DS = 0x2000` and `ptr` holds `0x1234`. In assembly, `int value = *ptr;` looks conceptually like this:

```nasm
mov bx, [ptr]       ; load the 16-bit offset held in the pointer variable
mov ax, [bx]        ; read a 16-bit integer at DS:BX
```

The read happens at `0x2000 x 16 + 0x1234 = 0x21234`. The pointer itself never stored the segment.

### Far pointers: segment and offset

```c
int far *ptr;
```

A traditional 16:16 far pointer took **4 bytes**: a 16-bit offset plus a 16-bit segment. If it holds `3000:1234`, the compiler could generate something like:

```nasm
les bx, [ptr]       ; BX = offset, ES = segment
mov ax, [es:bx]     ; read a 16-bit integer at ES:BX
```

The read happens at `0x3000 x 16 + 0x1234 = 0x31234`. `LES` loads the offset and segment together, and the `es:` prefix overrides the usual `DS` segment.

In little-endian memory, the offset comes first:

| Byte | Value | Meaning |
| --- | --- | --- |
| 0 | `34` | Offset, low byte |
| 1 | `12` | Offset, high byte |
| 2 | `00` | Segment, low byte |
| 3 | `30` | Segment, high byte |

### Building and inspecting far pointers

Some DOS compilers provided macros for this:

```c
#include <dos.h>

int far *ptr = (int far *)MK_FP(0x3000, 0x1234);   /* segment, offset */

unsigned seg = FP_SEG(ptr);                        /* 0x3000 */
unsigned off = FP_OFF(ptr);                        /* 0x1234 */
```

These are non-standard, and you won't find them in ordinary modern C compilers.

### Near can't reach everything

With `DS = 0x2000`, a near pointer can only reach physical addresses `0x20000` through `0x2FFFF`. To reach `0x50000`, you could use a far pointer to `5000:0000`.

### Pointer arithmetic and huge pointers

Incrementing a near or far `char` pointer generally changed only the offset. An offset of `0xFFFF` wraps to `0x0000` without carrying into the segment. For objects that crossed segment boundaries, compilers offered **huge pointers**, which normalised the address and handled the arithmetic:

```c
char huge *ptr;     /* historical compiler extension */
```

A caveat for C: pointer arithmetic is only defined within an array object and one past its end. Knowing the segment:offset rules doesn't make out-of-bounds arithmetic valid.

### DOS memory models

Compilers let you choose the default pointer types through a memory model:

| Model | Code pointers | Data pointers |
| --- | --- | --- |
| Tiny | Near | Near |
| Small | Near | Near |
| Medium | Far | Near |
| Compact | Near | Far |
| Large | Far | Far |
| Huge | Far | Far, with support for huge objects |

These were common conventions; the details varied between compilers.

### And today?

Modern 32-bit and 64-bit programs typically use a flat **virtual** address space. An ordinary C pointer holds a virtual address, not a segment and offset pair:

```nasm
mov eax, [ebx]      ; 32-bit x86: EBX holds a virtual address
mov eax, [rbx]      ; x86-64: RBX holds a virtual address
```

Page tables translate that into a physical address. Pointers are commonly 4 bytes on 32-bit x86 and 8 bytes on x86-64, though C doesn't mandate those sizes.

And `long *ptr` is just a pointer to a `long` integer. It has nothing to do with long mode or far pointers.
