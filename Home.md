Why yet another spin of [the honorable devmem utility](http://sources.buildroot.net/devmem2.c) (a.k.a. devmem2) ?

* Validation of parameters. The original variant skips it.

* Limited the spew to help parsing output

* Removed the mandatory read-back before and after write (but left read-back as option)

The memory we need to access is I/O memory, a memory mapped thru some PCI device's BARs. The BAR physical base address will vary on different host systems.  (Yes we know about ```/sys/bus/pci``` - but we have existing code that uses fixed physical addresses to maintain).

We have also a simple "devmem library" for C programs that need memory access; it will hide the ugly details of mmap'ing /dev/mem. It is in [devmemlib repo](../../../devmemlib).

Other ideas are on TODO page (some sane, some crazy).

Enjoy.

NOTE: ___The other branch (TC-feature) will be deleted.___ Do not use it.
