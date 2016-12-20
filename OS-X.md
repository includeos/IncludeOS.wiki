## Building on Mac OS X

You can build IncludeOS (from bundle only) directly on a Mac by either running [./etc/install_osx.sh](./etc/install_osx.sh) or simply [./install.sh](./install.sh). The following dependencies are utilized by the script:
  * homebrew (OS X package manager - https://brew.sh)
  * `/usr/local` directory with *write* access
  * `/usr/local/bin` added to your $PATH
  * Xcode CTL (Command Line Tools) - `xcode-select --install`

The dependency installation will use homebrew to install the needed dependencies for IncludeOS, except for [GNU binutils](https://www.gnu.org/software/binutils/) where the [./etc/install_binutils.sh](./etc/install_binutils.sh) will be used.

CMake is then used to finish the installation:
```
mkdir build
cd build/
cmake ..
make install
```