### The build process:
  1. Installing IncludeOS means building a static library `os.a`, and putting it in `$INCLUDEOS_HOME` along with all the public os-headers (the "IncludeOS ABI"), which is what you'll be including in the service.
  2. When the service gets built it will turn into object files, which gets statically linked with the os-library and other libraries. Only the objects actually needed by the service will be linked, turning it all into one minimal elf-binary, `your_service`, with OS included.
  4. The utility `./vmbuild` (which was also compiled if needed) combines the installed bootloader and `your_service` into a disk image called `your_service.img`. At this point the bootloader gets the size and location of the service hardcoded into it.
  5. Now Qemu can start with that image as hard disk.

Inspect the [Makefile](../tree/master/src/Makefile) and [linker script, linker.ld](../tree/master/src/linker.ld) for more information about how the build happens, and [vmbuild/vmbuild.cpp](../tree/master/vmbuild/vmbuild.cpp) for how the image gets constructed.

### The boot process:
  1. BIOS loads [bootloader.asm](../tree/master/src/boot/bootloader.asm), starting at `_start`. 
  2. The bootloader sets up segments, switches to protected mode, loads the service (an elf-binary `your_service` consisting of the OS classes, libraries and your service) from disk.
  3. The bootloader hands over control to the OS, which starts at the `_start` symbol inside [kernel_start.cpp](../tree/master/src/kernel/kernel_start.cpp). 
  4. The OS initializes `.bss`, calls global constructors (`_init`), and then calls `main` which just calls `OS::start` in [the OS class](../tree/master/src/kernel/os.cpp), which again sets up interrupts, initializes devices +++, etc. etc.
  5. Finally the OS class (still `OS::start`) calls `Service::start()`, inside your service, handing over control to you.