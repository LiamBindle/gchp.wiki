## Setup

**1. Pick the compilers you want to use.**

Set `CC`, `CXX`, and `FC` in your `~/.bashrc` file to the compilers you want to use.

```
export CC=icc
export CXX=icpc
export FC=ifort
```

Then, reload your environment.

```console
liam:~> source ~/.bashrc
```

**2. Review GEOS-Chem's requirements.**
- [NetCDF-C](https://www.unidata.ucar.edu/downloads/netcdf/index.jsp) (version 4.0 or greater)
- [NetCDF-Fortran](https://www.unidata.ucar.edu/downloads/netcdf/index.jsp) (version 4.0 or greater)
- [CMake](https://cmake.org/download/) (version 3.5 or greater)

**3. Check that your environment satisfies the requirements.**

   ```console
   liam:~> $CC --version
   icc (ICC) 17.0.5 20170817
   Copyright (C) 1985-2017 Intel Corporation.  All rights reserved.
   liam:~> $CXX --version
   icpc (ICC) 17.0.5 20170817
   Copyright (C) 1985-2017 Intel Corporation.  All rights reserved.
   liam:~> $FC --version
   ifort (IFORT) 17.0.5 20170817
   Copyright (C) 1985-2017 Intel Corporation.  All rights reserved. 
   liam:~> nc-config --version
   netCDF 4.5.0
   liam:~> nf-config --version
   netCDF-Fortran 4.4.4
   liam:~> cmake --version
   cmake version 3.5.1
   
   CMake suite maintained and supported by Kitware (kitware.com/cmake).
   ```

## Building GEOS-Chem

**1. Clone the GEOS-Chem source code and checkout `feature/CMake`.**

```console
liam:~> git clone https://github.com/LiamBindle/geos-chem.git
liam:~> cd geos-chem
liam:~/geos-chem> git checkout feature/CMake
```

**2. Navigate to your run directory.**

```console
liam:~> cd ~/rundirs/geosfp_4x5_standard
```

**3. Create a build directory and `cd` into it.**

```console
liam:~/rundirs/geosfp_4x5_standard> mkdir build
liam:~/rundirs/geosfp_4x5_standard> cd build
```

**4. Initialize your build directory.**

```console
liam:~/rundirs/geosfp_4x5_standard/build> cmake ~/geos-chem
```

<details><summary>Error: Can't find NetCDF </summary>
<p>

---

**Option 1: Add `NetCDF_ROOT` to your environment**
Set `NetCDF_ROOT` in your `~/.bashrc`.
```
export NetCDF_ROOT="$(nc-config --prefix);$(nf-config --prefix)"
``` 
Source your `~/.bashrc` and then rerun `cmake`.
```console
liam:~/rundirs/geosfp_4x5_standard/build> source ~/.bashrc
liam:~/rundirs/geosfp_4x5_standard/build> cmake .
```
**Option 2: Add NetCDF install prefixs to CMake's search paths**
Point CMake to your NetCDF-C and NetCDF-Fortran install locations with the `CMAKE_PREFIX_PATH` variable.
```console
liam:~/rundirs/geosfp_4x5_standard/build> cmake -DCMAKE_PREFIX_PATH="$(nc-config --prefix);$(nf-config --prefix)" .
```
---
</p>
</details>


Rerun `cmake` to reprint the configuration status. Read the output and check that the configuration passed (i.e. succeeded) and that build files were generated.

```console
liam:~/rundirs/geosfp_4x5_standard/build> cmake .
```

**5. Compile GEOS-Chem.**
```console
liam:~/rundirs/geosfp_4x5_standard/build> make
```

**6. Install `geos.mp` in your run directory.**
```console
liam:~/rundirs/geosfp_4x5_standard/build> make install
```