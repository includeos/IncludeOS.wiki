```
>> Updating emacs tags 
find ../ -name "*.[hc]pp" | grep -v ".*\#.*" | etags -

>> Installing...
cp os.a /usr/local/IncludeOS/lib
cp bootloader /usr/local/IncludeOS/
mkdir -p /usr/local/IncludeOS/crt
cp crt/crt*.s /usr/local/IncludeOS/crt
cp -r ../abi /usr/local/IncludeOS/
cp -r ../stdlib /usr/local/IncludeOS/
cp linker.ld /usr/local/IncludeOS/

Done!

>> Compiling the service
/usr/local/IncludeOS/bin/i686-elf-g++  -std=c++11 -c -Ofast -msse3 -Wall -Wextra -MMD -ffreestanding -nostdlib -fno-builtin -fno-exceptions -fno-rtti -I/usr/local/IncludeOS/abi -I/usr/local/IncludeOS/include -I/usr/local/IncludeOS/stdlib -o service.o service.cpp

>> Assembling C runtime: crti.o
/usr/local/IncludeOS/bin/i686-elf-g++  -std=c++11 -c -Ofast -msse3 -Wall -Wextra -MMD -ffreestanding -nostdlib -fno-builtin -fno-exceptions -fno-rtti -I/usr/local/IncludeOS/abi -I/usr/local/IncludeOS/include -I/usr/local/IncludeOS/stdlib -x assembler-with-cpp /usr/local/IncludeOS/crt/crti.s

>> Assembling C runtime: crtn.o
/usr/local/IncludeOS/bin/i686-elf-g++  -std=c++11 -c -Ofast -msse3 -Wall -Wextra -MMD -ffreestanding -nostdlib -fno-builtin -fno-exceptions -fno-rtti -I/usr/local/IncludeOS/abi -I/usr/local/IncludeOS/include -I/usr/local/IncludeOS/stdlib -x assembler-with-cpp /usr/local/IncludeOS/crt/crtn.s

>> Linking service with OS
/usr/local/IncludeOS/bin/i686-elf-ld  -nostdlib -melf_i386 -N  --script=/usr/local/IncludeOS/linker.ld  /usr/local/IncludeOS/lib/gcc/i686-elf/4.9.2/crtbegin.o crti.o service.o  /usr/local/IncludeOS/lib/os.a /usr/local/IncludeOS/i686-elf/lib/libc.a /usr/local/IncludeOS/i686-elf/lib/libm.a  /usr/local/IncludeOS/lib/gcc/i686-elf/4.9.2/libgcc.a /usr/local/IncludeOS/lib/gcc/i686-elf/4.9.2/crtend.o crtn.o -o IncludeOS_tests_

>> Building image  IncludeOS_tests_.img
/usr/local/IncludeOS/vmbuild /usr/local/IncludeOS/bootloader IncludeOS_tests_

Creating VM disk image './IncludeOS_tests_.img'

Size of bootloader:	 512 bytes, => 1 sectors.
Size of service: 	402668 bytes, => 787 sectors. 
Total disk size: 	403456 bytes, => 788 sectors. 
Creating disk of size: Cyls: 13
Heads: 1
Sec/Tr:63
=> 819sectors
=> 419328 bytes
Read 512 bytes from boot image
Read 402668 bytes from service image
Reading ELF headers...
Signature: ELF
Type:  ELF Executable 
Machine: Intel 80386
Version: 1
Entry point: 0x8080
Number of program headers: 1
Program header offset: 34
Number of section headers: 52
Section hader offset: 5aab8
Size of ELF-header: 34 bytes

Fetching offset of section .text (the service starting point)
Starting at pheader 1, phys.addr: 0x8054
Applying magic signature: 0xFA7CA7
Data currently at location: 62800
Location on image: 0x62800
Computed memory location: 6a600
Wrote 419328 bytes => 819 sectors to IncludeOS_tests_.img
Build complete 

Starting VM with Qemu. 
(Once inside Qemu, 'Ctrl+a c' will enter the Qemu console, from which you can type 'q' to quit.)

You should now get a boot message from the virtual machine:
qemu-system-x86_64 -hda IncludeOS_tests_v3.0.0-proto-12-g88396c6.img -device virtio-net,netdev=net0,mac=c0:01:0a:00:00:0a -netdev tap,id=net0 -nographic
-----------------------
Starting VM: 'IncludeOS_tests_v3.0.0-proto-12-g88396c6.img', Options: ,-hda IncludeOS_tests_v3.0.0-proto-12-g88396c6.img -device virtio-net,netdev=net0,mac=c0:01:0a:00:00:0a -netdev tap,id=net0 -nographic
-----------------------
 

 *** IncludeOS Initializing *** 

>>> Initializing .bss... 
	SYSCALL FSTAT: Returning OK 0
	SYSCALL ISATTY: RETURNING 1
[*] Global constructor printing 1 

>>> IncludeOS Initialized. Calling main
>>> OS class started
<OS> UPTIME: 0 

>>> IRQ handler initializing 
 >> Exception gates set for irq < 32 
 >> Default interrupt gates set for irq >= 32 
>>> Enabling IRQ 32, old mask: 0xfffb  new mask: 0xfffa 
>>> Enabling IRQ 33, old mask: 0xfffa  new mask: 0xfff8 

>>> Dev:: initializing devices 

>>> PCI Manager initializing 
	 |
	 +--+ Host Bridge (0x0)
	 |
	 +--+ ISA Bridge (0x1)
	 |
	 +--+ Mass Storage Controller 
	 |  +--[ SAVED ]
	 |
	 +--+ Other Bridge (0x80)
	 |
	 +--+ Display Controller 
	 |
	 +--+ Ethernet Network Controller (0x0)
	 |  +--[ SAVED ]
	 | 
	 o 
*** Service is up - with OS Included! ***
[x] Global C constructors in service 
[x] Global int initialization in service 
[*] Global constructor printing 2 
[*] C++ constructor finds 2 instances 
[x] Local C++ constructors in service 
[*] C++ destructor deleted 1 instance,  1 remains 
[x] C++ destructors in service 

>>> Virtio attaching to  PCI addr 0x18 
	 [x] Vendor ID is VIRTIO 
	 [x] Device ID 0x1000 is in a valid range (Virtio LEGACY)
	 [x] Device Revision ID (0x0) supported. 

	    * Resource @ BAR 0 
	      Address:  0xc000 Size: 0x20 
	      Type: IO Resource

	    * Resource @ BAR 1 
	      Address:  0xfebd1000 Size: 0x1000 
	      Type: Memory Resource

	 [x] Unit I/O base 0xc000 
 	 [*] Reset device 
	 [x] Unit IRQ 11 
 >>> IRQ subscriptions: 0x800 irq: 0xb
>>> Enabling IRQ 11, old mask: 0xfff8  new mask: 0xf7f8 
	 [*] Enable IRQ Handler 

  >> Virtio initialization complete 


>>> VirtioNet driver initializing 
	 [x] Negotiated needed features 
	 [x] Negotiated wanted features 
	 [x] Device handles packets w. partial checksum 
	 [x] Guest handles packets w. partial checksum 
	 [x] There's a control queue 
	 [x] Queue can handle any header/data layout 
	 [x] We can use indirect descriptors 
	 [x] There's a Ring Event Index to use 
	 [0] There are multiple queue pairs 
	 [x] Merge RX buffers  
	 [x] RX queue assigned (0x2a000) to device 
	 [x] TX queue assigned (0x2d000) to device 
	 [x] CTRL queue assigned (0x30000) to device 
 >> Adding 128 receive buffers of size 1524 
	 [*] Mac address: c0:1:a:0:0:a 
	 [*] Signalled driver OK 
>>> IRQ subscriptions: 0x800 irq: 0xb
>>> Enabling IRQ 11, old mask: 0xf7f8  new mask: 0xf7f8 
	 [*] Link up 

 >> Driver initialization complete. 


<Inet> I now have 1 IP's
<IP Stack> constructing 
...Starting UDP server on IP 10.0.0.10
<APP SERVER> Listening to UDP port 8080 
Service out! 

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
>>> System idle - everything seems OK 

<ARP handler> got 52 bytes of data 

Have valid cache? NO 

Chaching IP 10.0.0.1 for c0:1:a:0:0:1 

	 ARP REQUEST: 
10.0.0.1 is looking for 10.0.0.10 

	 IP Match. Constructing ARP Reply 

	 My IP: 10.0.0.10 belongs to My Mac: c0:1:a:0:0:a 
 
<ARP handler> got 52 bytes of data 

Have valid cache? YES 

Chaching IP 10.0.0.1 for c0:1:a:0:0:1 

Cached entry found: c0:1:a:0:0:1 recorded @ 3. Updating timestamp 

	 ARP REQUEST: 
10.0.0.1 is looking for 10.0.0.10 

	 IP Match. Constructing ARP Reply 

	 My IP: 10.0.0.10 belongs to My Mac: c0:1:a:0:0:a 
 
<ARP -> physical> Transmitting 42 bytes to 10.0.0.1 

<ARP -> physical> Sending packet to c0:1:a:0:0:1 
Hello

<ARP -> physical> Transmitting 62 bytes to 10.0.0.1 

<ARP -> physical> Sending packet to c0:1:a:0:0:1 
0.0.10 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 9223372036854775.807/0.000/0.000/0.000 ms

echo Hello | /bin/nc -w 2 -u 10.0.0.10 8080

You said: 'Hello
' 
```
