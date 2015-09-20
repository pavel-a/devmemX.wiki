Rev. 0.3

## Command line

    devmem [-sw] ADDRESS [w|b|h]  -- read memory and print
    devmem [-sw] ADDRESS w|b|h VALUE  -- write VALUE into ADDRESS


ADDRESS is a physical address: a number, like 0x12345678

VALUE is a number like 0x1234 or 42 or 0123 (octal!)

The w|b|h designate the size of the value to read or write. W is 4-bytes (int32), H is two bytes (int16), B means one byte (int8). Reads and writes are performed as single operation.
For reads, the size is W if not specified. For writes, the size must be specified. Letters W,B,H are not case sensitive.

In the ADDRESS and VALUE numbers, prefix 0x is recognized for hex (the numbers are parsed with strtoul).

The size parameter can also be moved to the 1st place:

    devmem [-sw] w|b|h ADDRESS        -- read memory and print
    devmem [-sw] w|b|h ADDRESS VALUE  -- write VALUE into ADDRESS


NOTE: It is not guaranteed that any physical address can be accessed by this program. Validity of the ADDRESS is checked by the OS. See the source of the driver of the /dev/mem device for details. 

Some physical addresses are hardware registers; writing **or even reading** them can cause your computer/device crash or melt down or explode. You've been warned!

## Switches [-sw]

`-r` - read back after write, and print

`-a` - do not require correct alignment

`-A` - Absolute addresses. This does nothing in this version (it always works with absolute addresses)

`-V, --version` - show version

`--help` - show usage

NOTE: The original program does not have switches. Giving it "--help" will read from address 0.

To check whether you have this or the original version, add some bogus 2nd parameter. For example: "devmem -V -".

## Output

TBD. Please see the source or experiment.

## Exit codes

0 - success

Other value - parameter or runtime error (TBD)

NOTE: accessing "wrong" memory address can cause immediate exit without any error message.
Exit status needs to be checked. Use `set -e` to make shell check exit status.

## Installation

The utility is a single file, it does not need special installation. 

Creating copies or links with different names (ex. "mem" instead of "devmem") to the executable file is ok.

**Runtime dependencies**:  only the C library (libc.so, etc.) unless built statically.

This program needs that access to /dev/mem file is enabled in the kernel.
If it does not work, check the kernel config file (CONFIG_DEVMEM must be defined, etc.).

To access physical addresses > 32 bits:  use mmap2 instead of mmap (or maybe build the program in 64-bit mode).
