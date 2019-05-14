This is a tutorial for test-driving building GCHP with CMake. Feedback would be greatly appreciated! If you get any errors during the build please let me know. If you get a compiler error when you're compiling GCHP, please make a package of the relevant info by running
```sh
make report
```
which creates `report.tar.gz` with the files I need to see what went wrong. My contact information is at the bottom.

Thanks again!<br>&mdash;Liam

## Pre: Install third-party libraries
**Note:** If you're working on Stetson (at Dalhousie), these are already installed to `/software/gchp-thirdparty`, so you can skip to the next section.

GCHP depends on two more libraries, [ESMF](https://www.earthsystemcog.org/projects/esmf/download/) (version 8.0.0 or newer) and [gFTL](https://github.com/nasa/gFTL), which can installed easily with [gchp-thirdparty](https://github.com/LiamBindle/gchp-thirdparty). You can install these yourself (local install), or ask your system administrator to install these for all users. Below are the steps for installing these libraries with [gchp-thirdparty](https://github.com/LiamBindle/gchp-thirdparty).

1. Clone the [gchp-thirdparty](<https://github.com/LiamBindle/gchp-thirdparty>) repo and create a build directory.
   ```sh
   git clone https://github.com/LiamBindle/gchp-thirdparty.git
   mkdir gchp-thirdparty/build
   cd gchp-thirdparty/build
   ```

2. Run CMake to configure the build and generate the build scripts. Take note of where you install to (what you specify for `CMAKE_INSTALL_PREFIX`). Later, when you compile GCHP, you will need to specify this location.
   ```sh
   cmake ..                                                     # ".." is the souce code dir
   cmake -DCMAKE_INSTALL_PREFIX=<path to install location> .    # "."  is the build dir (pointing to the source dir or build dir is okay after cmake is called the first time)
   ```
   Personally, for a local install, I usually install these to `gchp-thirdparty/install` so I would do
   ```sh
   mkdir ../install   # make the gchp-thirdparty/install directory
   cmake ..
   cmake -DCMAKE_INSTALL_PREFIX=../install .
   ```
3. Compile and install. This will take about 20 minutes.
   ```sh
   make
   make install
   ```
**Note:** The same install location can be used for multiple compilers. This makes it easy to share a single install location between multiple users using multiple compilers on the same cluster.

---

## 1. Download the updated source code
The demo branches with CMake support are "feature/CMakeDemo" on [LiamBindle/geos-chem](https://github.com/LiamBindle/geos-chem) and [LiamBindle/gchp](https://github.com/LiamBindle/gchp). The following snippet will clone the repos and checkout the appropriate branches.
```sh
git clone https://github.com/LiamBindle/geos-chem GC
git clone https://github.com/LiamBindle/gchp      GC/GCHP
cd GC
git checkout feature/CMakeDemo
cd GCHP
git checkout feature/CMakeDemo
cd ../..
```

Since you're just testing compiling GCHP with CMake, rather than setting up a proper run directory, you can just make a directory called `gchp_standard` (the name is important).
```sh
mkdir gchp_standard  # good enough for testing compiling GCHP with CMake
```

## 2. Compile the GCHP executable

Now we need to configure the build, compile GCHP, and then install the built executable in your run directory. The steps for this are shown below.

1. Create a build directory in your run directory.
   ```sh
   cd <path to run dir>       # i.e. the path to gchp_standard
   mkdir build
   cd build
   ```

2. Run CMake to configure the build and generate the build scripts. The first command will return an error saying it wasn't able to find where GCHP's third-party dependencies were installed. The `-DGCHP_THIRDPARTY_INSTALL` argument in the second command tells CMake where these third-party libraries are (from [Pre: Install third-party libraries](#pre-install-third-party-libraries)).
   ```sh
   cmake <path to GEOS-Chem code>  # Again, first call needs to point to the source code. Subsequent calls can point to the source dir or build dir
   cmake -DGCHP_THIRDPARTY_INSTALL=<path to where third-party libraries were installed> .  # don't forget the trailing "."
   ```

3. Compile the GCHP executable and install it in your run directory. This will take a little while (~10 min).
   ```sh
   make -j
   make install
   ```
   Note that recompiling GCHP is done by rerunning `make` (which files need to be recompiled is handled automatically). Additionally, you can `make clean` to restart the build.