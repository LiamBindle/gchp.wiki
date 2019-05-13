Here are some tutorials for test-driving building GEOS-Chem Classic and GCHP with CMake. Feedback is greatly appreciated and please let me know if you run into any problems! I'm in the process of making the build more robust, so apologies in advance in you get errors!

Thanks!<br>&mdash;Liam

## Requirements for GEOS-Chem Classic
- Fortran compiler (recommended: [Intel](https://software.intel.com/en-us/fortran-compilers), ~~free alternatives: [GNU](https://gcc.gnu.org/), and [PGI](https://www.pgroup.com/products/community.htm) (not yet supported)~~)
    - **I haven't added support for GCC yet**. I'll add GCC support sometime in the next little while.
- [CMake](https://cmake.org/download/) (version 3.5 or newer)
- [NetCDF-4](https://www.unidata.ucar.edu/downloads/netcdf/index.jsp) (NetCDF-C and NetCDF-Fortran)
## Additional requirements for GCHP
- Fortran, C, and C++ compilers (recommended: [Intel](https://software.intel.com/en-us/fortran-compilers), ~~free alternatives: [GNU](https://gcc.gnu.org/), and [PGI](https://www.pgroup.com/products/community.htm) (not yet supported)~~)
    - **I haven't added support for GCC yet**. I'll add GCC support sometime in the next little while.
- An MPI library ([OpenMPI](https://www.open-mpi.org/software/), [MVAPICH2](http://mvapich.cse.ohio-state.edu/downloads/), [MPICH](https://www.mpich.org/downloads/), and [SGI MPT](https://downloads.linux.hpe.com/SDR/project/mpi/)).
    - I have only tested with OpenMPI

## Tutorials
- [Compiling GCClassic with CMake](https://github.com/LiamBindle/gchp/wiki/Compiling-GCClassic-with-CMake)
- [Compiling GCHP with CMake](https://github.com/LiamBindle/gchp/wiki/Compiling-GCHP-with-CMake)