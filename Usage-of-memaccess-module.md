# Memaccess module

(TC branch only; ver. 0.95)

This is a small "devmem library" to share among utilities in our package that do memory poking.

Currently it is just a .c file that builds with every utility.

Useful library functions: 

## memaccess.h  

* `int mem_init()` -- Initialize the library.

  On success it returns 0.

  Note that all configuration stuff is passed via environment variables (see below).

* `mem_mapping_hnd mem_create_mapping(mem_phys_address_t target, mem_mapping_size_t size, unsigned flags)` -- 
     Create a mapping of given address and size.
     The `target` can be a physical address or offset from preconfigured base (recommended for new code).
     If this fails, the function returns 0.
     
     `Flags` is bit mask of following:

       * MF_ABSOLUTE - the address is absolute physical address (should be needed only for the devmem utility)
       * MF_READONLY = 0x2 - mapping is read-only
       * MF_PHYSICAL = 0x4 - Without this flag set, `target` is offset from pre-set base (recommended); if set, `target` is physical address (legacy mode).

* `char *mem_get_ptr(mem_mapping_hnd mapping, mem_phys_address_t a_from, mem_mapping_size_t size)` -- Get a pointer (virtual address) in the mapping, by address/offset and size. This gets a C pointer that you can use.
     If this fails, the function returns NULL.

* `int mem_mapping_close(mem_mapping_hnd mapping)` -- Close the mapping. This invalidates the `mapping` handle. Not really necessary, cleanup will be done automatically when a program exits.

* int mem_finalize(void) -- Finalize the library. Not really necessary, cleanup will be done when a program exits.

## Other functions

* `int mem_translate_address(mem_mapping_hnd mapping, mem_phys_address_t a_from, mem_phys_address_t *a_to)` - Get the real, true physical address of `a_from' into `a_to`. The address can change as result of configured remapping; see below.  This function is useful only for debugging. It can be also used to determine whether the library uses physical memory mapping or something else.
It can fail (return not 0) if the underlying implementation of the memaccess is not based on physical memory. This can be, for example, some sysfs file so there is no "real"
physical address at all.

* `int mem_set_debug(int flags, FILE *output)` - enable debug prints in the library. Use flags = 1, output file can be stdout or stderr or your own file. Enabling debug can be also done via environment parameter (below).

* `int mem_get_version()` - get the library version

## Configuration

The following environment variables should be set:

* `DEVMEMBASE` - Base address of the physical memory block that the utilities should use (in C format, for example,  "DEVMEMBASE=0xC0000000"

* `DEVMEMREBASE` - "Old" base address, used by legacy code. Physical addresses that are greater than this value will be rebased to DEVMEMBASE. For example, if DEVMEMREBASE=0xD0000000 and DEVMEMBASE=0xC0000000, address 0xD0001234 will be changed to 0xC0001234. If `mem_create_mapping` is used in offset mode, the offset will be added to the DEVMEMBASE value and DEVMEMREBASE will not be used.

* `DEVMEMOPT` - Options. Evaluation of options occurs during `mem_init()` call.
  *  `-d` enables debug output to stderr, if debug mode was not set already.
  * ..... TBD

NOTE: for our devmem utility (devmemx), these parameters can be not set, but this is special exception, intended to debug all other things.

## Example 1: For new code

Assume `DEVMEMBASE` is set to 0xC0000000 as above, then the following example will access the data at 0xC0001000. The code, however, does not know the physical address, and does not need to.

~~~~~~~
// poky.c
#include <stdlib.h>
#include <stdio.h>
#include "memaccess.h"

#define MY_THING_OFFS 0x1000

typedef struct {
   int32_t junk1;
   int16_t junk2;
} my_thing;

int main()
{
   void * mapping;
   volatile my_thing *p;
   if ( 0 != mem_init() )
     return 1;
   mapping = mem_create_mapping( MY_THING_OFFS, sizeof(my_thing), 0 );
   if (!mapping)
     return 2;
   p = mem_get_ptr(mapping, MY_THING_OFFS, sizeof(my_thing));
   if (!p)
     return 3;
   printf("data= %#x\n", p->junk1);
   
   return 0;
}
~~~~~~~~~~

## Example 2: Porting legacy code

Assume the following example was written for base address 0xD0000000, but on certain platform it should be actually 0xC0000000.  Set `DEVMEMBASE`to 0xC0000000, and DEVMEMREBASE=0xD0000000. 
The code will access the data at 0xC0001000.

~~~~~~~
// poky-legacy.c
#include <stdlib.h>
#include <stdio.h>
#include "memaccess.h"

#define MY_THING_ADDR 0xD0001000

typedef struct {
   int junk1;
} my_thing;

int main()
{
   void * mapping;
   volatile my_thing *p;
   if ( 0 != mem_init() )
     return 1;
   mapping = mem_create_mapping( MY_THING_ADDR, sizeof(my_thing), MF_PHYSICAL );
   if (!mapping)
     return 2;
   p = mem_get_ptr(mapping, MY_THING_ADDR, sizeof(my_thing));
   if (!p)
     return 3;
   printf("data at 0x%X = %d\n", MY_THING_ADDR, p->junk1);
   
   return 0;
}
~~~~~~~~~~
