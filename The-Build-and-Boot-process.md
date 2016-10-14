### The build process:
  1. Installing IncludeOS means building all the OS components, such as [IRQ manager](../tree/master/api/class_irq_manager.hpp), [PCI manager](../tree/master/api/class_pci_manager.hpp), [PIT-Timers](../tree/master/api/class_pit.hpp) and [Device Driver(s)](../tree/master/api/class_nic.hpp), combining them into a static library `os.a` using GNU `ar`, and putting it in `$INCLUDEOS_HOME` along with all the public os-headers (the "IncludeOS API"). This is what you'll be including parts of, into the service.
  2. When the service gets built it will turn into object files, which eventually gets statically linked with the os-library and other libraries. Only the objects actually needed by the service will be linked, turning it all into one minimal elf-binary, `your_service`, with OS included.
  4. The utility [vmbuild](../tree/master/vmbuild) combines the [bootloader](../../blob/master/src/boot/bootloader.asm) and `your_service` binary into a disk image called `your_service.img`. At this point the bootloader gets the size and location of the service hardcoded into it.
  5. Now Qemu can start directly, with that image as hard disk, either directly from the command-line, using our convenience-script, or via libvirt/virsh.
  6. To run with virtualbox, the image has to be converted into a supported format, such as `vdi`. This is easily done in one command with the `qemu-img`-tool, that comes with Qemu. We have a [script for that too](../../blob/master/etc/convert_image.sh).


Inspect the [Makefile](../../blob/master/src/Makefile) and [linker script, linker.ld](../../blob/master/src/linker.ld) for more information about how the build happens, and [vmbuild/vmbuild.cpp](../../blob/master/vmbuild/vmbuild.cpp) for how the image gets constructed.

### The boot process:
  1. BIOS loads [bootloader.asm](../../blob/master/src/boot/bootloader.asm), starting at `_start`. 
  2. The bootloader sets up segments, switches to 32-bit protected mode, loads the service (an elf-binary `your_service` consisting of the OS classes, libraries and your service) from disk.
  3. The bootloader hands over control to the OS, by jumping to the `_start` symbol inside [kernel_start.cpp](../../blob/master/src/kernel/kernel_start.cpp). 
  4. The OS initializes `.bss`, calls global constructors (`_init`), and then calls `OS::start` in [the OS class](../../blob/master/src/kernel/os.cpp). 
  5. The OS class sets up interrupts, initializes devices, etc. etc.
  6. Finally the OS class (still `OS::start`) calls `Service::start()`, inside your service, handing over control to you.