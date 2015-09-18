Why yet another variation of [the honorable devmem utility](http://sources.buildroot.net/devmem2.c) (a.k.a. devmem2) ?

 *  We have a bunch of shell scripts that use it and plan to write more; we want to make it script-friendly: move calculations of base addr+offset from script to the utility. 

  * Keeping backward compatibility is the goal, to preserve existing scripts.

* Parameter validation. The original variant skips it.

*  Splitting the common base from offsets will help porting our scripts to other platforms where the base is different.

*  More script-helping stuff: 
   * limit the spew to help parsing output



The memory we need to access is I/O memory, a memory mapped thru some PCI device's BARs. The BAR physical base address will vary on different host systems.  (Yes I know about /sys/bus/pci... but we have a lot of existing code that uses fixed physical addresses).


