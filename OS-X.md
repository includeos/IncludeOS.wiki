## Building on Mac OS X

You can build IncludeOS (from bundle only) directly on a Mac by running [./etc/install_osx.sh](./etc/install_osx.sh). The following dependencies are utilized by the script:
  * homebrew (OS X package manager - https://brew.sh)
  * /usr/local directory with write access
  * /usr/local/bin added to your PATH
  * Xcode CTL (Command Line Tools)  

If you wish to quickly test the installation perform the following steps:
```
    $ cd IncludeOS/examples/demo_service
    $ make
    $ cd IncludeOS
    $ ./etc/vboxrun.sh ./examples/demo_service/IncludeOS_Demo_Service.img
```