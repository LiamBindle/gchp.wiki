### A crash course in CMake

You should think of the `cmake` command as an interactive tool for configuring the GEOS-Chem build. It modifies a special file called `CMakeCache.txt` which stores the variables with the paths and options that make up your build's configuration. CMake can determine most of these paths and options automatically, but sometimes you'll have to set a variable manually by calling `cmake` with the `-D` option (explained later). CMake tries to identify missing paths and dependencies, and will prompt you for anything it couldn't find/determine automatically. This is helpful because many problems that would otherwise show up halfway through compiling can be identified by `cmake` (i.e. "errors" are front-loaded).

The basic usage of the `cmake` command is 
```
cmake [-D<var name>=<value> ...] [-U<var name> ...] <path to source dir or build dir>
```
and the description of these arguments is given below.

| Argument               | Description                                | Optional? |
| :--------------------- | ------------------------------------------ | --------- |
| `-D<var name>=<value>` | Sets variable "\<var name>" to "\<value>". | Optional  |
| `-U<var name>`         | Unsets variable "\<var name>".             | Optional  |
| `<path to source>`     | The path to the GEOS-Chem source code.     | Required  |

*Note:* After running `cmake` for the first time the `<path to source>` argument can be replaced with the path to your run directory (which is "`.`")  which is oftentimes more convenient.