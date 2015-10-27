### Why did IncludeOS change from gcc to clang?
1. Because [libc++](http://libcxx.llvm.org/) turned out to be much easier to port than [libstdc++](https://gcc.gnu.org/libstdc++/) - in our experience. And we wouldn't know where to start if we were to build `libc++` with gcc.
2. We like the fact that clang can be [used as a library](http://clang.llvm.org/docs/). I suspect we'll be using this to build instrumentation and management tools for IncludeOS.

### Why no threads?
Threads add overhead to the virtual machine: they need context switching, scheduling and periodic timer interrupts. Concurrency in turn requires everything to be reentrant and thread safe. We know how to do this, and have done it in previous projects - and we'll probably add threading support later. However, we like how efficient [node.js](https://nodejs.org/en/) / javascript is, with one thread and asynchronous / callback-based I/O,  and we want to take this programming model to a mature level first. There are also a lot of interesting alternatives to threads that we're also looking into.

