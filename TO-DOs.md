## TO DOs for T/C variant:

*  Env. params for phys base, size:  DEVMEMBASE=0xnnnn DEVMEMSIZE=0xnnnnnn 

   Rebase address: DEVMEMREBASE, DEVMEMRESIZE: address & size to rebase from. 
   If the parameter addr is in these limits, apply rebase, else fail? fallback to absolute mode?  

   These params must exist unless in legacy mode.
*  "Legacy" parameter: -x (TBD) -- ignores the above limits, works as orig.version

* In non-legacy mode: check alignment

*  In version/help cmd: print the env. vars.

How to ensure the orig version fails with new switches/params? Move h|w|b to argv[1] so argv[2] will be invalid to orig. app?

-----------

New ops: (??)
* AND, OR, XOR
* UPDate: write only if read value different
    mem [w|h|b] addr  [AND|OR|XOR|UPD] value
* Test and set: read & mask == value1 => write value2 
   mem [w|h|b] addr  TAS mask val1 val2

Write sequence
  * mem [w|h|b] addr val1 [val2 ... valn]
  * mem [w|h|b] addr val1 * number

Read sequence
 *  mem [w|h|b] addr * number -- read N numbers
 * Print format, separator: pass in env. var

*  Read back after write: ?

-----------------

*  Set signal handler to catch silent crash

