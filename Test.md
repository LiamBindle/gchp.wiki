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


Rerun `cmake` to reprint the configuration status. Read the output and check that the configuration passed (i.e. succeeded) and that build files were generated. Your output should look something like the following.

```console
liam:~/rundirs/geosfp_4x5_standard/build> cmake .
-- Selected compilers: 
    C:       /software/parallel_studio_xe_2017_update5/bin/icc
    C++:     /software/parallel_studio_xe_2017_update5/bin/icpc
    Fortran: /software/parallel_studio_xe_2017_update5/bin/ifort
-- Common CMake variables:
  + CMAKE_PREFIX_PATH:
  * CMAKE_BUILD_TYPE:     [Release]  Debug
-- Run directory setup: 
  + RUNDIR:       ..
-- Bootstrapping /data10/bindle/test4/cmake-rundirs/geosfp_4x5_standard/build2/..
-- GEOS-Chem implementation type:
  * IMPL:         [Classic]  GCHP
-- GEOS-Chem repository (last commit): 1736beb 
-- General settings: 
  * MET:          [GEOS_FP]  MERRA2 
  * NESTED:       TRUE  [FALSE]
  * GRID:         [4x5]  2x2.5
  * MECH:         [Standard]  Tropchem  SOA_SVPOA
  * LAYERS:       47  [72]
  * RRTMG:        TRUE  [FALSE]
  * GTMM:         TRUE  [FALSE]
  * TIMERS:       TRUE  [FALSE]
  * DIAG:         [NC]  [BPCH]
  * PREC:         REAL4  [REAL8]
-- Resulting definitions/options:
  + GC_DEFINES:   GEOS_FP  GRID4x5  NC_DIAG  NC_HAS_COMPRESSION  BPCH_DIAG
  ...             BPCH_TIMESER  BPCH_TPBC  USE_REAL8
  + FC_OPTIONS:   -cpp  -w  -auto  -noalign  -convert  big_endian
  ...             -fp-model  source  -mcmodel=medium  -shared-intel
  ...             -traceback  -qopenmp  -DLINUX_IFORT
-- Configuring done 
-- Generating done 
-- Build files have been written to: /stetson-home/bindle/rundirs/geosfp_4x5_standard/build
```

**5. Compile GEOS-Chem.**
```console
liam:~/rundirs/geosfp_4x5_standard/build> make
```

**6. Install `geos.mp` in your run directory.**
```console
liam:~/rundirs/geosfp_4x5_standard/build> make install
```