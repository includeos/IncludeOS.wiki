### Why don't we have feature X by default?
IncludeOS a [unikernel](https://en.wikipedia.org/wiki/Unikernel) and is intended to be the "elastic" part of an elastic cloud service. That means we might want a whole lot of IncludeOS VM's going up and down, and adding any feature F to a vm, that's supposed to scale up to N instances, will add N times the resource cost of F to our service. The idea behind unikernels is that you don't want to pay for lots of such F's by default - but rather that you only pay for the ones you know your service needs.

Also - IncludeOS is new - feature X might very well become available sooner or later.

### Why did IncludeOS change from gcc to clang?
1. Because [libc++](http://libcxx.llvm.org/) turned out to be much easier to port than [libstdc++](https://gcc.gnu.org/libstdc++/) - in our experience. And we wouldn't know where to start if we were to build `libc++` with gcc.
2. We like the fact that clang can be [used as a library](http://clang.llvm.org/docs/). I suspect we'll be using this to build instrumentation and management tools for IncludeOS.

### Why can't we have more than one process? 
Adding support for several processes requires virtual memory, which comes at an inherent cost: virtual to physical address translation for every memory lookup, plus the cost of context switches whenever a process wants to do system calls (it would require switching protection level and address space). Currently IncludeOS has no virtual memory, and system calls are just normal function calls.

### Why no threads?
Threads add overhead to the virtual machine: they need context switching, scheduling and periodic timer interrupts. Concurrency in turn requires everything to be reentrant and thread safe. We know how to do this, and have done it in previous projects - and we'll probably add threading support later, as an optional feature. However, we like how efficient [node.js](https://nodejs.org/en/) / javascript is, with one thread and asynchronous / callback-based I/O,  and we want to take this programming model to a mature level first. There are also a lot of interesting alternatives to threads that we're currently looking into.

### Why not use `int main(...)`?
We could, but the function signature wouldn't make any sense; we have only one process and no shell, so there's no place to return to, or to pass in arguments from.

### Will IncludeOS become POSIX-compliant?
We have parts of the [POSIX-interface](http://pubs.opengroup.org/onlinepubs/9699919799/) for free with standard C and C++ interfaces, but especially with regards to I/O - (sockets / file systems) and threads, we'll be working under quite different assumptions. Also, we think C++ offers many advantages over just C, which we want to make use of. We might end up putting a POSIX-layer on top of IncludeOS (e.g. posix sockets on top of our `TCP::Socket`-class), but that will probably be an optional module. The native API will remain C++, with classes etc. One of our main long term goals is to create a good, high-quality C++ OS interface, eventually employing all the [Wisdom of the Jedi Council](https://github.com/isocpp/CppCoreGuidelines).

### Can we port in high-level languages?
We can - and we might- but the way to do that isn't straight forward, especially since IncludeOS doesn't provide a standard POSIX interface. Also, we believe C++ has become much more flexible and easier to get started with, since C++11/C++14, so for now we want to focus on making good tools for new and experienced C++ developers. Also, we really like good performance.