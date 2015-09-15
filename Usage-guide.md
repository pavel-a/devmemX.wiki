## Command line


    mem ADDRESS [w|b|h]  -- read memory and print
    mem ADDRESS w|b|h VALUE  -- write VALUE into ADDRESS


ADDRESS is a physical address: a number, like 0x12345678

VALUE is a number like 0x1234 or 42 

In the ADDRESS and VALUE numbers, prefix 0x is recognized for hex (the numbers are parsed with strtoul).

Validity of the ADDRESS is checked by the OS, it is not guaranteed that any physical address can be accessed in this way.

NOTE: Some physical addresses are hardware registers; writing **or even reading** them can cause your computer/device crash, or melt down, or explode. You've been warned!

## Exit codes

0 - success

Other value - parameter or runtime error (TBD)

## Installation

The utility is a single file, it does not need special installation. 

Creating copies or links with different names (ex. "mem" instead of "devmem") to the executable file is ok.

** Runtime dependencies** :  only the C library (libc.so, etc.) unless built statically.

