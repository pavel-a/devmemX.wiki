Why yet another variation of [the honorable devmem utility](http://sources.buildroot.net/devmem2.c) (a.k.a. devmem2) ?

1. We have a bunch of shell scripts that use it and plan to write more; we want to make it script-friendly: move calculations of base addr+offset from script to the utility. 

2. Splitting the common base from offsets will help porting our scripts to other platforms where the base is different.

3. More script-helping stuff: limit the spew to help parsing output, better parameter validation.

Keeping backward compatibility is the goal, to preserve existing scripts.

