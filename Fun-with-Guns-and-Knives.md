## What's in an address
* Try to halt the CPU in a userspace program (or even seppuku with `asm("cli;hlt")`) - then try it in IncludeOS, directly on KVM/VirtualBox. Then try it in IncludeOS inside a virtualBox VM. Explain to the duck exactly what's going on - and he'll tell you why Intel made VT-x (Yes IBM was way behind Alan Turing). That's a virtualization gold nugget in reward of your mischief.

* Try writing to that damn well protected address 0! Just remember that you're overwriting a 16-bit heirloom. You have enough powers to dig it up and see that it still works.

* Ever wondered what would happen if you threw an exception inside a (real) interrupt handler - or better yet - a CPU Exception handler? You have the means to try!

## A new segment
What if we protect the memory segment of the .rodata of the OS?

## Interrupt please!
