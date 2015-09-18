## Command line

    devmem ADDRESS [w|b|h]  -- read memory and print
    devmem ADDRESS w|b|h VALUE  -- write VALUE into ADDRESS


ADDRESS is a physical address: a number, like 0x12345678

VALUE is a number like 0x1234 or 42 

The w|b|h designate the size of the value to read or write. W is 4-bytes (int32), H is two bytes (int16), B means one byte (int8). Reads and writes are performed as single operation.
For reads, the size is W if not specified. For writes, the size must be specified. Letters W,B,H are not case sensitive.

In the ADDRESS and VALUE numbers, prefix 0x is recognized for hex (the numbers are parsed with strtoul).

NOTE: It is not guaranteed that any physical address can be accessed by this program. Validity of the ADDRESS is checked by the OS. See the source of the driver of the /dev/mem device for details. 

NOTE: Some physical addresses are hardware registers; writing **or even reading** them can cause your computer/device crash or melt down or explode. You've been warned!

## Optional parameters

`-V | --version` - show version. This is new switch. The original program will interpret it as read from address 0. To cause it to fail instead, add whatever 2nd arg not in w/h/b: for example "devmem -v -v".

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
If it won't work, check for symbols CONFIG_DEVMEM in the kernel config file.
