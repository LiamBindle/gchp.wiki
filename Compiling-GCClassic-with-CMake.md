This is a tutorial for test-driving building GCClassic with CMake. Feedback would be greatly appreciated! If you get any errors during the build please let me know. If you get a compiler error when you're compiling the executable, please make a package of the relevant info by running
```sh
make report
```
which creates `report.tar.gz` with the files I need to see what went wrong. My contact information is at the bottom.

Thanks again!<br>&mdash;Liam

## 1. Download the updated source code
The demo branches with CMake support is "feature/CMakeDemo" on [LiamBindle/geos-chem](https://github.com/LiamBindle/geos-chem). The following snippet will clone the repo and checkout the appropriate branch.
```sh
git clone https://github.com/LiamBindle/geos-chem GC
cd GC
git checkout feature/CMakeDemo
cd ..
```

## 2. Compile the GEOS-Chem Classic executable

The steps for building the executable and installing it to your run directory are given below.

1. Create a build directory in your run directory.
   ```sh
   cd <path to run dir>       # i.e. the path to gchp_standard
   mkdir build
   cd build
   ```

2. Run CMake to configure the build and generate the build scripts.
   ```sh
   cmake <path to GEOS-Chem code>  # Again, first call needs to point to the source code. Subsequent calls can point to the source dir or build dir
   ```

3. Compile the executable and install it in your run directory.
   ```sh
   make -j
   make install
   ```
   Note that you can recompile with `make` (determining which files to recompile is handled automatically). Additionally, you can `make clean` to restart the build.