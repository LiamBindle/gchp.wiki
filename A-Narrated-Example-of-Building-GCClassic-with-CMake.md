#### A narrated example

In this example we're going to configure a GEOS-Chem Classic build with CMake. 

##### 1. Create a build directory.

First, I'll create a new build directory. This is where CMake and my compiler are going to put the files they generate like build scripts and compiled object files. I recommend you put your build directory in your run directory. My run directory is `~/rundirs/geosfp_4x5_standard`.

```sh
$ cd ~/rundirs/geosfp_4x5_standard # go to run directory
$ mkdir build                      # make my build directory
$ cd build                         # go into my build directory
```

##### 2. Configure the build

Next, I'll run `cmake` to initialize the build directory. My GEOS-Chem source code is `~/GEOS-Chem` so that is what I'll put for `<path to source>` when calling `cmake`.

```sh
$ cmake ~/GEOS-Chem                # initialize my build directory
```

*Important:* Read the output. It contains useful information like whether the configuration was successful, and if not, what variable needs to be set.

A successful configuration will print the following:

```
-- Configuration succeeded. Generating the build system.
```

###### 2.a. Remedy configuration errors

For the purpose of this example, let's pretend `cmake` couldn't find NetCDF on my machine because it was installed in a non-standard location. In this case, `cmake` would print the following error message.

```
-- error: hafjkhasdjkhsa
```

This error message tells us that the `NETCDF_INSTALL` variable needs to set so I'd do the 

```SH
$ cmake -DNETCDF_INSTALL=/software/NetCDF-4 .
```

*Note*: After initializing the build directory, the `<path to source>` argument can be replaced by "`.`" (since `.` is your build directory).

##### 3. Compile and install

Lastly, we need to compile GEOS-Chem and install the resulting executable in our run directory. Note that **compiler errors are not expected during this stage**. 

```sh
$ make                     # compile GEOS-Chem
$ make install             # install built executable in ~/rundirs/geosfp_4x5_standard
```

If you do get a compiler error, please let me know. Unfortunately, as we introduce the CMake-based build system unexpected problems are inevitable, but informing me of these problems will help tighten things up as fast as possible.