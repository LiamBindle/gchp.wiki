## Installing GCHP's third party dependencies

GCHP's external third party dependencies are [ESMF](<https://www.earthsystemcog.org/projects/esmf/download/>) (version 8.0.0 or newer), and [gFTL](<https://github.com/nasa/gFTL>), and they only need to be compiled/installed once. You can install them manually, but it is usually quicker to use [gchp-thirdparty](<https://github.com/LiamBindle/gchp-thirdparty>). Below are the installation steps for using [gchp-thirdparty](<https://github.com/LiamBindle/gchp-thirdparty>).

1. Clone the [gchp-thirdparty](<https://github.com/LiamBindle/gchp-thirdparty>) repo and create a build directory.
   ```sh
   git clone https://github.com/LiamBindle/gchp-thirdparty.git
   mkdir gchp-thirdparty/build
   cd gchp-thirdparty/build
   ```

2. Run CMake to configure the build and generate the build scripts. Take note of where you install to (what you specify for `CMAKE_INSTALL_PREFIX`). Later, when you compile GCHP, you will need to specify this location.
   ```sh
   cmake ..
   cmake -DCMAKE_INSTALL_PREFIX=<path to install location> .
   ```
   Take note of where you install to. You will need to specify this location to CMake when building the GCHP executable.

3. Compile and install the libraries.
   ```sh
   make
   make install
   ```

**Note:** The same install location can be used for multiple compilers. This makes it easy to share a single install location between multiple users using multiple compilers on the same cluster.

------

## Compiling the GCHP executable

After installing GCHP's external third party dependencies you are ready to compile the GCHP executable. The steps for building the executable and installing it in your run directory are listed below.

1. Create a build directory in your run directory.
   ```sh
   cd <path to run dir>
   mkdir build
   cd build
   ```

2. Run CMake to configure the build and generate the build scripts.
   ```sh
   cmake <path to GEOS-Chem code>
   cmake -DGCHP_THIRDPARTY=<path to installed location> .
   ```
   The first command will return an error saying it wasn't able to find where GCHP's third party dependencies were installed. The second command tells CMake where they are installed.

3. Compile the GCHP executable and install it in your run directory.
   ```sh
   make
   make install
   ```
   Note that recompiling GCHP is done by rerunning `make` (which files need to be recompiled is handled automatically). Additionally, you can `make clean` to start restart the build.