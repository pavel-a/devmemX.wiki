# Memaccess module

This is a small "devmem library" to share among utilities in our package that do memory poking.

Currently it is just a .c file that builds with every utility.

Library functions: 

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
